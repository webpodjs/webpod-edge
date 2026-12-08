# webpod-edge

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/webpodjs/webpod-edge)

The edge network services of [webpod](https://github.com/webpodjs/webpod) on Cloudflare: one Worker (with a Durable Object) that a pod's net Worker reaches the internet through, when the browser's own `fetch()` cannot do it. A pod uses them through its `network` options (webpod's `docs/deploy.md`, "Guest networking"):

```js
const pod = await Pod.boot({
  network: {
    corsProxy: { url: "https://edge.example", token }, // the client adds /v1/fetch
    relay: { url: "wss://edge.example/v1/connect", getToken: () => fetch("/api/relay-token").then((r) => r.text()) },
  },
});
```

The Worker has two routes:

- `/v1/connect` is the L4 relay ([relay protocol v1](https://github.com/webpodjs/webpod/blob/main/docs/design/relay-protocol.md)). Each WebSocket session gets its own Durable Object, which opens TCP streams with `cloudflare:sockets` `connect()`. Cloudflare has no UDP (`OPEN` udp is answered with `RST` 10) and no inbound connections.
- `/v1/fetch` is the [CORS proxy](https://github.com/webpodjs/webpod/blob/main/docs/design/cors-proxy-protocol.md). The Workers runtime decodes compressed bodies, so responses carry `X-Webpod-Body-Decoded: 1`.

Both apply the destination policy:

- Names are resolved with DoH (`cloudflare-dns.com`), and the relay connects to the checked IP.
- Private and reserved addresses are refused.
- Port 25 is refused. Cloudflare blocks it anyway, as well as Cloudflare's own IPs.

Tokens are JWTs issued by your backend (`aud` `webpod-relay` / `webpod-cors-proxy`), and audit lines go to the Worker logs.

webpod has self-hosted counterparts in Rust: `crates/webpod-relay`, which carries UDP as well, and `crates/webpod-cors-proxy`. This Worker implements the same protocols in JavaScript. `src/frames.js` mirrors `crates/webpod-relay-proto`, and `src/policy.js` mirrors `webpod_relay_proto::policy`. A change of protocol lands in webpod's design documents and its Rust code first, then here.

## Deploy

With the button above, or from a checkout:

```sh
npm ci
npx wrangler secret put RELAY_SECRET   # >= 32 bytes, or RELAY_ED25519_PUBLIC_KEY (hex)
npx wrangler secret put CORS_SECRET    # or CORS_ED25519_PUBLIC_KEY
npm run deploy                         # wrangler deploy: workers.dev, or a domain you add to the Worker
```

`wrangler.toml`'s top level deploys to any account (workers.dev, the Deploy to Cloudflare button). `[env.production]` is the project's own deployment (`CLOUDFLARE_ENV=production`, or `npm run deploy -- --env production`).

Variables (`wrangler.toml`'s `[vars]`):

| Variable | |
|---|---|
| `ALLOWED_ORIGINS` | comma-separated page origins allowed to use the CORS proxy (`*` for any) |
| `MAX_TOKEN_LIFETIME` | the longest token lifetime accepted, in seconds |
| `DENIED_PORTS` | comma-separated ports the relay and the proxy refuse |
| `MAX_STREAMS` | the streams a relay session may have open at once |
| `RELAY_REGION` | the Durable Object location hint for sessions without `?region=` (Placement, below) |

Secrets (`wrangler secret put`, or the button's form; `.dev.vars.example` lists them):

- `RELAY_SECRET`, or `RELAY_ED25519_PUBLIC_KEY`: the relay's tokens.
- `CORS_SECRET`, or `CORS_ED25519_PUBLIC_KEY`: the proxy's tokens.

Development only: `ALLOW_PRIVATE=1` reaches private addresses, and `ALLOW_OPEN=1` runs the CORS proxy without tokens.

Billing: the relay keeps a Durable Object alive while streams are open; idle sessions hibernate.

## Cloudflare Workers Builds

The repository can deploy itself on Cloudflare (Workers & Pages, the Worker, Settings, Build), connected to `webpodjs/webpod-edge`:

| Setting | Value |
|---|---|
| Build command | (none) |
| Deploy command | `npm run deploy` |
| Root directory | `/` |
| Build variables | `CLOUDFLARE_ENV=production` (the project's own deployment; not for a deploy of your own) |
| Production branch | `main` |

Secrets are set on the Worker once (Settings, Variables and Secrets), not in the build.

## Placement

Each relay session runs in its own Durable Object. Without a hint, Cloudflare creates it near the data center that took the client's WebSocket. That is usually best: a relayed round trip goes client → that data center → the object → the target, so an object far from the data center adds a hop. A location hint asks for a region instead:

- `wss://<worker>/v1/connect?region=<hint>`, where the hint is one of `wnam`, `enam`, `sam`, `weur`, `eeur`, `apac`, `oc`, `afr`, `me`.
  - `auto` picks the client's region from `request.cf`: Middle East → `me`, the rest of Asia → `apac`, Europe east of 20°E → `eeur`, North America west of 100°W → `wnam`, and so on.
  - `none` keeps Cloudflare's placement.
  - Anything else is refused with 400.
  - In the SDK this is just the relay URL (`network.relay.url`).
- `RELAY_REGION` sets the default for connections without `?region=` (unset: `none`).
- Hints are best effort and only apply when an object is created, which here is every session.

Hints help clients whose traffic is served by data centers far from them. That can happen on networks with poor peering to Cloudflare: from mainland China, traffic is often served outside the mainland, sometimes from the US. But if that data center is far from the client, `auto` puts the object near the client and adds a long hop between the data center and the object, so measure before choosing. Every session logs a `welcome` audit line with the data center (`colo`), the client's `country` and the `hint`. Compare relay PING round trips with `?region=` set and unset, from the clients' networks.

## Tests

```sh
npm test   # the Worker in workerd (Miniflare) against local servers: the relay's frames and streams, the proxy, the policy, placement
```

CI runs them, and `wrangler deploy --dry-run` for both the top level and `[env.production]`.

## History

This Worker was `edge/cloudflare` in webpodjs/webpod until 0.3.4; its history is kept here (`git subtree split`).

## License

Apache-2.0 (`LICENSE`), as webpod's host side.

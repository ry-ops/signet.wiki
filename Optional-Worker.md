Signet's own copy runs at **https://signet-api.ry-ops.dev** (deployed 2026-12-22) and only answers browsers on `https://ry-ops.github.io`. Everything except the two file checks works without it. The Worker ([`worker/`](https://github.com/ry-ops/signet/tree/main/worker)) adds the checks a page on `github.io` can't do on its own, because browsers block reading files from other sites that don't send CORS headers:

| Endpoint | What it does |
| --- | --- |
| `GET /mta-sts?domain=example.com` | Fetches `https://mta-sts.<domain>/.well-known/mta-sts.txt` and parses it. **Refuses redirects** (RFC 8461), caps size at **64 KB**, checks status and content type. |
| `GET /bimi?domain=example.com[&selector=default]` | Looks up the BIMI record **itself**, downloads the logo and checks the SVG Tiny PS rules and that it is served as `image/svg+xml`. The logo URL must be `https://` on a domain name (no IP address, port or login); redirects are followed by hand, at most 3, each held to the same rule; **32 KB** cap. |
| `GET /dns?name=example.com&type=TXT` | DNS JSON passthrough for browsers that block both public resolvers. Types: `TXT`, `MX`, `A`, `AAAA`, `CNAME`. |
| `GET /health` | Lists the endpoints. |

On a copy of the site with no helper configured, the MTA-STS and BIMI cards say the file check needs it; scoring is unaffected.

## Security properties

- **Stores nothing**: no KV, D1, R2 or Durable Objects; observability is off in `wrangler.toml`. Keep Logpush off too.
- **Not an open proxy**: it only fetches URLs it builds from a validated domain name, and for BIMI the logo URL it read from DNS itself, held to the rules above. It returns the logo only if the content is an SVG. Arbitrary URLs are refused.
- **One deadline per request** (8 s) covers the whole download, body included, so a slow server can't hold it open.
- **Responses** carry `X-Content-Type-Options: nosniff` and `Cache-Control: no-store`.
- **Input validation**: domains must be valid hostnames; selectors `[a-z0-9_-]{1,63}`; DNS types from the allow-list.
- **CORS**: `ALLOWED_ORIGINS` (comma-separated) limits which sites may call it from a browser.
- **Identifies itself** with a `Signet` user agent when fetching policy files.

## Deploy your own in one click

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ry-ops/signet/tree/main/worker)

The button copies `worker/` into a new repository on your GitHub or GitLab account and deploys it to your Cloudflare account, with builds on each push. It asks for `ALLOWED_ORIGINS` (your site's origin; `*` allows any site) during setup. Then set `workerUrl` in your copy's `site/js/config.js`.

## Or deploy with Wrangler

```sh
cd worker
npx wrangler login
npx wrangler deploy
```

Then:

1. In `worker/wrangler.toml`, set `ALLOWED_ORIGINS` to your own site's origin (the committed value is Signet's, `https://ry-ops.github.io`) and deploy again.
2. Put the Worker's URL in [`site/js/config.js`](https://github.com/ry-ops/signet/blob/main/site/js/config.js) as `workerUrl` and merge. The DNS resolver then also uses it as a last-resort fallback.

## Limits

There's **no SMTP/STARTTLS check**: Cloudflare Workers can't open outbound connections on port 25. That would need a small VM or container — a separate decision ([Design Decisions](Design-Decisions)).

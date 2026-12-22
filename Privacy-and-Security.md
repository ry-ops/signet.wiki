# Privacy and Security

## What happens when you press Check

- Your browser sends DNS questions **directly** to Cloudflare's public DNS-over-HTTPS service (`cloudflare-dns.com`), and to Google's (`dns.google`) only if Cloudflare fails. Those services see the names being looked up, as with any DNS query; see their own privacy policies.
- If the site is configured with the [Optional Worker](Optional-Worker), the browser may also call it — for the MTA-STS file and BIMI logo, or as a last DNS fallback. The Worker stores nothing.
- **No server run by the project ever sees what you look up.** There is no backend and no database.

## What is stored

- **Nothing about your lookups**: no cookies, no analytics, no accounts, no history.
- Your browser's **local storage** keeps only: your theme choice, your motion (animation) setting, and a cached GitHub star count (so the page doesn't call GitHub's API on every visit).
- Shared links (`?domain=…`) contain only what you put in them.

## Other requests the page makes

- `api.github.com` — the public star count for the repo (cached).
- Fonts and images are served from the same site; there are no third-party scripts, trackers or CDNs.

## Security posture

- Static files only, served by GitHub Pages over HTTPS.
- No dependencies: the site is about 1,400 lines of plain JavaScript, so there's no package supply chain to compromise. Development uses only Node's built-in test runner.
- CI and deploy workflows pin every GitHub Action to a commit SHA, run with read-only permissions (Pages write permission only in the deploy job), and Dependabot proposes updates.
- The Worker refuses arbitrary URLs, caps response sizes, refuses MTA-STS redirects, and restricts browser callers via `ALLOWED_ORIGINS`.

## Reporting a problem

Open an issue at https://github.com/ry-ops/signet/issues. For something sensitive, please use GitHub's private vulnerability reporting on the repository's **Security** tab if available, rather than a public issue.

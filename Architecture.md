Signet is a static site. All checking happens in the visitor's browser against public DNS-over-HTTPS. A small helper Worker (`signet-api.ry-ops.dev`) fills the two gaps a browser can't: the MTA-STS policy file and the BIMI logo.

```
 browser (github.io page)
 ┌───────────────────────────────────────────────────────────────────────────┐
 │  app.js: form → cleanDomain/isValidDomain → run(domain, selectors)         │
 │                                                                           │
 │  makeResolver() ──fetch──▶ cloudflare-dns.com (JSON)                       │
 │       │            └fail─▶ dns.google/resolve (JSON)                        │
 │       │            └fail─▶ signet-api.ry-ops.dev/dns (helper Worker)       │
 │       ▼                                                                   │
 │  Promise.all([checkSpf, checkDmarc, checkDkim, checkMx,                    │
 │               checkMtaStsDns, checkTlsRpt, checkBimiDns])                  │
 │       ▼                                                                   │
 │  scoreReport({domain, spf, dkim, dmarc, mx, sts, tls}) → {score, steps…}   │
 │       ▼                                                                   │
 │  render: summary · path to 100 · SPF · DKIM · DMARC · extras (extrasGuide) │
 └───────────────────────────────────────────────────────────────────────────┘
```

## Modules (`site/js/`)

All are plain ES modules with no dependencies; the same files run in the browser and under `node --test`.

| File | Responsibility | Key exports |
| --- | --- | --- |
| `dns.js` | DoH client, TXT unquoting, input cleaning | `makeResolver`, `txtData`, `cleanDomain`, `isValidDomain`, `countingResolver`, `RESOLVERS`, `TYPES` |
| `spf.js` | Parse SPF, walk includes/redirects, count lookups and voids | `checkSpf`, `parseSpf`, `pickSpf`, `effectiveAll`, `isIPv4`, `isIPv6`, `LOOKUP_LIMIT`, `VOID_LIMIT` |
| `dkim.js` | Selector scan, tag parsing, RSA size from DER | `checkDkim`, `parseDkim`, `assessKey`, `rsaKeyBits`, `parseSelectors`, `COMMON_SELECTORS` |
| `dmarc.js` | Parse DMARC, org-domain fallback, report permissions | `checkDmarc`, `parseDmarc`, `pickDmarc`, `orgDomain` |
| `extras.js` | MX (null MX, DNSSEC flag), MTA-STS, TLS-RPT, BIMI records | `checkMx`, `checkMtaStsDns`, `checkTlsRpt`, `checkBimiDns` |
| `score.js` | The 14 checks, steps, safe order, chained records, extras guides | `scoreReport`, `extrasGuide`, `bimiBlockers`, `detectProvider`, `rewriteSpf`, `setDmarcTag`, `lookupCosts`, `PROVIDERS`, `LABELS` |
| `app.js` | Form handling and rendering (plain DOM, no framework) | — |
| `site.js` | Theme, motion control, star count, share links | — |
| `config.js` | Name, repo, optional `workerUrl` | `CONFIG` |

## Data shapes

**Resolver** — `resolve(name, type)` returns:

```js
{ status: 'NOERROR' | 'NXDOMAIN' | 'SERVFAIL' | 'ERROR',
  answers: [{ name, type: 'TXT' | 'MX' | …, data }],  // TXT data already unquoted and joined
  ad: true | false,                                     // DNSSEC-validated flag
  via: 'Cloudflare' | 'Google' | 'Worker' }
```

Each source gets an 8-second timeout; answers are cached per resolver (one check run), so repeated names in an SPF tree cost one request.

**Finding** — every check returns findings in the same shape, which the renderer turns into the coloured lists:

```js
{ level: 'pass' | 'warn' | 'fail' | 'info', text: 'Plain-words explanation.', fix: 'What to do (optional).' }
```

and a `grade` of `pass`, `warn`, `fail` or `unknown` (lookup failed).

**Score** — `scoreReport` returns `{ score, letter, items, steps, unchecked, max }`. Each item:

```js
{ id: 'dmarc-pct', area: 'DMARC', label, max: 5, earned: 0, done: false,
  effort: 'quick' | 'some work' | 'careful', risk: 'safe' | 'watch' | 'blocks', riskNote,
  why, records: [{ host, type: 'TXT' | 'FILE', value, note }], steps: ['…'],
  coveredBy, chain, gain }
```

`chain` groups steps that edit the same record (`'spf'` or `'dmarc'`) so each shows the record after the earlier edits; `coveredBy` folds dependent checks into the step that fixes them.

## Rendering and the page

- `site/index.html` and `404.html` are **generated** by `scripts/page.py` (text, FAQ, JSON-LD structured data, section numbering). The drawings are inline SVG from `scripts/art.py`, each with a still frame, respecting `prefers-reduced-motion` and a Pause control. `page.py` also writes the page's Content Security Policy.
- The README's animated SVGs (`docs/anim/`) are drawn by `scripts/readme-art.mjs` from real runs of `site/js` and `worker/src` on a fake zone; a test keeps them in step with the code.
- The *How it works* drawing labels each box with a real function name and its test count, produced by `scripts/testcounts.mjs`.
- `scripts/build.mjs` copies `site/` to `_site/` and inlines `styles.css`; that's what GitHub Pages serves.

## Deployment

- **CI** (`.github/workflows/ci.yml`): tests, syntax check of site and Worker, and the Pages build, on every PR and push to `main`.
- **Pages** (`.github/workflows/pages.yml`): on push to `main` touching `site/`, the build script or the workflow — tests again, builds `_site`, deploys with `actions/deploy-pages`.
- **Dependabot** keeps the SHA-pinned actions current.
- **CodeQL** (`.github/workflows/codeql.yml`) scans the actions, JavaScript and Python on every PR, push and weekly.
- The helper Worker is deployed separately — with the Deploy to Cloudflare button or Wrangler; see [Optional Worker](Optional-Worker).

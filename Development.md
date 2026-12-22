# Development

## Requirements

- **Node.js** (CI uses Node 26; anything with the built-in `node --test` runner and ES modules works).
- **Python 3** for the page generator (`scripts/page.py`) and the local server.
- Optional: `rsvg-convert` to rebuild the social card, `wrangler` for the Worker.

There are **no npm dependencies** — nothing to install.

## Run it

```sh
git clone https://github.com/ry-ops/signet && cd signet
npm test                          # all tests
npm run serve                     # http://localhost:8080 — the unbuilt site (styles linked)
node scripts/build.mjs _site      # exactly what Pages serves (styles inlined)
```

The page queries real public DNS even when served locally.

## Where things live

| To change… | Edit | Then |
| --- | --- | --- |
| Page text, sections, FAQ, structured data | `scripts/page.py` | `python3 scripts/page.py site` |
| Drawings | `scripts/art.py` | `python3 scripts/page.py site` |
| Styles | `site/styles.css` | — |
| A check's logic | `site/js/<check>.js` | add tests, then `python3 scripts/page.py site` |
| Scoring, steps, guides | `site/js/score.js` | update tests; the page's score table is checked against it |
| Report rendering | `site/js/app.js` | — |
| Social card | `scripts/og.svg` | `rsvg-convert -w 1200 -h 630 scripts/og.svg -o site/og.png` |
| Worker | `worker/src/index.js` | `npm test`, then `npx wrangler deploy` in `worker/` |

**Never edit `site/index.html` or `site/404.html` by hand** — they're regenerated.

## Common tasks

### Add a DKIM selector to the scan

Add it to `COMMON_SELECTORS` in `site/js/dkim.js`. If the count changes, the page's "40 common selectors" text and its tests need updating too (`npm test` will tell you where).

### Add an SPF provider suggestion

Add an entry to the provider list at the top of `site/js/score.js` — a name, a regex matching its MX hosts, and its include.

### Add a new check

1. Write it as an exported async function in the right module (or a new one), taking `(domain, resolve)` and returning `{ …data, findings, grade }`.
2. Add tests using the fake DNS zone ([Testing](Testing)). The suite **fails if any exported function has no test**.
3. Call it from `run()` in `app.js` and render it.
4. If it affects the score, add an item in `scoreReport` (the points must still add to 100 — a test checks).
5. Run `python3 scripts/page.py site` so the page's function drawing and test counts match.

## Contributing

1. Branch from `main`, make the change, run `npm test`.
2. Open a pull request. CI runs the tests, a syntax check and the Pages build.
3. On merge to `main`, the site deploys automatically.

Write user-facing text the way the site does: plain words, say what happens to the reader's mail, give the fix.

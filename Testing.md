```sh
npm test     # node --test test/*.test.mjs
```

**87 tests in 9 files**, covering **all 42 exported functions**. They run offline in well under a second.

| File | Tests | Covers |
| --- | ---: | --- |
| `spf.test.mjs` | 10 | Parsing, nested include counting, >10 lookups, loops, redirect, void lookups, `ptr`, failed lookups, `effectiveAll` |
| `dkim.test.mjs` | 6 | RSA size from SPKI and bare RSAPublicKey, key grading, selector parsing, typed vs common selectors |
| `dmarc.test.mjs` | 9 | Org-domain heuristic, tag parsing and bad values, inheritance, `sp`, external report permission |
| `dns.test.mjs` | 6 | TXT unquoting and escapes, input cleaning, Cloudflare → Google → Worker fallback, caching, AD flag |
| `extras.test.mjs` | 4 | MX / null MX / missing, MTA-STS, TLS-RPT and BIMI records, broken records |
| `score.test.mjs` | 11 | Points add to 100, safe step order, record chaining, SPF fixes, non-sending domains, unchecked lookups, extras guides |
| `worker.test.mjs` | 9 | Input validation, MTA-STS redirect refusal and limits, BIMI lookup and SVG checks, a linear scan of the logo's root tag |
| `site.test.mjs` | 12 | The generated page: accessibility basics, JSON-LD, links, still frames for drawings, score table and test counts match the code |

## The fake DNS zone

Checks take a `resolve(name, type)` function, so tests pass a fake one from [`test/zone.mjs`](https://github.com/ry-ops/signet/blob/main/test/zone.mjs):

```js
import { zoneResolver } from './zone.mjs';
import { checkSpf } from '../site/js/spf.js';

const resolve = zoneResolver({
  'example.com|TXT': ['v=spf1 include:_spf.example.net -all'],
  '_spf.example.net|TXT': ['v=spf1 ip4:192.0.2.0/24 -all'],
  'broken.example|TXT': 'ERROR',          // simulate a failed lookup
}, ['gone.example']);                     // names that return NXDOMAIN

const r = await checkSpf('example.com', resolve);
assert.equal(r.lookups, 1);
assert.deepEqual(resolve.calls, ['example.com|TXT', '_spf.example.net|TXT']);
```

`resolve.calls` records every query, so tests can assert what was looked up and in what order.

## Guard tests

Two tests keep the site honest:

- **Test counts on the page match the tests** — the *How it works* drawing and function table show per-function counts from `scripts/testcounts.mjs`. Add a test without regenerating the page and `npm test` fails with a message telling you to run `python3 scripts/page.py site`.
- **Every exported function has at least one test** — add an export without a test and the suite fails.
- **The README animations match the code** — `test/readme-art.test.mjs` re-runs `scripts/readme-art.mjs` and fails if any SVG in `docs/anim/` differs, loses its title, description or reduced-motion rule, or drops out of the README. Run `node scripts/readme-art.mjs` after changing a check.

Run the counter on its own to see the full per-file and per-function breakdown:

```sh
node scripts/testcounts.mjs
```

It counts a function as tested when a test calls it directly or through a helper defined in a test file, and only in test files that import its module.

## In CI

Every pull request and push to `main` runs the tests, `node --check` on every site and Worker file, and the Pages build. The deploy workflow runs the tests again before publishing.

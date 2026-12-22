The formal record is [ADR-001: Run the checks in the browser, with an optional Worker](https://github.com/ry-ops/signet/blob/main/docs/adr/ADR-001-browser-first.md) (accepted). This page summarises the decisions and the trade-offs that came with them.

## Browser-first, no backend

Every record that matters is public DNS, and browsers can query DNS directly over HTTPS. So all parsing, include expansion, key-size reading and scoring run in the browser.

- **Gains:** no server to run, pay for or secure; the project never sees what anyone looks up; anyone can read exactly what runs.
- **Costs:** the browser can't read cross-site files (MTA-STS policy, BIMI logo) or open SMTP connections.

## Static hosting on GitHub Pages

The deploy is a folder of files built by a short script. No database, no accounts, nothing to keep alive.

## A small, stateless Worker for the gaps

A small Cloudflare Worker fetches the MTA-STS file and BIMI logo, and offers a DNS fallback. It stores nothing, only fetches URLs it builds itself, refuses MTA-STS redirects and caps sizes. Signet's copy runs at `signet-api.ry-ops.dev` since 2026-12-22, and anyone can deploy their own with one click. Everything but the two file checks works without it. See [Optional Worker](Optional-Worker).

## No STARTTLS check

Browsers can't open raw TCP, and Cloudflare Workers can't connect out on port 25. Testing STARTTLS would need a VM or container — a separate decision, not taken. The page says so plainly.

## No dependencies

Plain ES modules, plain DOM rendering, Node's built-in test runner. Nothing to update, no supply chain, and the same code runs in the browser and in tests.

## A points-based score, not a blended grade

The score is 14 named checks adding to 100 rather than a weighted blend. Every lost point maps to one fix with one record, which makes *How do I get to 100?* possible and keeps the score explainable. Enforcement steps are always ordered last so following the list can't break real mail.

## Known trade-offs

- **DKIM discovery is a guess** — 40 common selectors plus whatever the user types. "Not found" is reported as Unknown, not Fail.
- **Organisational domain uses a heuristic**, not the Public Suffix List, to avoid shipping a large list to every browser. Common cases work; rare suffixes may not.
- **MTA-STS points come from the DNS record**; the policy file is checked and shown, but a copy of the site without the helper couldn't read it, so it isn't scored.
- **The helper sees domain names.** Only for domains that publish MTA-STS or BIMI, and it stores nothing — a deliberate trade for checking those files at all.

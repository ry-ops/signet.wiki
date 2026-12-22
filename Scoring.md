The score is **100 points in 14 small, named checks**. Every missing point has a reason, a fix and a record. The table is also on the site (*How the 100 points add up*) and is generated from the same code, [`site/js/score.js`](https://github.com/ry-ops/signet/blob/main/site/js/score.js) — a test fails if they ever disagree.

| Area | Check (id) | Points | Earned when |
| --- | --- | ---: | --- |
| **SPF** | `spf-record` | 10 | A `v=spf1` record exists and receivers can evaluate it (no permanent error, such as an include with no SPF record) |
| | `spf-limit` | 5 | ≤ 10 DNS lookups and ≤ 2 void lookups |
| | `spf-all` | 5 | Ends in `-all` or `~all` |
| | `spf-clean` | 5 | No `ptr`, no broken includes, no void lookups, not over 450 characters |
| **DKIM** | `dkim-key` | 15 | At least one usable key found |
| | `dkim-strong` | 10 | Every key found is 2048 bits or stronger |
| **DMARC** | `dmarc-record` | 10 | A DMARC record applies (own or inherited) |
| | `dmarc-rua` | 5 | Has `rua`, and every outside address has published permission |
| | `dmarc-pct` | 5 | `pct` absent or 100 |
| | `dmarc-sp` | 5 | `sp` absent, inherited, or not weaker than `p` |
| | `dmarc-quarantine` | 10 | `p=quarantine` or `p=reject` |
| | `dmarc-reject` | 5 | `p=reject` |
| **Extras** | `tls-rpt` | 5 | A TLS-RPT record |
| | `mta-sts` | 5 | An MTA-STS record with an `id` |
| | | **100** | |

**Grades:** A ≥ 90 · B ≥ 75 · C ≥ 60 · D ≥ 40 · F below 40.

## Rules that keep it fair

- **Non-sending domains** (null MX) get `dkim-key`, `dkim-strong`, `tls-rpt` and `mta-sts` automatically; their `dmarc-reject` step is folded into `quarantine` and suggested as `reject` directly.
- **Failed lookups aren't failures.** If DNS doesn't answer for SPF, DKIM or DMARC, or for a report provider's permission record, those checks are listed as *Couldn't check* — they don't become steps.
- **Inherited policies are tightened with `sp=`.** A subdomain without its own `_dmarc` record uses its parent's; the steps change the parent's `sp=` (which covers subdomains), never its `p=`.
- **Broken records are repaired, not replaced.** A DMARC record with errors is suggested back with only the unreadable parts removed, so your report address stays.
- **A `redirect=` record keeps its redirect.** Signet never suggests adding an `all` to it, because that would make receivers ignore the redirect.
- **Dependent checks are covered.** If there's no SPF record, the three other SPF checks don't each become a step: the "Publish an SPF record" step carries their points (its gain is 25, not 10), because the suggested record satisfies them all.

## How steps are built

Each check that isn't earned becomes a step with:

- **gain** — points it's worth (including any checks it covers);
- **effort** — `quick` (*One DNS record*), `some work` (*Some setup*), `careful` (*Take it slowly*);
- **risk** — `safe`, `watch` (*Check first*), `blocks` (*Can stop real mail*), with a note;
- **records** — the exact TXT records (or file) to publish.

### Safe order

Steps are sorted so that everything that makes your real mail pass comes first — SPF, DKIM, report permissions, `pct`, `sp`, TLS-RPT, MTA-STS — and the DMARC enforcement steps (`quarantine`, then `reject`) come **last**.

### Chained records

Several steps edit the same record (`pct`, `sp` and the policy all live in `_dmarc`). Each step shows the record **as it should read after the steps before it**, so pasting them in order never undoes an earlier fix. Signet edits *your* record — rewriting the SPF ending or setting a single DMARC tag — and keeps everything else, rather than handing you a generic template.

## What isn't scored, and why

- **MX** — informational; it doesn't change whether mail can be forged.
- **BIMI** — branding, not security.
- **The MTA-STS policy file** — a browser can't read it (CORS); points come from the DNS record. The guide still walks you through the file.
- **STARTTLS** — can't be tested from a browser or a Worker (port 25). See [Design Decisions](Design-Decisions).

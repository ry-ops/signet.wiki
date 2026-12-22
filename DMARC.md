**Domain-based Message Authentication, Reporting and Conformance** ([RFC 7489](https://www.rfc-editor.org/rfc/rfc7489)) ties SPF and DKIM to the address people actually see in the **From** line, tells receivers what to do with mail that fails, and asks them to send you reports.

```
_dmarc.example.com.  TXT  "v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.com"
```

A message **passes DMARC** if SPF *or* DKIM passes **and** the domain that passed **aligns** with the From domain.

## Tags Signet explains

| Tag | Meaning |
| --- | --- |
| `p` | Policy for failing mail: `none` (monitor only), `quarantine` (spam folder), `reject` (refuse). |
| `sp` | Policy for subdomains. If absent, subdomains use `p`. |
| `pct` | Percentage of failing mail the policy applies to (default 100). |
| `rua` | Where aggregate (daily summary) reports go. |
| `ruf` | Where failure (per-message) reports go; few receivers send them. |
| `adkim` / `aspf` | Alignment: `r` relaxed (same organisational domain) or `s` strict (exact match). |
| `fo` | Which failures trigger failure reports. |

## What Signet checks

| Check | Result |
| --- | --- |
| Record at `_dmarc.<domain>` | If missing on a subdomain, Signet looks at the **organisational domain** (`mail.example.com` → `example.com`) and says the policy is inherited. |
| Exactly one record | Fail if more than one. |
| Policy | `none` warns (monitoring only); `quarantine` and `reject` pass. |
| `sp` | Warns when weaker than `p`. |
| `pct` | Warns when under 100. |
| `rua` present and valid | Addresses must look like `mailto:…`. |
| **Report permission** | For every `rua`/`ruf` address on **another** domain, that domain must publish `<yourdomain>._report._dmarc.<theirdomain>` with `v=DMARC1` (or a wildcard `*._report._dmarc.<theirdomain>`). Without it, receivers won't send the reports. For an inherited policy the permission is checked for the parent domain that published it. Up to 10 outside domains are checked. |

### Report permission, explained

If `example.com` sends reports to `reports@dmarc-service.net`, receivers first check that `dmarc-service.net` agreed to receive them, by looking up:

```
example.com._report._dmarc.dmarc-service.net.  TXT  "v=DMARC1"
```

Report services publish this when you sign up (often as a wildcard). **You can't publish it yourself** — it's in their zone. Signet checks it for each outside address and tells you which ones are missing.

## The organisational domain

Signet finds the organisational domain with a short heuristic rather than the full Public Suffix List: it handles `example.com` and two-part suffixes like `example.co.uk`. Unusual suffixes may be wrong. See [Design Decisions](Design-Decisions).

## Moving from none to reject safely

See [Reaching 100](Reaching-100#phase-3--tighten-dmarc-slowly). In short: `p=none` with reports → fix every legitimate sender → `p=quarantine` → a few weeks of clean reports → `p=reject`.

## Points

40 points: record 10, reports with permission 5, `pct` 100 5, `sp` not weaker 5, `quarantine` or `reject` 10, `reject` 5. See [Scoring](Scoring).

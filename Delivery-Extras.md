Four records beyond SPF, DKIM and DMARC. Two of them (TLS-RPT and MTA-STS) are worth 5 points each; MX and BIMI don't change the score. When one is missing, the report's **Delivery extras** card shows a *How to add it* guide, and the scored ones also appear as steps in *How do I get to 100?*.

## MX — where your mail goes

`example.com. MX 10 mx1.example.net.` — the servers that accept mail for the domain, in priority order (lower first).

- **No MX**: the domain can't receive mail (senders may fall back to its A record). Warning.
- **Null MX** ([RFC 7505](https://www.rfc-editor.org/rfc/rfc7505)): a single `MX 0 .` says "this domain never receives mail". Pass. Signet then treats the domain as **non-sending**: DKIM and the extras are awarded automatically, and it steers you to `v=spf1 -all` and `p=reject` — the right setup for a parked domain. A null MX must be the **only** MX record and use preference 0; Signet fails it next to real servers and warns about another preference.
- **DNSSEC**: Signet shows whether the resolver validated the answers' signatures (the DNS **AD** flag).

## TLS-RPT — encryption failure reports

[RFC 8460](https://www.rfc-editor.org/rfc/rfc8460). A TXT record that asks other mail servers to send you a daily JSON report when they **couldn't deliver to you securely**:

```
_smtp._tls.example.com.  TXT  "v=TLSRPTv1; rua=mailto:tls-reports@example.com"
```

- One record, no risk, 5 points. **Add it before MTA-STS**: its reports are how you know MTA-STS is safe to enforce.
- Reports only arrive from servers that had something to report, so silence is normal.
- `rua` can be a mailbox you read or a report service's address.

## MTA-STS — insist on encryption

[RFC 8461](https://www.rfc-editor.org/rfc/rfc8461). Without it, an attacker on the network path can strip encryption from mail sent to you, or redirect it. MTA-STS lets you publish a policy saying "only deliver to these MX hosts, over verified TLS".

It has **two parts**:

1. A TXT record that says a policy exists and gives it an id:
   ```
   _mta-sts.example.com.  TXT  "v=STSv1; id=20261222"
   ```
2. A policy file served over **HTTPS** at exactly `https://mta-sts.<domain>/.well-known/mta-sts.txt`:
   ```
   version: STSv1
   mode: testing
   mx: mx1.example.net
   mx: mx2.example.net
   max_age: 604800
   ```

Signet's guide writes the file for you, filled in with your real MX hosts.

**Rules that trip people up:**

- The file must be served **directly** — senders must not follow redirects. A "redirect every subdomain to the homepage" rule will break it. See [Troubleshooting](Troubleshooting#mta-sts-file-redirects).
- It needs a **valid certificate for `mta-sts.<domain>`**, served as `text/plain`.
- **Change the `id`** every time you change the file, or senders keep using their cached copy.
- The `mx:` lines must match your MX records (wildcards like `*.example.net` are allowed). Update them whenever your MX changes.
- **Start in `mode: testing`** — nothing is refused, failures only appear in TLS-RPT reports. After a couple of weeks of clean reports, switch to `mode: enforce`, raise `max_age` (86400 to 31557600 is usual), and change the id.

**Hosting options:** any static host with HTTPS and a custom domain — GitHub Pages, Cloudflare Pages, a small Cloudflare Worker, or your existing web server.

**Scoring note:** the 5 points come from the `_mta-sts` **record**. The report also fetches and checks the policy file itself through the [helper Worker](Optional-Worker) — redirects refused, MX list and mode shown — since browsers can't read it directly.

## BIMI — your logo in the inbox

Brand Indicators for Message Identification. A TXT record pointing at an SVG logo that some inboxes show next to your messages:

```
default._bimi.example.com.  TXT  "v=BIMI1; l=https://example.com/bimi/logo.svg; a="
```

- **Needs DMARC enforcement first**: `p=quarantine` or `p=reject`, `pct=100` (or absent), and `sp` not `none`. Signet lists any blockers.
- The logo must be **SVG Tiny Portable/Secure (SVG Tiny PS)**: `version="1.2"` and `baseProfile="tiny-ps"`, a `<title>`, a square `viewBox`, a solid background, no scripts, styles, external links or embedded images, ideally under 32 KB, served over HTTPS. Inboxes usually crop it to a circle, so keep the mark in the middle.
- **Gmail and Apple Mail** only show it with a certificate in `a=`: a **VMC** (Verified Mark Certificate, needs a registered trademark) or a **CMC** (Common Mark Certificate, needs the logo in public use for a year). Without one, `a=` stays empty and only some other inboxes show the logo.
- It's branding, not security, so it isn't scored.

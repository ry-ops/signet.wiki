# Troubleshooting

## "The DNS lookups failed"

The browser couldn't reach Cloudflare's or Google's DNS-over-HTTPS service. Common causes: a privacy extension or ad blocker that blocks DoH endpoints, a company network or firewall, or a captive portal. Try another network or browser profile. If the site has the [Optional Worker](Optional-Worker) configured, it's tried as a last resort.

## DKIM shows "Unknown" or "not found"

Signet couldn't guess your selector. Find it in a sent message's `DKIM-Signature` header (`s=`) and enter it — see [Getting Started](Getting-Started#find-your-dkim-selector). If you entered it and it still isn't found:

- Check DKIM is actually **turned on** at your provider (publishing the record isn't enough; signing must be enabled).
- Check the record is at `<selector>._domainkey.<domain>`, not at the root or with the domain repeated (`…_domainkey.example.com.example.com` is a common DNS-panel mistake).
- Some providers rotate between selectors; only the active ones may publish keys.

## I changed a record but Signet still shows the old one

DNS answers are cached by resolvers for the record's TTL — and a "no such record" answer is cached too (negative caching, often up to an hour or more). Wait and check again. To see what your DNS host is actually serving right now, query its authoritative nameserver directly, e.g. `dig +short TXT _dmarc.example.com @<your-nameserver>`.

## Records added at the wrong name

The record name matters as much as its content. Common slips:

| Record | Must be at | Not at |
| --- | --- | --- |
| DMARC | `_dmarc.example.com` | `example.com` |
| TLS-RPT | `_smtp._tls.example.com` | `example.com` or `_tls.example.com` |
| MTA-STS | `_mta-sts.example.com` | `mta-sts.example.com` (that's the web host for the file) |
| BIMI | `default._bimi.example.com` | `_bimi.example.com` |
| DKIM | `<selector>._domainkey.example.com` | `_domainkey.example.com` |

A TLS-RPT or DMARC record published at the root is simply ignored by senders. Many DNS panels append the domain automatically, so enter only the part before it (`_dmarc`, not `_dmarc.example.com`).

## MTA-STS file redirects

Senders **must not follow redirects** for the policy file (RFC 8461). A common cause is a hosting or CDN rule that redirects every unknown subdomain (or HTTP→HTTPS at a different path, or `www` canonicalisation) — `mta-sts.<domain>` gets caught by it. Exclude `mta-sts.<domain>` from the rule and check:

```sh
curl -sI https://mta-sts.example.com/.well-known/mta-sts.txt   # expect HTTP 200, content-type text/plain
```

Signet's score only checks the `_mta-sts` DNS record, so a broken file can still score 100 — check the file yourself, or deploy the [Optional Worker](Optional-Worker) which tests it (and refuses redirects).

## DMARC reports aren't arriving

- Reports only come from receivers that got mail from your domain — big providers send them once a day. A domain that sends little mail may get none for weeks.
- If `rua` points at **another domain**, that domain must publish [report permission](DMARC#report-permission-explained). Signet checks this.
- Check the mailbox in `rua` exists and accepts large attachments (reports are zipped XML).

## Testing that mail actually passes

Signet checks published records, not a real message. To check a real message, send one to a mailbox at a large provider and read its **Authentication-Results** header (*Show original* in Gmail) — it should say `spf=pass`, `dkim=pass` and `dmarc=pass`. Two gotchas:

- If the receiving address is linked to the **same mail account** you send from (some providers let you add outside addresses to your account), the message may be delivered internally and never reach the outside provider — no SPF/DKIM/DMARC check happens and no headers appear there.
- A bounce like *mailbox unavailable* at the address stage means the recipient mailbox doesn't exist or is blocked — not that your records are wrong. Authentication is only evaluated after the recipient is accepted.

## My score dropped without me changing anything

Usually something you include changed: a provider added lookups to its SPF include (pushing you over 10), or retired a selector or host (creating a void lookup). Open *Every include, expanded* on the SPF card to see where the lookups come from.

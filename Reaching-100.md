# Reaching 100

A practical order of work. Signet's *How do I get to 100?* list already follows it for your domain; this page explains the reasoning and the waiting periods.

> **The golden rule:** never tighten DMARC until your reports show every legitimate sender passing.

## Phase 1 — make your real mail pass (day 1)

1. **List everything that sends mail as you**: your mailbox provider, newsletter tool, helpdesk, billing/invoicing, CRM, website contact forms, scanners and printers.
2. **SPF:** one record, an include for each sender, ending `~all`. Stay under 10 lookups ([SPF](SPF#the-10-lookup-limit)).
3. **DKIM:** turn on signing in each service's settings and publish the records it gives you. Use 2048-bit keys. Check each selector in Signet.
4. **DMARC at monitor:** `v=DMARC1; p=none; rua=mailto:<a mailbox or report service>`. If reports go to another domain, make sure it has [report permission](DMARC#report-permission-explained).

## Phase 2 — the safe extras (day 1)

5. **TLS-RPT:** one TXT record. No risk.
6. **MTA-STS in testing mode:** host the policy file, publish the `_mta-sts` record. Nothing is refused in testing mode.

## Phase 3 — tighten DMARC slowly

7. **Read your DMARC reports for 1–2 weeks.** Look for legitimate senders that fail SPF *and* DKIM alignment — fix them (add DKIM, or the SPF include).
8. **`p=quarantine`** (with `pct=100`). Failing mail now goes to spam. Keep reading reports for a few weeks.
9. **`p=reject`.** Forged mail is refused outright.
10. Make sure **`sp`** isn't weaker than `p` (or leave it out so subdomains inherit).

## Phase 4 — enforce MTA-STS (after ~2 weeks)

11. If TLS-RPT reports show no failures, switch the policy file to `mode: enforce`, raise `max_age`, and **change the `id`** in the `_mta-sts` record.

## Optional

- **BIMI:** once DMARC is at `quarantine`/`reject` with `pct=100`. Shows your logo in some inboxes; Gmail and Apple Mail need a VMC or CMC certificate.
- **SPF `-all`:** fine once DMARC is at `reject` and your reports are clean.

## Domains that never send mail

Parked or redirect-only domains are the easiest 100 and the most abused for spoofing:

```
example.com.         MX   0 .
example.com.         TXT  "v=spf1 -all"
_dmarc.example.com.  TXT  "v=DMARC1; p=reject"
```

Signet recognises the null MX and scores accordingly.

## Keeping it at 100

- Add new sending services to SPF and turn on their DKIM **before** their first send.
- Read DMARC reports now and then — a new or broken sender shows up there first.
- Rotate DKIM keys about once a year ([how](DKIM#rotating-to-a-2048-bit-key-safely)).
- When your MX changes, update the MTA-STS policy file **and** its id.

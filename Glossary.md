# Glossary

| Term | Meaning |
| --- | --- |
| **Aggregate report (rua)** | Daily XML summary a receiver sends to the DMARC `rua` address: which IPs sent as your domain and whether they passed. |
| **Alignment** | DMARC requires the domain that passed SPF or DKIM to match the From domain — exactly (strict) or by organisational domain (relaxed). |
| **BIMI** | Brand Indicators for Message Identification: a DNS record pointing at a logo some inboxes show. |
| **CMC / VMC** | Common Mark Certificate / Verified Mark Certificate — certificates Gmail and Apple Mail require before showing a BIMI logo. |
| **DKIM** | DomainKeys Identified Mail: a signature on each message, verified with a public key in DNS. |
| **DMARC** | Domain-based Message Authentication, Reporting and Conformance: policy and reporting on top of SPF and DKIM. |
| **DNSSEC** | Signatures on DNS answers. The **AD flag** means the resolver validated them. |
| **DoH** | DNS over HTTPS. Signet uses the JSON flavour from Cloudflare and Google. |
| **Envelope sender / Return-Path** | The address used during SMTP delivery (where bounces go); SPF checks its domain. |
| **Flattening** | Replacing SPF includes with the IP ranges they contain, to save lookups. |
| **From domain** | The domain in the From line readers see; DMARC protects it. |
| **MTA-STS** | Mail Transfer Agent Strict Transport Security: a policy that tells senders to use verified TLS to your MX hosts. |
| **MX** | Mail exchanger records: the servers that receive mail for a domain. |
| **Null MX** | `MX 0 .` — a declaration that the domain receives no mail (RFC 7505). |
| **Organisational domain** | The registrable domain (`example.co.uk` for `mail.example.co.uk`). |
| **permerror** | SPF permanent error, e.g. over 10 lookups; treated as a fail. |
| **Policy (p)** | DMARC's instruction for failing mail: `none`, `quarantine`, `reject`. |
| **Selector** | The name that locates a DKIM key: `<selector>._domainkey.<domain>`. |
| **SPF** | Sender Policy Framework: the list of servers allowed to send for a domain. |
| **STARTTLS** | Upgrading an SMTP connection to TLS. Not testable from a browser. |
| **SVG Tiny PS** | The restricted SVG profile required for BIMI logos. |
| **TLS-RPT** | SMTP TLS Reporting: daily reports of failed secure deliveries to you. |
| **TTL** | How long resolvers may cache a DNS answer. |
| **Void lookup** | An SPF lookup that returns no records; more than 2 can fail SPF. |

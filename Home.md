**Signet** checks whether someone could send email pretending to be your domain. It reads a domain's **SPF, DKIM and DMARC** records — plus **MX, MTA-STS, TLS-RPT and BIMI** — straight from public DNS in your browser, scores them out of 100, and gives you the exact records to publish to reach 100, in a safe order.

- **Use it:** https://ry-ops.github.io/signet/
- **Source:** https://github.com/ry-ops/signet (MIT)
- **The short version:** the [README](https://github.com/ry-ops/signet#readme). This wiki is the long version.

## Start here

| If you want to… | Read |
| --- | --- |
| Check your domain and understand the report | [Getting Started](Getting-Started) |
| Get to 100 without breaking your mail | [Reaching 100](Reaching-100) |
| Understand a specific record | [SPF](SPF) · [DKIM](DKIM) · [DMARC](DMARC) · [Delivery Extras](Delivery-Extras) |
| Know exactly how points are awarded | [Scoring](Scoring) |
| Fix something that looks wrong | [Troubleshooting](Troubleshooting) · [FAQ](FAQ) |
| Look up a term | [Glossary](Glossary) |

## For developers

| If you want to… | Read |
| --- | --- |
| See how a check runs, end to end | [Architecture](Architecture) |
| Run it locally, change the page, add a check | [Development](Development) |
| Write or run tests | [Testing](Testing) |
| Deploy your own helper Worker (one click) | [Optional Worker](Optional-Worker) |
| Understand why it's built this way | [Design Decisions](Design-Decisions) |
| Know what data goes where | [Privacy and Security](Privacy-and-Security) |

## In one paragraph

Email has no built-in proof of who sent it; the From line is just text. SPF lists who may send for your domain, DKIM signs each message with a key you publish, and DMARC tells receivers what to do when both fail and sends you reports. Signet looks all of these up with DNS-over-HTTPS from your own browser — only the MTA-STS policy file and BIMI logo go through a small helper that stores nothing — explains each finding in plain words, and turns every missing point into a numbered step with a ready-to-paste record.

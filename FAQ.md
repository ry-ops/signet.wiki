# FAQ

The same answers as on the site, plus a few more.

## What do SPF, DKIM and DMARC each do?

SPF lists the servers allowed to send mail for your domain. DKIM signs each message with a key you publish, so receivers can tell it really came from you and wasn't changed. DMARC ties both to the address people see in the From line, tells receivers what to do when both fail, and sends you reports.

## What is the SPF 10-lookup limit?

RFC 7208 allows at most 10 DNS lookups while checking SPF. Every include, a, mx, ptr, exists and redirect counts, including the ones inside the records you include. Go over and receivers return a permanent error, so SPF fails for every message. Signet expands every include and counts them.

## Why can't Signet find my DKIM key?

DKIM keys live at selector._domainkey.yourdomain, and DNS has no way to list selectors. Signet tries 40 names that big mail providers use. If yours is different, enter the s= value from the DKIM-Signature header of a message you sent.

## Which DMARC policy should I use?

Start at p=none with a rua= address so you get reports. Once the reports show your real senders passing, move to p=quarantine, then p=reject. Gmail and Yahoo ask bulk senders for at least p=none.

## How do I get my score to 100?

Check your domain, then work down the list under How do I get to 100? in the report. Each step says how many points it is worth and gives the exact record to paste. Do them in order: the DMARC policy steps come last because they change what happens to real mail.

## How do I add MTA-STS, TLS-RPT and BIMI?

Check your domain and open the Delivery extras card in the report. Each missing one has a How to add it block with the records to publish, filled in with your MX hosts. Add TLS-RPT first: it is one TXT record, and its reports tell you when MTA-STS is safe to switch from testing to enforce. MTA-STS also needs a small policy file served over HTTPS at mta-sts.yourdomain. Each is worth 5 points. BIMI shows your logo in some inboxes and doesn't change the score; it needs DMARC at quarantine or reject first, and Gmail and Apple Mail also need a logo certificate.

## Does Signet keep the domains I check?

No. Your browser asks Cloudflare's public DNS, or Google's if that fails, directly. Signet has no database and no server of its own that sees your lookups.

## What can't Signet check?

It can't connect to your mail servers to test encryption (STARTTLS), because browsers can't open those connections and Cloudflare Workers can't use port 25. It also can't see how one particular message was signed; the Authentication-Results header of a received message shows that.

## Why does Signet accept both `~all` and `-all`?

With DMARC at `quarantine` or `reject`, DMARC decides what happens to failing mail, and `~all` avoids some receivers rejecting forwarded mail on SPF alone. `-all` is fine too, and best for domains that never send. See [SPF](SPF#all-or--all).

## Why isn't MX or BIMI part of the score?

MX doesn't affect whether your mail can be forged, and BIMI is branding rather than security. Both are still checked and explained. See [Scoring](Scoring#what-isnt-scored-and-why).

## Can I run Signet myself?

Yes — it's MIT licensed and has no dependencies. Fork it, run `npm test`, and serve `site/` from any static host. See [Development](Development).

## Can Signet check many domains at once, or on a schedule?

Not today. The modules in `site/js/` are plain ES modules that also run in Node, so a script that imports `checkSpf`, `checkDkim`, `checkDmarc` and `scoreReport` with a resolver built by `makeResolver` can check a list of domains.

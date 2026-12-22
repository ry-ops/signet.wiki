# Getting Started

## Check a domain

1. Open **https://ry-ops.github.io/signet/**.
2. Type the domain — the part of your email address after the `@`, like `example.com`. You can also paste a URL or a whole email address; Signet trims it down.
3. *(Optional)* Type your **DKIM selector** (see below). Several can be separated by commas.
4. Press **Check**. Results usually arrive in one to three seconds.

Or try one of the example buttons under the form.

## Find your DKIM selector

DNS has no way to list DKIM keys, so Signet can only find a key if it guesses the right name. It tries 40 common ones on its own. To be sure:

1. Open a message **you sent** from that domain (in your Sent folder, or one you sent to another account).
2. View the original / raw message (*Show original* in Gmail, *View source* in most clients).
3. Find the `DKIM-Signature:` header and copy the value after `s=` — for example `s=selector1`.
4. Enter that in the selector box.

If the message has several `DKIM-Signature` headers (your provider and a marketing tool, say), enter each selector.

## Read the report

From top to bottom:

| Part | What it tells you |
| --- | --- |
| **Grade ring and score** | A–F and a number out of 100. See [Scoring](Scoring). |
| **SPF / DKIM / DMARC badges** | Pass, Needs work, Fail, or Unknown (the lookup failed). |
| **How do I get to 100?** | Every missing point as a numbered step: points gained, effort, risk, and the exact record. At 100 it shows how to keep it there. |
| **SPF card** | The record, a lookup meter out of 10, every finding, and *Every include, expanded* — the full include tree. |
| **DKIM card** | Every key found, its type and size, and the record. |
| **DMARC card** | The policy in words, report permissions, and *Every tag, explained*. |
| **Delivery extras** | MX, TLS-RPT, MTA-STS and BIMI, each with a *How to add it* guide when missing. |

Each finding has a coloured dot: green **pass**, amber **warn**, red **fail**. Most warnings and failures have a **Fix:** line.

### Step labels

Each step in *How do I get to 100?* carries tags:

| Tag | Meaning |
| --- | --- |
| **One DNS record** | A single TXT record; minutes of work. |
| **Some setup** | Needs a change at your mail provider or a small file hosted somewhere. |
| **Take it slowly** | Changes what happens to real mail; do it after the others and watch your reports. |
| **Check first** (amber) | Usually safe, but confirm your real senders pass first. |
| **Can stop real mail** (red) | DMARC `quarantine`/`reject`. Real mail that fails will go to spam or be refused. |

## Share a result

The address bar updates after each check:

```
https://ry-ops.github.io/signet/?domain=example.com&selectors=selector1,google
```

Opening that link runs the same check straight away. Nothing about the result is stored; the person you send it to runs a fresh lookup.

## After you change DNS

DNS answers are cached. A change can show up in seconds or take up to a day (the record's TTL, plus any negative caching of "no such record"). If Signet still shows the old record, wait and check again — see [Troubleshooting](Troubleshooting#i-changed-a-record-but-signet-still-shows-the-old-one).

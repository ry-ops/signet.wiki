# SPF — who may send

**Sender Policy Framework** ([RFC 7208](https://www.rfc-editor.org/rfc/rfc7208)) is a TXT record at your domain listing the servers allowed to send its mail. A receiving server checks the connecting server's IP against it.

```
example.com.  TXT  "v=spf1 include:_spf.google.com include:sendgrid.net ~all"
```

## What Signet checks

| Check | Result |
| --- | --- |
| A `v=spf1` record exists | Fail if missing — anyone can claim to send for you. |
| **Exactly one** SPF record | Fail if there are two or more (receivers return an error). |
| **Every `include` and `redirect` is followed**, recursively | Shown as an expandable tree. Loops and includes that point at names with no SPF record are errors. |
| **DNS lookups ≤ 10** | Fail above 10. |
| **Void lookups ≤ 2** | Fail above 2; a warning for 1–2. |
| The ending (`all`) | `-all` and `~all` pass; `?all` and no `all` warn; **`+all` fails**. |
| `ptr` mechanism | Warning — deprecated by RFC 7208 §5.5, slow, ignored by some receivers. |
| `mx` mechanism pointing at more than 10 MX hosts | Error. |
| Macros (`%{…}`) | Noted; can't be expanded from a browser. |
| Record over 450 characters | Warning — can push DNS answers past 512 bytes. |

## The 10-lookup limit

Checking SPF may take at most **10 DNS lookups**. These count:

- `include`, `a`, `mx`, `ptr`, `exists`, and the `redirect` modifier
- **including every lookup inside the records you include**

These don't: `ip4`, `ip6`, `all`.

Go over and receivers return a **permanent error** (`permerror`), which counts as an SPF **fail for every message** — your real mail included. Nobody tells you; it just quietly starts failing. It creeps up because each service you add (newsletter tool, helpdesk, billing) asks for an include, and some includes contain several more.

**How to get back under 10:**

1. Remove includes for services you no longer use.
2. Check whether a service needs SPF at all — many send with their **own** domain in the envelope sender and only need DKIM for your domain.
3. Replace an include with the `ip4`/`ip6` ranges it publishes ("flattening"). This works but you must keep it up to date when the provider changes ranges.

## Void lookups

A **void lookup** is a mechanism that points at a name returning nothing (no A, AAAA or MX records, or NXDOMAIN). RFC 7208 lets receivers fail SPF after **2**. They are usually leftovers — an `a:` for a host that was retired, an include for a vendor that went away. Signet counts them and marks each in the tree.

## `~all` or `-all`?

- `~all` (softfail): "probably not us". With DMARC at `quarantine` or `reject`, this is the common choice, because DMARC decides what happens.
- `-all` (fail): "definitely not us". The strictest. Some receivers reject on SPF alone before DMARC is evaluated, so a forwarded message can be lost. It's the right choice for domains that **never send mail**, and fine for most domains once DMARC is at `reject`.

Signet awards the points for either. Its suggested record uses `-all` when the domain sends no mail (null MX) or DMARC is already at `reject`, and `~all` otherwise.

## Suggested record

If you have no SPF record, Signet builds one from your MX records. If your MX points at a known provider it adds that provider's include:

| MX looks like | Include added |
| --- | --- |
| Google Workspace (`*.google.com`) | `_spf.google.com` |
| Microsoft 365 (`*.mail.protection.outlook.com`) | `spf.protection.outlook.com` |
| Zoho Mail | `zohomail.com` |
| Fastmail (`*.messagingengine.com`) | `spf.messagingengine.com` |
| Proton Mail (`*.protonmail.ch`) | `_spf.protonmail.ch` |
| iCloud Mail | `icloud.com` |

Otherwise it suggests `v=spf1 mx ~all`. Either way, **add an include for every other service that sends mail as you.**

## Points

25 points: record 10, within limits 5, good ending 5, clean 5. See [Scoring](Scoring).

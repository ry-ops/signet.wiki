# DKIM — the signature

**DomainKeys Identified Mail** ([RFC 6376](https://www.rfc-editor.org/rfc/rfc6376)): your mail service signs each outgoing message with a private key, and publishes the matching public key in DNS at `<selector>._domainkey.<domain>`. A receiver reads the selector (`s=`) from the message's `DKIM-Signature` header, fetches the key, and checks the signature — proving the message came from someone holding the key and wasn't changed on the way.

```
selector1._domainkey.example.com.  TXT  "v=DKIM1; k=rsa; p=MIIBIjANBgkq…"
```

Many providers publish a **CNAME** instead (`selector1._domainkey.example.com → selector1.example.provider.net`) so they can rotate keys for you. Signet follows CNAMEs and shows where the key really lives.

## Finding keys: selectors

DNS can't list the names under `_domainkey`, so a key can only be found by guessing its selector. Signet checks:

- **Every selector you type**, and
- **40 common ones** used by large providers and senders:

```
default dkim mail smtp email key1 key2 selector1 selector2 google k1 k2 k3
mandrill mte1 mte2 s1 s2 smtpapi mx mxvault pm pm-bounces fm1 fm2 fm3
protonmail protonmail2 protonmail3 zoho zmail sig1 cm everlytickey1
everlytickey2 hs1 hs2 turbo-smtp dk mesmtp
```

(Microsoft 365 uses `selector1`/`selector2`, Google `google`, Proton `protonmail*`, Fastmail `fm1-3`, Mailchimp `k1`/Mandrill `mandrill`, SendGrid `s1`/`s2`/`smtpapi`, HubSpot `hs1`/`hs2`.)

They're looked up six at a time. If nothing is found and you typed nothing, the result is **Unknown**, not Fail — "not found" may only mean "not guessed". If you typed a selector and it has no key, that's reported by name. See [Getting Started](Getting-Started#find-your-dkim-selector) for finding yours.

## Checking a key

For each key found:

| Check | Result |
| --- | --- |
| `p=` present | Fail if the tag is missing. |
| `p=` empty | Warn: the key has been **revoked**. |
| `p=` is valid base64 | Fail if not. |
| **RSA key size** | Read from the key itself. **Under 1024 bits fails** (receivers reject it). **1024–2047 warns** (weak). 2048+ passes. |
| Ed25519 (`k=ed25519`) | Recognised; size shown. |
| `t=y` | Warn: testing mode — receivers may treat signatures as unsigned. |

### How the key size is read

The `p=` value is base64 of a DER-encoded public key — either a full **SubjectPublicKeyInfo** or a bare **RSAPublicKey**. Signet decodes it, walks the ASN.1 structure (SEQUENCE → BIT STRING → SEQUENCE → INTEGER) to the RSA modulus, strips any leading zero byte, and counts the bits. No crypto library is involved; see `rsaKeyBits` in [`site/js/dkim.js`](https://github.com/ry-ops/signet/blob/main/site/js/dkim.js).

## Rotating to a 2048-bit key safely

1. Generate the new key at your provider under a **new selector**.
2. Publish its record. Check it in Signet (type the new selector).
3. Switch signing to the new selector.
4. Wait about a week — messages already in flight are still checked against the old key.
5. Remove (or empty) the old key.

## Points

25 points: a key found 15, every key 2048 bits or stronger 10. Domains with null MX get both automatically. See [Scoring](Scoring).

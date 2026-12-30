---
title: DKIM Keys
description: "The one DKIM key that signs the mail of every domain on the server, the two CNAMEs each domain's zone carries, the 90-day rotation with its 7-day lead, the emergency rotation, the dkim commands and the admin page."
sidebar:
  order: 9
---

One key per server signs the mail of every domain on it and of the server's
own mail hosts. Each signing domain's zone carries two CNAME records that
never change, and the key itself is published in the server's zone, so the
server replaces its key without touching any domain's zone.

For the server `srv1.kerinci-data.test` and the domain `tambora-supply.test`:

```
; in the domain's zone, published once
d1.k7x2q9ab._domainkey.tambora-supply.test.  CNAME  d1._domainkey.srv1.kerinci-data.test.
d2.k7x2q9ab._domainkey.tambora-supply.test.  CNAME  d2._domainkey.srv1.kerinci-data.test.

; in the server's zone, rewritten at each rotation
d1._domainkey.srv1.kerinci-data.test.  TXT  "v=DKIM1; k=rsa; p=…"
d2._domainkey.srv1.kerinci-data.test.  TXT  "v=DKIM1; k=rsa; p=…"
```

- **`d1`, `d2`**: the two *slots*. One signs; the other holds the previous
  key, still published for mail in transit, or the next one, published
  ahead of use.
- **`k7x2q9ab`**: the server's *selector tag*, eight random characters made
  once and never changed, so that no other sender of a domain picks the same
  name. A signature's selector is `d1.k7x2q9ab` or `d2.k7x2q9ab`.
- An empty slot has no TXT; the server's `*._domainkey` record answers it as
  revoked until the slot is first filled.

Every mail domain whose DKIM is on publishes the two CNAMEs, and so do the
server's `mail-out.`, `mail.` and `bounces.` hosts. A key is RSA 2048. It is
never shown to an account holder: every domain on the server shares it, so
the panel keeps it to the server.

:::caution[Zones hosted elsewhere]
The panel writes the CNAMEs into every zone it hosts. A domain whose DNS is
at another provider fails DKIM until its owner adds the two CNAMEs there;
the account holder sees them on the mail service's **Sender Verification**
tab, and the [account docs](docset:account/email/sender-verification#dkim-records)
explain them.
:::

## Rotation

A key signs for 90 days. Seven days before that, the next key is published
in the other slot, and it takes over when it is seven days old and every
authoritative name server of the server's zone answers it. The old key
stays published; its slot is filled again 83 days later, at the next
rotation. A daily task in the panel's worker does each step when it is due.

| State | Meaning |
| --- | --- |
| **Published** | In DNS and installed in rspamd; nothing signs with it yet. |
| **Active** | Every domain signs with it. |
| **Retired** | No longer signs; still published, so that mail signed with it before the switch still passes. |
| **Revoked** | Published as empty (`p=`), no longer installed: mail signed with it fails. Only after an emergency rotation. |

The switch moves every domain's selector at once. rspamd's workers pick it
up within five minutes; both keys are installed and published meanwhile,
so no message goes out unsigned or fails.

## Rotating now

The page **DKIM Keys** under **Mail** shows the slots, their states and
ages, and the next step, and offers three rotations. `elpanctl` does the
same:

```
elpanctl dkim status
elpanctl dkim rotate
elpanctl dkim rotate --immediate
elpanctl dkim revoke
```

| Rotation | What happens |
| --- | --- |
| **Rotate** (no option) | The next key is published now, if none is yet. It starts signing after the 7-day lead, as at a scheduled rotation. |
| **Rotate Immediately** (`--immediate`) | The next key is published if needed and starts signing five minutes later at the earliest, once every authoritative name server answers it, without the lead. The old key is retired, still published. |
| **Emergency Rotation** (`dkim revoke`) | A fresh key is made, even if one is already published and waiting (it would have leaked too); it starts signing five minutes later at the earliest, once every authoritative name server answers it, and the old key is then revoked at once. |

:::danger[Emergency rotation]
Use it when a key may have leaked, e.g. after a break-in on the server. Mail
still in transit that the old key signed fails DKIM, and under the domains'
DMARC policies it may be rejected. That is the point: nobody can sign with
the leaked key any more.
:::

Each slot's TXT has a TTL of five minutes (300 seconds), and a new key
starts signing no sooner than five minutes after it was published, in every
mode. A resolver, or a receiving server's DKIM check, keeps an answer for
its TTL; a slot looked up just before it was refilled would otherwise
still hold the previous key and fail the new key's signatures.

The switch of `dkim rotate --immediate` and `dkim revoke` therefore comes
five minutes after the new key was published at the earliest. The rotation
is asked for at once (a rotation already in progress, or a server without a
key yet, is refused there), and the command returns once it is asked for,
saying which slot the new key is in and its state; the switch then happens
in the background, as from the admin page. `--wait=SECONDS` follows the
switch instead, up to that many seconds (`--wait=900`), and fails (exit 1)
if it has not happened by then; it still happens in the background, or the
daily task completes it. `dkim status` says where it is, and which name
server does not answer the new key yet. `dkim revoke` asks first, so give
it `--yes` in a script. From the admin page, the switch runs in
the worker, which comes back when the five minutes are up and keeps checking
for about 20 minutes more before it leaves the switch to the daily task.
Two rotations asked for at the same moment run one at a time: the second is
told that a rotation is already in progress.

:::tip[Two immediate rotations in a row]
Each rotation fills the slot that does not sign, which holds the key that
signed until the previous rotation. Rotating twice within minutes replaces
a key that mail in transit may still be signed with: `dkim rotate` warns
when the key it replaces stopped signing less than seven days ago, and the
admin page's confirmation says so. Wait a few days between two rotations
unless the key leaked.
:::

---
title: License
description: "The server's Elpan license. Activating, refreshing and deactivating, single-use activation keys and moving a license to another server, the states a license goes through and what each one stops, enforcement, what the server sends, and the public attestation."
sidebar:
  order: 14
---

Every Elpan server holds a signed license document from Elpan's license
server, refreshed daily. The panel works out from it, its own clock and
what the server holds which state the license is in, and shows that state
on the **License** page, in a banner and in `elpanctl license status`.

A lapsed license never touches hosting: sites, mail (in and out, IMAP,
POP and webmail), DNS, databases, cron, backups, certificate renewals and
the account panel keep working in every state. What stops is growth,
updates, and the Elpan-provided
[preview domain](../ai-features/site-builder/preview-domain.md).

Paid editions include an automatic `<slotid36>.elpan.dev` preview domain
whose direct DNS records and wildcard certificate are managed and delivered
centrally by Elpan's license server (no server-side DNS zone for
`elpan.dev` is created). Trial licenses do not include a preview domain by
default; ask Elpan support to enable it if you need previews during a
trial.

## Activate

A license comes with an activation key, `ELPAN-XXXXX-XXXXX-…`. A new
server is activated by `install.sh --license <key>` before it installs
anything ([Install a server](../installation/install-a-server.md)), and
the panel adopts what `install.sh` wrote. To activate a
server later, enter the key on the **License** page (**Administration** ›
**License**), or:

```
elpanctl license activate <key>
```

A key works once: the activation it makes uses it up. Activating the same
server again with it while that activation stands only fetches a fresh
document; any other use is refused as used (`key_used`). A key also needs
a free slot: a license whose slots are all taken refuses it
(`no_free_slot`) until a server holding one is deactivated. An activated
server takes another license only once it is deactivated; deactivating
shows the current license's next key.

## Move to another server

Deactivate the old server, write down the new activation key it shows,
and activate the new server with that key.

```
elpanctl license deactivate
```

or **Deactivate** on the old server's **License** page. Deactivating
releases the slot and answers with a new key for the license, shown once,
in the command's output (`activationKey`) or in a dialog on the page. It
is not stored anywhere on the server, so copy it before you close the
dialog or the terminal. Issuing it revokes any other unused key of the
license.

A deactivated server gets no more updates, its `<slotid36>.elpan.dev`
[preview domain](../ai-features/site-builder/preview-domain.md) stops resolving (and
the panel deletes its local preview host, certificate, and private key),
and once the license is enforced it takes no new accounts or domains and
the AI assistant stops. Sites, mail and DNS keep working. Activating the
new server with the same license reuses the license's preview slot and its
wildcard certificate.

:::caution[Reinstalling]
Deactivate before you reinstall a server, and install it again with the
new key (`install.sh --license <new key>`). Running `install.sh` again on
a server that is still activated keeps its activation.
:::

Ask whoever sold you the license, Elpan or the company you bought it from,
for a key when you can't get one by deactivating:

- the old server is dead, or was wiped without deactivating: its
  activation still holds the slot, and only the seller can release it.
  A replacement server can't be installed before that, so ask at once;
- the key is lost, or used already;
- deactivating came back without a new key: the license is cancelled, or
  the license server had already ended the activation. The command and the
  page say so.

## States

| State | When | What it changes |
| --- | --- | --- |
| `valid` | The document verifies, is not past its end, and was refreshed lately. | Nothing. |
| `stale` | No successful refresh for 7 days; the document is still valid. | A yellow banner in the admin app. Check that the server can reach the license server. |
| `over_limit` | The server holds more accounts (or another counted thing) than the license allows. | A yellow banner. Up to 10% over is a warning; beyond it, new accounts are refused when the license is enforced. |
| `grace` | The document has expired (it was not refreshed for 30 days) or the license's term ended, for up to 14 days. | A red banner and an e-mail. When the term has ended, updates have stopped: the repository refuses the token from that moment (**Updates until** on the **License** page). Nothing else is refused yet, and the preview domain stays active. |
| `lapsed` | After `grace`. | A red banner. Updates stay stopped if the term has ended, and the server's `<slotid36>.elpan.dev` [preview domain](../ai-features/site-builder/preview-domain.md) stops resolving; when the license is enforced, new accounts, new domains and the AI assistant stop. Account holders see a notice in their panel and the sign-in pages show "Unlicensed Elpan installation". |
| `unlicensed` | No license document, within 30 days of upgrading to the first release with licensing. | A red banner with **Enter a license**. Afterwards the server is `lapsed`. |

Every change of state is logged and mailed to the server's own `root`
mailbox, which forwards to the `--admin-email` addresses
([System mail](../mail/system-mail.md)), saying what happens next and
when.

### Enforcement

A license is *enforced* when its document says so, or when there is no
document after the 30-day window; otherwise the panel only reports. While
enforced:

| Refused | When |
| --- | --- |
| A new account | `lapsed`, or the accounts limit and 10% more reached. |
| A new domain | `lapsed`. |
| New work for the AI assistant | `lapsed`, or a license without the AI add-on. Past conversations stay readable. |

Everything else, including suspending, deleting and editing accounts,
signing in to the admin app and entering a license, always works.

## Refresh

The panel refreshes the license by itself once a day, and retries a
failed refresh. The document stays valid for 30 days while refreshes fail,
so a server that cannot reach the license server for a few days loses
nothing.

To refresh now: **Refresh now** on the **License** page, or

```
elpanctl license refresh
```

A refusal from the license server, such as for a suspended or cancelled
license, is shown on the page. The document stays and runs out through
`grace` on its own.

## What the server sends

With the activation and every refresh:

- the elpan-panel version and the OS release;
- the usage: accounts (active and suspended), their domains and their
  mailboxes, as counts;
- as signals only, never what the license binds to: `sha256` of
  `/etc/machine-id`, the host name, the primary IPv4 and IPv6
  addresses, and the addresses the server serves its sites on (its IP
  address groups' and its own), which the attestation lists and Elpan's DNS
  uses to publish direct `A` and `AAAA` records for the server's
  [preview domain](../ai-features/site-builder/preview-domain.md).

Nothing about account holders' customers: no domain names, no e-mail
addresses. The **License** page shows exactly what this server sends.

## The public attestation

With every document the license server signs a small public statement,
the *attestation*: the edition, the license server's view of the license
(`active`, `grace`, `suspended`, `cancelled`), and this server's host name
and addresses. The server serves it at `/.well-known/elpan/license`, on
its bare host name and on its bare IP addresses. Anyone can check a
server with the license server on elpan.io's [Verify a
server](https://elpan.io/verify/) page, by its URL, host name or IP
address; the **Verify** link on the **License** page and the About pages
opens it for this server (`https://elpan.io/verify/?q=<host name>`, and
in `elpanctl license status`, `attestation.verify`).

The licensee's name appears in it only if you ask Elpan to make it public.
The **License** page says whether it is.

## Status on the command line

```
elpanctl license status
elpanctl license status --format=json
```

`elpanctl` also warns on stderr in `grace` and `lapsed`, and the SSH
login message says so.

---
title: Mail policies
description: Set server-wide defaults and enforced rules for mail authentication, protocol access, rate limits, quotas, and retention across every provider, account, mail domain, and mailbox.
sidebar:
  order: 5
---

Mail policies follow a five-layer hierarchy from the server down to each individual mailbox:

```text
Server → Hosting provider → Account → Mail domain → Mailbox
```

Every layer above **Mailbox** can set a **default** value and optionally mark it **Enforced**.

- **Not enforced:** Lower layers inherit the value when they leave their own setting empty, and may override it.
- **Enforced:** Every layer below uses the enforced value. Lower-layer overrides remain stored in case enforcement is later lifted, but have no effect while enforcement stands. The highest enforcing layer always wins.
- **Enforced as minimum:** The four authentication policies are enforced this way. A lower layer can be stricter than the enforced value, never weaker, and when several layers enforce, the strictest applies. The weakest value (**Allow password**, or trusted devices or device approval on) sets no minimum.

## Managing server-wide policies

Open **Mail → Mail Policies** in the admin panel (`/email/policy`), or manage them via the Admin API and `elpanctl`:

```bash
elpanctl server mail-policy view
elpanctl server mail-policy edit --pop3-access=false --pop3-access-enforced
elpanctl server mail-policy edit --quota=5Gi --rate-limit=100/PT1H
```

`--quota` is a [size](../accounts/limits.md#sizes): `5Gi` is 5 GiB, `5G` is
5 GB.

You can also view and edit policies for a specific hosting provider or
account from their detail pages in the admin panel, or via `elpanctl`
(`server` is the [default provider](../providers/default-provider.md)):

```bash
elpanctl provider mail-policy view server
elpanctl provider mail-policy edit server --quota=2Gi --quota-enforced

elpanctl account mail-policy view tambora
elpanctl account mail-policy edit tambora --modern-auth-password-policy=passwordless --modern-auth-password-policy-enforced
```

## Policies in the hierarchy

All 16 mailbox and submission policies participate in the five-layer chain:

- **Authentication Policy:** traditional password authentication, modern (browser-based) authentication, trusted devices, approval on another device.
- **Email Access Policy:** IMAP, POP3, SMTP submission, Sieve (ManageSieve), DAV (CalDAV/CardDAV), MCP (AI apps through the [mailbox MCP server](../ai-features/mailbox-mcp-server.md)). Webmail is always on.
- **Account Policy:** outbound submission rate limit, allowed IP addresses, spam score threshold, default mailbox quota, dual-delivery relay copy, and mail retention ("Delete mail older than").

## Explicit lower-layer overrides

When a higher layer sets a non-enforced default for **Mailbox Quota** or **Delete mail older than**, a lower layer can explicitly opt out:

- Enter `unlimited` in **Mailbox Quota** to remove the quota for that provider, account, mail domain, or mailbox.
- Enter `never` in **Delete mail older than** to keep mail indefinitely despite a parent's default retention period.

Leaving either field empty inherits from the parent layer.

## MCP access

**MCP (AI Apps) Access** decides which mailboxes AI apps may use, where the
server's switch and the account holders' **AI apps can read mailboxes**
decide for every mailbox at once. It is apart from the protocols the AI
apps reach the mailbox through: IMAP or submission off leaves the AI apps
working, and MCP off leaves the mail clients. DAV off keeps the AI apps
from the mailbox's calendars and contacts as well.

Off, the mailbox MCP server refuses the mailbox's AI apps at their next
request, and the consent screen refuses a new one. Nothing is disconnected:
the connections work again once it is on.

```bash
elpanctl server mail-policy edit --mcp-access=false --mcp-access-enforced
```

## Destructive retention confirmation

Shortening the effective retention period or turning on **Enforced** while the effective retention period is finite can permanently delete mail across every affected mailbox on the next nightly run. Both the admin panel and the API/CLI require explicit confirmation (`expiryAcknowledgement: true` on the API) naming the number of affected mailboxes before saving.

## How changes take effect

A change applies from the next connection or sign-in, on every protocol, for
the AI apps and for outgoing rate limits.

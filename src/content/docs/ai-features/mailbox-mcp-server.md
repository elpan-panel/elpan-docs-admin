---
title: Mailbox MCP server
description: "Domain users connect their mailbox to Claude, ChatGPT or another MCP client at https://<mail server>/mcp. The server's switch, on by default, what turning it off does, the account holders' own switches, and the limits per mailbox."
sidebar:
  order: 6
---

Every Mail Server on the server, the host webmail is on, also serves an MCP
server for its mailboxes at `https://<mail server>/mcp`, e.g.
`https://mail.tambora-supply.test/mcp`. A domain user adds that address to
Claude, ChatGPT or another MCP client, signs in at their account's identity
provider, and chooses what the app may do with their mailbox: read it,
also organize it, or also send from it. Webmail's **Settings** → **AI apps**
page does the adding for the common apps.

It isn't the server's [MCP server](connect-an-ai-client.md), nor the
account holder's: it reaches one mailbox, as its user, and nothing else.
[Connect a mailbox to an AI app](docset:account/ai/connect-a-mailbox)
in the account docs has what the user and the account holder see.

## Who decides

| Who | What | Default |
| --- | --- | --- |
| You | Whether the server offers it at all | On |
| The account holder, per Mail Server | **AI apps can read mailboxes** | On |
| You, a hosting provider or the account holder, per mailbox | **MCP (AI Apps) Access** in the [mail policies](../mail/mail-policies.md#mcp-access) | On |
| The account holder, per Mail Server | **AI apps can send mail** | Off |
| You | Tool calls per mailbox a minute, recipients per mailbox an hour | 60, 20 |
| The account holder, per Mail Server | **Recipients AI apps may send to an hour**, at most yours | Yours |
| The domain user, per app | The level they consent to | Read |

Each one is read at every request an AI app makes, so a change takes effect
at its next one.

Mail an AI app sends goes out as the mailbox's, under the same sending
limits and checks as mail from webmail. It never sends to more than 10
recipients in one message and can't delete mail for good, set up filters
or forwarding rules, or change a credential.

Nothing runs until an AI app calls: a server where nobody connects one
spends no memory on it.

The email access log names the AI app, with the protocol `mcp`, for each
mailbox it reaches, its calendars and contacts included. The app is asked
for the scopes `openid profile email offline_access elpan:identities` and
one of the levels `mailbox:mcp:read`, `mailbox:mcp:organize` and
`mailbox:mcp:send`.

## Limits

An AI app works at machine speed, and a message it reads can try to turn it
against its user, so every mailbox has limits of its own, shared by every
app connected to it, however many and from wherever:

| Limit | Default | |
| --- | --- | --- |
| **Tool calls per mailbox a minute** | 60 | Twice as many at once after a quiet spell. At most 4 calls run at the same time, whatever the number. |
| **Recipients per mailbox an hour** | 20 | Mail sent by AI apps; a message to three people spends three. An account holder can set a lower number for a Mail Server's mailboxes, not a higher one. 0: no AI app sends mail on this server, and the send level isn't offered. |

Both are on **Security** → **OAuth Clients** in the admin app, with
**Edit**, and on the command line:

```bash
elpanctl server edit --mailbox-mcp-call-limit=120
elpanctl server edit --mailbox-mcp-send-limit=50
```

`server view` shows them as `mailboxMcpCallLimit` and `mailboxMcpSendLimit`.
A change applies at the app's next call; a lower number of recipients
counts the hour's sends already made.

A call over a limit is refused with when to try again (an MCP tool error
and a `Retry-After` header), and a message over the hour isn't sent. Neither
disconnects the app. The email access log marks the app's row **Rate
limited**, with when it last was. These sit on top of the mailbox's own
sending limits, which still apply to every message.

The edge has a rate-limit class for the endpoint, `mcp`: `/mcp` on a
webmail host, 20 requests a second with a burst of 200 and 100 at once, per
client address and host. Unlike other requests to a site's dynamic pages, it
doesn't count toward the per-site or the per-client caps, because one AI
provider's address carries the apps of many mailboxes on many domains. A
customer website's own `/mcp` is an ordinary dynamic request. An address in
`/etc/elpan/nginx/ratelimit-exempt.d/` is exempt from this class too
([configuration drop-ins](../operations/configuration-drop-ins.md)); the
panel's limits per mailbox still apply to it.

## Turning it off

**Mailbox MCP server** is on **Security** → **OAuth Clients** in the admin
app, with **Edit**, and on the command line:

```bash
elpanctl server edit --mailbox-mcp=off
elpanctl server edit --mailbox-mcp=on
```

`server view` shows it as `mailboxMcpEnabled`.

Off, every AI app's request on every mailbox of the server is refused,
whatever the account holders allow, and webmail's **AI apps** page goes
away within a minute. Nothing is disconnected: the users' connections and
the account holders' switches are kept, and work as before once you turn
it on again.

---
title: System mail
description: "Where root's mail, the mail system's own notices, the server's abuse reports and the panel's notices to you land, how --admin-email forwards them to you, and how postmaster@ and abuse@ are answered on every domain."
sidebar:
  order: 5
---

The server generates mail for you, its administrator: the output of
`root`'s cron jobs, the mail system's own alarms and `MAILER-DAEMON`
reports, a copy of every abuse report sent to a hosted domain, and the
panel's notices. All of it lands in one mailbox on the server, and
`--admin-email` is what gets it to a person.

## Your mailbox on the server

Mail addressed to `root`, to `root@<server hostname>`, or to
`postmaster@` and `abuse@` on any of the server's own hostnames is
delivered into the server's own maildir,
`/var/lib/elpan/system/mail/Maildir`. That mailbox has no login; the
maildir is readable as root, and nothing else opens it.

So the server forwards it. `--admin-email` names the addresses:

```
elpan-maint server init <hostname> --admin-email=ops@kerinci-data.test
elpanctl server edit --admin-email=ops@kerinci-data.test --admin-email=oncall@kerinci-data.test
elpanctl server edit --admin-email=
```

The option is repeatable, and the addresses given replace the whole list;
passed once with an empty value, it clears the list. `server view` shows
the list (`adminEmails`). In the [server API](../integrations/server-api.md)
it's `adminEmails` on `/api/v1/server`, a list of strings. The local copy
is always kept, so a destination that bounces or is removed later loses
nothing.

:::caution[An empty list is accepted]
`install.sh` asks for one, but takes none for an answer, and with `-y` it
doesn't ask. With no address, system mail accumulates
unread in the maildir; the admin panel's home page asks for one, and
`elpan-check` warns, until there is one. Neither sees an address that nobody
reads: check the list when the admin users change.
:::

A destination can't have a quoted local part (`"john doe"@example.com`):
it is written into configuration, and the panel refuses it.

## What arrives there

| Mail | Source |
| --- | --- |
| `root`'s cron output and anything else addressed to a bare local part | The host. |
| `MAILER-DAEMON` reports and the mail system's `resource` and `software` alarms | The outgoing mail system. Its reports leave with a `From` on the server's own name, so a copy that reaches an outside address passes authentication. |
| A copy of every `abuse@<domain>` report | Each hosted domain, see below. |
| A rule-started [Outgoing Mail Quarantine](./outgoing-quarantine.md), and each would-be quarantine of a rule in Observe mode | The panel. |
| An account's request for help signing in ([Sign-in Help Requests](../accounts/sign-in-help-requests.md)) | The panel. |
| A change of the state of the server's [license](../operations/license.md#states), a lock in a [backup location](../backups/locations.md) that you have to clear, and [backups that fail, aren't made or stop resisting ransomware](../backups/what-is-backed-up.md#when-backups-fail), and [damaged backups or maintenance that fails or stops](../backups/verify.md#what-the-server-tells-you). | The panel. |
| The domains whose [mail relayed to the holder's own server](./relay-to-own-server.md) has waited for more than six hours, at most once a day. | The panel. |
| Certificates that end soon, and names that can't get one ([Who is told about a problem](../certificates/index.md#who-is-told-about-a-problem)) | The panel. |
| New security advisories for the applications on the accounts' sites, and for a plugin the panel put there itself ([Advisories](../websites/web-applications.md#advisories)) | The panel. |
| The digest of a finished mass upgrade ([Upgrade Runs](../websites/upgrade-runs.md)) | The panel. |

The panel's notices are plain text and carry no branding: they land
beside cron output and alarms, and read like them.

## postmaster@ and abuse@

The standards need both addresses on every domain. The server answers
them without anything to set up, per domain:

| Address | Delivered to |
| --- | --- |
| `postmaster@<hosted domain>` | The owning account's system mailbox. |
| `abuse@<hosted domain>` | The owning account's system mailbox, **and** `abuse@<server hostname>`, i.e. you. |
| `postmaster@` and `abuse@` on the server's own hostnames | Your mailbox above. |

Every abuse report therefore reaches both the party who can act on it
and the party who answers for the server.

`postmaster` and `abuse` are reserved names: no account can create a
mailbox, forwarder or any other address with them, so the routing can't be
overridden or lost.

:::note[The account's system mailbox]
Each account has one mailbox of its own, `<account>@<server hostname>`,
for its domains' `postmaster@` and `abuse@` and its cron output. It has no
password; the account holder reads it from their panel, and it keeps mail
for 30 days ([account docs](docset:account/email/system-mailbox)).
It isn't reachable from outside: the server hostname accepts only
`postmaster@` and `abuse@` from the internet and refuses every other
address, so nobody can mail or enumerate the accounts.
:::

## What is not here

- An account's cron output goes to that account's system mailbox, not
  to yours.
- A readable `root@<server hostname>` mailbox in the admin app doesn't
  exist yet; the forward is the way to read the mail.

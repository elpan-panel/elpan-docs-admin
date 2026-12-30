---
title: Suspend, terminate and delete an account
description: The three ways to take an account out of service. What a suspension cuts off and how it is reversed, what termination adds, the grace period and automatic deletion, and what a deletion removes and keeps.
sidebar:
  order: 3
---

An account leaves service in stages, each one more final than the last:

| Status | How it gets there | What it means | Way back |
| --- | --- | --- | --- |
| **Suspended** | **Suspend**, `account suspend` | Disabled at every level. Nothing is deleted. Incoming mail is deferred. | **Unsuspend**, `account unsuspend` |
| **Pending deletion** | **Terminate**, `account terminate` | Disabled the same way, frozen, and waiting for its deletion. Incoming mail is rejected. | **Restore**, `account restore`: back to suspended |
| **Being deleted** | **Delete now**, `account purge run`, or the nightly schedule | The deletion is running. | None |

Suspension is for an account that may come back, e.g. an unpaid invoice.
Termination is the start of the deletion, and the panel treats the account
as one that is going away. The actions are in the **Status** section of the
account's page, each behind a confirmation, and every change of status is
logged on the server's `auth` syslog channel.

## What a disabled account loses

A suspended account and a terminated account are cut off the same way,
except where the table says otherwise. The account's data stays where it is,
locked, so that an unsuspension finds everything as it was.

| Access | What happens |
| --- | --- |
| The account panel, its API keys, its MCP tokens | Refused. A signed-in session ends on its next request. |
| SSH, FTP, mail sign-ins (IMAP, POP3, submission) | Refused, for a password and for a key alike. |
| Running processes, app servers, containers | Stopped. The account's own systemd user manager is taken down. |
| Cron jobs | Not run, and the crontab cannot be edited. |
| Websites | Answer **503** with a page that says the account is suspended. The ACME paths under `/.well-known/` still work, so certificates keep renewing. |
| DNS | Suspended: every record keeps answering, so what the domain uses elsewhere, e.g. mail at another company, goes on working. Terminated: the records the holder added by hand stop answering. The records the panel generates (the zone's NS and SOA, the websites' and mail's addresses) keep answering, so the 503 page is reachable and the zone stays delegated and signed. |
| Databases | The database users are locked out. Nothing is dropped. |
| [Dynamic hosts](../dns-and-addresses/dynamic-hosts.md) | Updates are refused with `abuse`, on the identity provider and the mail server (by default `accounts.<domain>` and `mail.<domain>`) alike, and the names keep the addresses they had until the account is active again. |
| Incoming mail | Suspended: deferred with `450`, so the senders' servers retry for days and the mail arrives once the account is back. Terminated: rejected with `550`, because the mailboxes are going away. |
| Outgoing mail queued through a relay | Not sent. |
| Webhook endpoints (terminated only) | Disabled, and nobody is told. |

The panel's own gates (the account panel, the API, MCP), FTP and the mail
sign-ins read the status live and refuse at once. The rest is done by a
background worker and lands a few seconds after the status changes.

:::note[No credential reset while disabled]
**Setup link**, **Set password**, `account reset` and `account
reset-password` are
refused for a suspended or terminated account: writing a password to the
host would lift the lock that the suspension put on the Unix account.
:::

## Suspend and unsuspend

```
elpanctl account suspend <username> [--reason=<text>]
elpanctl account unsuspend <username>
```

Each prints the account's new status:

```
username  shop
status    suspended
```

Unsuspending restores everything the suspension stopped, from the account's
current settings: its app, git and Matrix servers answer again, and the
containers of an account with persistent services start
([Limits](./limits.md#persistent-services)); websites and database
logins come back; deferred mail flows in. Neither command
works on a terminated account: the only ways out of **Pending deletion**
are **Restore** and the deletion.

`account suspend --reason=<text>` keeps a reason with the suspension. An
account can also be suspended by its provider, or by a suspension of the
provider itself; each reason is kept apart, and `account
unsuspend` lifts yours and the provider's, not the provider's own
suspension ([Suspension
holds](../providers/suspend-terminate-move.md#suspension-holds)).

## Terminate

```
elpanctl account terminate <username> [--yes]
```

Termination asks for confirmation on a terminal; `--yes` confirms without
asking, and a script without a terminal must pass it. It disables the account
like a suspension, and marks it pending deletion. From then on the account
is *frozen*: its limits cannot be edited and no domain can be added. Its
incoming mail is rejected rather than deferred, the DNS records its holder
added by hand stop answering, its webhook endpoints are disabled, and the grace period starts: the account's page shows the status
**Pending deletion**, the date in **Terminated**, and **Can be deleted
from** the date the grace period ends, or **Deleted automatically** on that
date when automatic deletion is on.

Termination deletes nothing. The account stays in this state until you
delete it, the schedule does, or it is restored.

### Restore

```
elpanctl account restore <username>
```

**Restore** takes a terminated account back out of the deletion flow. It
comes back **suspended**, never active: re-enabling it is a separate,
deliberate `account unsuspend`. Incoming mail goes back from rejected to
deferred, and the DNS records its holder added answer again. A restore is refused once a deletion of the account is queued,
running or failed.

## The grace period and automatic deletion

Two server settings, shown under **Settings** on the **Deletions** page
(**Accounts** › **Accounts** › **Deletions**), where **Edit** changes them,
and in `server edit`:

| Setting | Default | Meaning |
| --- | --- | --- |
| Grace period | `P30D` (30 days) | How long a terminated account waits before it can be deleted. Deleting it sooner needs **Delete now**, or `--now` on the command line. An ISO 8601 duration. |
| Automatic deletion | off | Whether the server deletes accounts whose grace period has ended, every night, at most ten a night, keeping their backups. |

```
elpanctl server edit --account-purge-grace=P30D --account-purge-automatic=on
elpanctl account purge due [--dry-run] [--limit=<n>]
```

`server view` prints the current settings (`accountPurgeGracePeriod`,
`accountPurgeAutomatic`). `account purge due`
does what the nightly schedule does, on demand: it queues the deletion of
the terminated accounts whose grace period has ended, ten at most unless
`--limit` says otherwise, and prints them (`due`, and `queued`); while
automatic deletion is off, or with `--dry-run`, it only lists them.

## Delete

:::danger[Nothing undoes a deletion]
A deletion removes the account and everything it owns: its DNS zones,
hostnames, mailboxes, websites, databases, certificates, home directory and
Unix users. Its backups are kept by default, but they don't bring the
account back: a restore needs the account it came from, and the username
can't be used again. What you can do is download the snapshots and put
their files and dumps into a new account by hand ([Retired assets and
deleted accounts](../backups/what-is-backed-up.md#retired-assets-and-deleted-accounts)).
:::

Only a terminated account can be deleted. **Delete now** on the account's
page asks you to [confirm your identity](../admin-access/second-step-and-passkeys.md#confirm-your-identity) and to type the username, and skips the
grace period. On the command line:

```
elpanctl account purge run <username> [--now] [--final-backup] [--forget-backups] [--yes] [--no-wait]
elpanctl account purge preview <username>
```

| Option | Effect |
| --- | --- |
| `--now` | Skip the grace period. Without it, the command is refused until the grace period has ended, and says from when it will work. |
| `--final-backup` | Back the account up once more first. Fails the deletion when no backup location is set up or the backup fails. |
| `--forget-backups` | For an erasure request. It deletes no backup: it ends with the command that does, for you to run on the [maintenance host](../backups/retention-and-pruning.md#erase-an-accounts-backups). Not with `--final-backup`. |
| `--yes` | Answer the confirmation. Without a terminal the command refuses to run unless it is given. |
| `--no-wait` | Queue the deletion, print its task id and return, rather than following it. |

The deletion runs in a background worker. `account purge run` follows it
by default, with the step it is on and its last log lines, and returns
when it has finished: 0 when the account is gone, non-zero when the
deletion failed, with the reason. Ctrl-C stops following and leaves the
deletion running; `elpanctl task show <id> --follow` picks it up again
([Long jobs](../getting-started/elpanctl.md#long-jobs)).

An account that already has a deletion open, running or failed, gets that
deletion back rather than a new one, with the options it was asked with: a
`--final-backup` or `--forget-backups` that contradicts them is refused. A
failed deletion is resumed with `account purge retry`, not by running
`account purge run` again.

`account purge preview` prints what a deletion would remove (the
hostnames, DNS zones, databases, mail domains and mailboxes, the home
directory and the three Unix users) and what other accounts have that
depends on this one, which would stop it. It deletes nothing.

The server API does the same with `DELETE /api/v1/accounts/<username>`,
which terminates a live account and deletes a terminated one; see
[Server API](../integrations/server-api.md).

:::caution[The same request twice can delete]
The first `DELETE` on a live account only terminates it. The same request
made again after the grace period deletes the account, and with
`immediate=true` it deletes at once. A script that retries the request
must not retry it past the termination.
:::

### What a deletion does

A deletion is a job that runs through fixed steps and records each one: it
checks that the account can be deleted and marks it as being deleted; stops
its processes and discards its queued outgoing mail; takes the final backup
if asked; deletes what the account owns in dependency order (web
applications, web mounts, application servers, containers, databases,
credentials, mailboxes and other domain addresses, identity applications,
websites and mail, hostnames, certificates, and the DNS zones last); retires
its backups; waits until the databases are gone from their engines
and the zones from the name server; detaches and deletes the home
directory, clears the storage quota and deletes the three Unix users; and
deletes the account itself.

A database server that does not answer keeps the deletion **Waiting** for
up to 10 minutes, then fails it with the database named. The panel goes on
trying to drop the database meanwhile
([Housekeeping](../operations/housekeeping.md#deleted-databases-a-server-still-holds)).

A step that fails stops the deletion there; nothing retries it on its own.
When the cause is fixed, **Retry** or `account purge retry` resumes it from
that step. A deletion refuses to start while a hostname in one of the
account's zones, or an application on one of its identity providers,
belongs to somebody else, and while a
[removal of one of its domains](./remove-a-domain.md) is not finished.

### What a deletion keeps

- **The backups**, until they expire. With `--forget-backups` you get the
  command that deletes them now, and they stay until you run it on the
  maintenance host. See [Erase an account's
  backups](../backups/retention-and-pruning.md#erase-an-accounts-backups).
- **The deletion record**: who asked, when, the options, the steps and the
  log. It is never pruned.
- **The username.** It can never be used for a new account: the name lives
  on in the server's logs and in the holder's own records, and a new owner
  would be confused with the old one.
- **A DNS zone at Cloudflare or deSEC.** The panel deletes its own copy and
  never touches the zone in the holder's provider account; the deletion's
  log names each such zone, so that you can tell the holder.
- **The server's `auth` syslog lines**, the deletion's included.

Not kept: the account's own sign-in history in the
[Auth Log](../admin-access/auth-log.md). The domains become free for any
account once the zones are deleted. The panel sends nothing to the account
holder at termination or at deletion, since the only mailboxes it knows for
them are the ones being deleted: tell them through your own channel.

### Follow a deletion

The **Deletions** page lists every deletion with its state (**Pending**,
**Running**, **Waiting**, **Succeeded**, **Failed**), its current step, who
requested it and when it finished. A deletion's own page shows the steps
done and to come, why it stopped, when it last made progress, and its log;
a deleted account's page redirects there. On the command line:

```
elpanctl account purge list [--state=<state>] [--username=<username>] [--limit=<n>]
elpanctl account purge status <purge-id-or-username>
elpanctl account purge retry <purge-id> [--no-wait]
```

`account purge status` prints the deletion (`purge.state`,
`purge.currentStep`, `purge.lastError`, the steps done in
`purge.completedSteps`) and its log. `account purge retry` queues a failed
deletion again and follows it as `account purge run` does
([Long jobs](../getting-started/elpanctl.md#long-jobs)); `elpanctl task show
<purge-id> --follow` follows any deletion.

A deletion that goes quiet, e.g. because its worker was killed, counts as
failed once nothing has been heard from it for fifteen minutes, and a retry
resumes it.

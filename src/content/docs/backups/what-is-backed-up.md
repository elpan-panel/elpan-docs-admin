---
title: What is backed up
description: The assets the server backs up, their intervals, retention and exclusions, the schedule that runs the backups, backing up by hand, and what happens to the backups of a deleted account.
sidebar:
  order: 3
---

The panel creates the assets itself: one for each account's home directory,
one for each database and mailbox, one for its own database, and one for the
server's system files. Each asset has its own interval and retention policy.

| Asset | What it backs up | Interval | Keeps | Leaves out |
| --- | --- | --- | --- | --- |
| **Home directory** | `/home/<account>` | 3 days | 1 latest, 7 daily, 4 weekly, 6 monthly | Caches, `tmp/` and `*.tmp`, logs, the trash |
| **Database** | A SQL dump written before each run | 7 days | 1 latest, 4 weekly, 2 monthly | |
| **Domain user** (mailbox) | The domain user's mail location | 3 days | 1 latest, 7 daily, 4 weekly | Dovecot index files, the Spam and Trash folders, Maildir `tmp/` |
| **System database** | The panel's own PostgreSQL database (accounts, DNS, certificates, DKIM and OIDC keys) | 1 day | 1 latest, 7 daily, 4 weekly | |
| **System files** | `/etc/`, `/usr/lib/elpan/packages/` (installed optional package markers), account crontabs, systemd linger markers, panel uploaded brand/theme storage and config, mail-egress keypair, app-server config, SSH state, account-hold and suspension state, telemetry enrolment, [DNS cluster](docset:fleet/dns-cluster/) membership and, on its primary, a copy of its database with the zones and DNSSEC keys of every server in it, firewall blacklist, rspamd spam stats, and the system maildir | 1 day | 1 latest, 7 daily, 4 weekly | `etc/udev/hwdb.bin`, `etc/selinux/targeted/policy/**`, `etc/pki/ca-trust/extracted/**` |

What a backup leaves out, a restore leaves alone, a clean one (`--clean`)
too.

:::caution[A database is backed up once a week]
The interval is also how much you can lose: up to seven days of a shop's
orders, or three days of files and mail. Shorten it for what changes every
day ([Change the interval](#change-the-interval)).
:::

Non-SQL (Valkey) databases are transient caches and are not dumped; their
logins and ACLs live in the system database and are recreated on restore.

A successful run sets the asset's next earliest backup one interval ahead.
A failed run records the error on the asset and tries again two hours
later. `backup asset list --last-failed` lists the assets whose last run
failed, and `backup asset view <uuid>` shows one with its error, last run
and next earliest backup.

### Change the interval

```
elpanctl backup asset set-interval <uuid> <seconds>
elpanctl backup asset set-retention <uuid> --keep-daily=<n> --keep-weekly=<n> --keep-monthly=<n>
```

The interval is in seconds: 86400 is a day, and 0 takes the asset off the
schedule. Daily backups need a `--keep-daily` too. There is no default for
the whole server to change; to back up every database that exists now daily,
and keep a week of them:

```
elpanctl backup asset list --type=database --format=tsv --no-header | cut -f1 |
  while read -r id; do
    elpanctl backup asset set-interval "$id" 86400 </dev/null
    elpanctl backup asset set-retention "$id" --keep-daily=7 </dev/null
  done
```

A new retention policy applies to the snapshots taken from then on
([How long a snapshot is kept](retention-and-pruning.md#how-long-a-snapshot-is-kept)).

A database made later starts at seven days again, so run it again from time
to time.

## Incremental backups and deduplication

The first backup of an asset uploads all of it. Every one after that is
incremental: it uploads only the data that changed. Each snapshot is still
complete, so a restore needs no other snapshot, and removing an old one never
breaks a newer one.

Deduplication works across the whole location. Data that is already there,
from any account, isn't stored again: the same WordPress version in a hundred
accounts takes the space of one. What is new is compressed before it is
uploaded.

For the size of your bucket, this means:

- **More backups of a home directory or a mailbox cost little.** They add
  what changed, whether you back up every day or every three days.
- **A database costs more.** Each run writes a new dump, and changes spread
  over a large table make more of it new than you edited.
- **Photos and videos count in full, once.** They hardly compress, but are
  uploaded only the first time.
- **Removed backups free their space late:** after `prune`, and then after the
  days the lifecycle rule keeps old versions.

## When backups fail

The server mails you, to [system mail](../mail/system-mail.md), when:

- the active location can't be used, for example because its key expired or
  the bucket is full;
- an asset is more than a day late, counted from its last successful backup
  plus its interval;
- a lock in the location blocks the backups and nothing on the server can
  clear it;
- the location [stops resisting
  ransomware](ransomware-resistance.md#what-the-server-checks);
- the server has had accounts for a week and [no active
  location](locations.md#a-server-without-backups).

The first two are looked at every hour, and mailed when two looks in a row
find them: at most one mail a day while it lasts, and one when the backups
work again. A single failed run isn't mailed, because it is tried again two
hours later. The server's [telemetry](../operations/telemetry.md) and the
`backup.failed` [webhook](../integrations/webhooks.md) report each one, and
`backup asset list --last-failed` lists them.

The account holder sees these values in their panel but can't change them.

## Retired assets and deleted accounts

When the thing an asset backs up is gone (a deleted database, a removed
mailbox), the asset is *retired*: it leaves the schedule but stays, and so
do its snapshots, which you can still restore.

A deleted account's assets are retired too, and its last snapshots stay
until they expire, but they can't be restored: a restore puts a snapshot
back over what it came from, and the account is gone. Download them
instead ([Download a snapshot](restore.md#download-a-snapshot)): a home
directory or a mailbox as its files, a database as its SQL dump. The
username of a deleted account is never used again, so put them into a new
account, with another name, by hand. To delete the snapshots at once, see
[Erase an account's backups](retention-and-pruning.md#erase-an-accounts-backups).

## The schedule

The panel's workers back up every asset that is due, by themselves. An
asset is due when its next earliest backup has passed. Nothing needs to be
set up beyond an active backup location; without one the schedule does
nothing.

Once a minute, and again whenever a backup task ends, the schedule queues
the most overdue assets as *backup tasks*, one asset per task, until two
tasks are busy. Every queued or running backup and restore counts toward
the two, including those asked for in an account holder's panel or through
the server API. That keeps a long backlog to two backups at a time, and
keeps short the queue the workers share with the account holders'
web application jobs; a slot is refilled as soon as its task ends, so a run
of small mailboxes goes at the engine's pace. An asset that already has a
task is skipped, and one whose subject is gone is retired.

A scheduled task's initiator is `schedule:backup`, and each task sends a
`backup.succeeded` or `backup.failed` [webhook](../integrations/webhooks.md).
A task whose worker died is marked failed after 24 hours without news, and
finished tasks are deleted after 90 days.

When a task fails because the location can't be used, or on an unexpected
error, the schedule pauses for 15 minutes, so an unreachable location costs
a couple of failed tasks every quarter hour, not a failed task and a
webhook for every asset. Before each run the panel checks the location
under a short time limit, so an endpoint that is down fails at once with
the engine's reason; the engines themselves would retry for about fifteen
minutes. A backup that fails in the engine moves only its own asset two
hours on.

## Back up by hand

Account holders and providers can start a backup themselves with **Back up
now**: an account holder 10 single backups a day, and a provider two of a
whole account a day. These share the two slots of the schedule. You have no
such limit:

```
elpanctl backup asset backup <uuid> [<uuid> ...]
```

`backup asset backup` backs the assets up now, one after the other, in a
background worker; each one is a backup task of its own, as a scheduled
one is. It checks every asset before it starts, and refuses them all,
naming the asset, when one is unknown or can't be backed up now (no
location, nothing left to back up, a backup or restore of it already
queued or running). It then follows the job, showing the asset it is on
and a line for each asset done, and returns when the last one is done:
non-zero when any failed, which doesn't stop the others. `--no-wait`
queues it and prints its task ID; Ctrl-C stops following and leaves it
running ([Long jobs](../getting-started/elpanctl.md#long-jobs)).

```
elpanctl backup run [--class=<class>] [--dry-run]
```

`backup run` backs up every due asset now, the most overdue first, in a
background worker, reading them 50 at a time (`--batch-size`). Each asset
is a backup task of its own, and one that already has a task queued or
running is passed over. `--class` (`homedirectory`, `database`,
`emailaccount`, `systemdatabase` or `systemfiles`) limits it to one kind of asset, and
with `--dry-run` the task's log lists what it would do. It checks the
location once before the first backup, fails when any asset failed, and
retires the assets whose subject is gone.

:::caution[Don't put `backup run` on a timer]
The schedule makes `backup run` unnecessary, and its backups don't count
toward the schedule's two: a timer of your own beside the schedule runs
more backups at once than the schedule allows.
:::

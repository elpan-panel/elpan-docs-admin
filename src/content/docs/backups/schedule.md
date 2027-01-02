---
title: The backup schedule
description: How often everything on the server is backed up and how many snapshots are kept, set for the whole server, for a hosting plan or for one asset, how far back that goes, how many backups run at once, and how to tell whether the server keeps up.
sidebar:
  order: 3.5
---

Each asset's interval and retention come from the first of these that sets
one:

1. the asset itself;
2. the [hosting plan](../accounts/hosting-plans.md) its account is on;
3. the server's default for that type of asset;
4. Elpan's own, listed in [What is backed up](what-is-backed-up.md).

The two are looked up separately: a plan that sets the interval of databases
leaves their retention to the server's default.

## Set a default

**Server → Backups → Schedule** in the admin app has a card for each type of
asset. On the command line:

```
elpanctl backup schedule view
elpanctl backup schedule set-default <type> [--interval=<seconds>] [--keep-daily=<n>] [--keep-weekly=<n>] ...
elpanctl backup schedule reset-default <type>
```

The types are `homedirectory`, `database`, `emailaccount`, `systemdatabase`
and `systemfiles`. Back up every database every day, and keep two weeks of
them:

```
elpanctl backup schedule set-default database --interval=86400 --keep-daily=14
```

A change reaches every asset that has no value of its own, and every one made
later. With a shorter interval the next backups are spread over one interval,
so they don't all start at once.

:::caution[Daily databases upload more]
Each backup of a database is a new dump, read and uploaded almost in full,
while a home directory or a mailbox adds only what changed. With the default
retention every one is kept for four weeks. Watch
[the load](#does-the-server-keep-up) after you shorten their interval.
:::

### For the accounts of a hosting plan

The plan's page has the same cards for home directories, databases and
mailboxes:

```
elpanctl plan set-backup-schedule <plan> <type> [--provider=<name>] [--interval=<seconds>] [--keep-daily=<n>] ...
elpanctl plan reset-backup-schedule <plan> <type> [--provider=<name>]
```

Only you can set them, on a provider's plan too: the provider sees them. An
account that leaves the plan, for example because you
[changed one of its limits](../accounts/hosting-plans.md#change-one-account),
follows the server's default again.

### For one asset

```
elpanctl backup asset set-interval <uuid> <seconds>
elpanctl backup asset set-retention <uuid> --keep-daily=<n> --keep-weekly=<n> --keep-monthly=<n>
elpanctl backup asset reset-interval <uuid>
elpanctl backup asset reset-retention <uuid>
```

`reset-interval` and `reset-retention` give up the asset's own value for the
default. `backup asset view <uuid>` shows where each one comes from
(`intervalSource`, `retentionSource`). An interval of 0 takes the asset off the
schedule.

## How far back it goes

Retention counts snapshots, not days. The same seven daily snapshots reach
further back when they are taken less often:

| 7 daily snapshots, taken | Every backup of the last |
| --- | --- |
| Every day | 7 days |
| Every 3 days | 3 weeks |
| Every week | 7 weeks |

The weekly and monthly snapshots go further: with 4 weekly and 6 monthly, you
have one for each of the last four weeks and six months. When you back up more
often and want the same reach with every backup, raise **Daily snapshots** too.
The cards show both, as **Every backup goes back** and **The oldest goes back**.

Snapshots already taken [keep the expiry they
have](retention-and-pruning.md#how-long-a-snapshot-is-kept).

## How many run at once

Two backups run at once unless you change it, on the **Slots** card or with
`elpanctl backup schedule edit --slots=<n>`. Restores and backups started by
hand take a slot too.

More slots help when backups wait for the storage, which is usual with an object
storage far away. They don't help when the server's disk or its upload is
already busy; then everything on the server gets slower. The most you can set
depends on the size of the server, and is at most 7.

There is no limit on the upload speed of the backups.

## Does the server keep up?

The **Load** card and `backup schedule view` show how many backups a day the
schedule asks for, beside how many a day were made in the last 7 days. The
second number is what there was to do, not the most the server can do. For that,
look at **Slots busy**: near 100%, there is no time left, and the next asset you
add makes all of them later. Then, in this order:

- add a slot, if the server and its connection have room;
- lengthen the interval of mailboxes or databases, usually the most of them;
- give fewer accounts a daily schedule of their databases, with a hosting plan.

The server [mails you](what-is-backed-up.md#when-backups-fail) when an asset is
more than a day late.

---
title: Retention and pruning
description: How each snapshot gets its expiry when it is taken, why the server never deletes one, and the elpan-backup-maint image that expires, prunes and verifies snapshots from another host.
sidebar:
  order: 4
---

The server only adds to a backup location: it takes snapshots and reads
them back, and never deletes one. Its key therefore needs no permission to
delete, and an attacker who takes over the server can't delete your backups
with it. Three jobs are left for another host, the *maintenance host*:

- **Expiry** forgets the snapshots whose time has passed. It needs no
  settings: each snapshot carries its own expiry.
- **Pruning** frees the space in the bucket that no remaining snapshot
  uses.
- **[Verifying](verify.md)** reads the backups back, to find damage before you
  need them.

:::caution[Set up the maintenance host]
Until it runs, nothing is ever removed and the bucket only grows. Backups
and restores work all the same.
:::

## How long a snapshot is kept

When the server takes a snapshot, it works out from the asset's
[retention policy](schedule.md#how-far-back-it-goes) when the snapshot expires, and
records that in the snapshot. The first snapshot of a day is kept for as
many days as the policy keeps daily snapshots, the first of a week for as
many weeks, the first of a month for as many months, and the longest of
these counts, with one more day, week or month to spare. An asset that is
backed up less than once a day still keeps that many snapshots: 7 daily
snapshots of a mailbox, taken every 3 days, go back three weeks.
Days begin at 00:00 UTC.

The server can't change the expiry afterwards, so a new retention policy
applies to the snapshots taken from then on. The older ones keep the expiry they
have.

An expired snapshot can still be restored until the maintenance host
removes it.

## Protect the bucket

This is what makes the backups [resist
ransomware](ransomware-resistance.md). The protection is in the bucket and its
keys, and the panel doesn't check them. [The wizard](quick-start.md#with-the-wizard) sets up all four; not
every [storage](compatible-storage.md) can.

1. **Turn versioning on for the bucket.** A key that can't delete can still
   write over an existing object. With versioning, the older version
   stays, and you can bring it back.
2. **Give the server a key that can't delete**, the one in
   [The bucket and its key](locations.md#the-bucket-and-its-key).
3. **Give the maintenance host a key of its own**, which may delete, and
   keep it off the server.
4. **Add a lifecycle rule** that removes noncurrent versions after, for
   example, 30 days. In a versioned bucket the space of a deleted object
   comes back only then. Those days are also how long you have to undo an
   attack.

If the server's key can delete, or you run the maintenance on the server
itself, everything works, but an attacker on the server can delete the
backups too.

## The maintenance host

Any machine with Docker or Podman that reaches the bucket will do. The
server prints what it needs:

```
elpanctl backup location maintenance-command [<id>] [--include-secrets]
```

This gives you the contents of an env file and the command for each job.
Save the env file as `elpan-backup-maint.env` with mode `0600`, and put the
maintenance key in it. The server doesn't know that key, so its place is
marked. The location's encryption password is marked too, unless you pass
`--include-secrets`, which the audit trail records. The command works on
the server only, not through the server API.

Each job is a run of the same image:

```
docker run --rm --env-file elpan-backup-maint.env \
  -v elpan-backup-maint-cache:/cache \
  ghcr.io/elpan-panel/elpan-backup-maint:1 expire
```

| Command | What it does | When |
| --- | --- | --- |
| `expire` | Forgets this server's expired snapshots. | Every day |
| `prune` | Frees the space of forgotten snapshots, for the whole location. | Every week |
| `verify` | Looks for [damaged and overwritten files](verify.md), for the whole location. | Every week |
| `copy` | Brings the backups to a [second place](second-copy.md), if you have one. | Every day |
| `status` | Shows how many snapshots are current, expired or without an expiry, and changes nothing. | When you want to know |
| `erase <path>...` | Deletes every snapshot of these paths, expired or not. | [An erasure request](#erase-an-accounts-backups) |
| `legacy` | Applies the retention policy to snapshots without an expiry. | [After an upgrade](#snapshots-from-before-the-upgrade) |

`--dry-run` shows what a command would remove. In root's crontab on the
maintenance host, with the env file in `/root`:

```
15 5 * * * docker run --rm --env-file /root/elpan-backup-maint.env -v elpan-backup-maint-cache:/cache ghcr.io/elpan-panel/elpan-backup-maint:1 expire
45 5 * * 0 docker run --rm --env-file /root/elpan-backup-maint.env -v elpan-backup-maint-cache:/cache ghcr.io/elpan-panel/elpan-backup-maint:1 prune
15 6 * * 3 docker run --rm --env-file /root/elpan-backup-maint.env -v elpan-backup-maint-cache:/cache ghcr.io/elpan-panel/elpan-backup-maint:1 verify
```

They can run while the server backs up or restores, but not two of them at once:
`verify` would take for damage what `prune` is removing.

### When the server stops backing up

`expire` removes nothing, and exits with status 2, when the server's newest
snapshot is more than three days old. If the server is lost, its snapshots
don't run out while you rebuild it. The limit is
`ELPAN_BACKUP_GUARD_HOURS` in the env file.

A location that the server no longer backs up to looks the same. To let its
snapshots expire after you made another location active, raise that limit in
the env file of the old one, for example to `100000`.

### When the maintenance stops

The jobs report to the server how they ended, and it [warns
you](verify.md#what-the-server-tells-you) when one fails or stops.

It also looks at the snapshots themselves. Once a day it counts those that
expired more than seven days ago, and any at all mean that `expire` doesn't run
for this server. The location's page in the panel says so, and [`elpan-check`](../operations/check-the-server.md)
warns about it. To look at once:

```
elpanctl backup location check-maintenance [<id>]
```

## Erase an account's backups

Deleting an account keeps its snapshots until they expire. When they have
to go now, delete the account with `--forget-backups`
([Suspend, terminate and delete an account](../accounts/suspend-terminate-delete.md)).
The server can't delete them, so the deletion ends with the `erase` command
to run on the maintenance host. **The snapshots are there until you run
it.** `account purge status <username>` shows the command again. Run
`prune` after it. In a versioned bucket, the data is gone when the
lifecycle rule has removed the old versions.

## Snapshots from before the upgrade

Earlier versions of Elpan recorded no expiry, and `expire` leaves those
snapshots alone. While there are any, `maintenance-command` also prints a
policies file and the `legacy` command, which applies each asset's
retention policy to them as the server used to. Run it as often as
`expire`, until it finds none left: each run removes only what the policy
no longer keeps.

A location that was in the `managed` or `prune_external` mode was cleaned
up by the server until the upgrade. It isn't any more, so set up the
maintenance host.

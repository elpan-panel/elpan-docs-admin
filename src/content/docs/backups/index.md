---
title: Backups
description: "How the server backs up every account's files, databases and mailboxes, its own database, and its system files into one encrypted backup location, and where to manage it."
sidebar:
  order: 0
---


The server backs up *assets* on a schedule, into one encrypted *backup
location* in S3-compatible object storage. An asset is an account's home
directory, a database, a mailbox, the panel's own database, or the server's
system files; a *snapshot* is one complete copy of an asset at one moment.
Backups are [incremental and
deduplicated](what-is-backed-up.md#incremental-backups-and-deduplication),
and built for [ransomware resistance](ransomware-resistance.md): the server
can add backups, but not delete them.

Nothing is backed up until you add a backup location and make it active.
From then on the panel creates an asset for each new home directory,
database and mailbox, and backs each one up on its own interval, with no
timer or cron job of yours. Removing old snapshots does need one, on
another host: the server never deletes a backup
([Retention and pruning](retention-and-pruning.md)).

| Page | What it covers |
| --- | --- |
| [Quick start](quick-start.md) | The whole setup in three steps, with the wizard or by hand: the bucket and its two keys, the location, the maintenance on another machine. |
| [Compatible storage](compatible-storage.md) | Services and self-hosted software that can hold the backups, and which of them protect the backups from an attacker on the server. |
| [Ransomware resistance](ransomware-resistance.md) | What an attacker on the server can and can't do to the backups, what that depends on, and what to do after an attack. |
| [Create the bucket with the AWS CLI](bucket-with-aws-cli.md) | The bucket and its two keys as commands for a script, on AWS, Wasabi and other storage with an IAM API. |
| [Backup locations](locations.md) | The engine, the bucket and its key, the encryption password and the recovery kit, the active location. |
| [What is backed up](what-is-backed-up.md) | The assets, their intervals and retention, backing up by hand, deleted accounts. |
| [The backup schedule](schedule.md) | The defaults for the server and for a hosting plan, how far back they go, how many backups run at once, whether the server keeps up. |
| [Retention and pruning](retention-and-pruning.md) | How long a snapshot is kept, protecting the bucket from an attacker on the server, and the host that removes old snapshots. |
| [Verify the backups](verify.md) | The weekly job that finds damaged and overwritten files, what the server tells you of the maintenance, and what to do about damage. |
| [A second copy](second-copy.md) | The backups at a second provider, which the server knows nothing of, and restoring from there. |
| [Restore and recover](restore.md) | Restoring an asset in place, downloading a snapshot, and rebuilding a lost server with `elpan-restore`, which needs a free license slot first. |

## Where to manage them

- **Server → Backups** in the admin app: adding, attaching and editing
  backup locations, choosing the active one, and the schedule.
- `elpanctl backup location` for the locations, `elpanctl backup schedule`
  for the defaults, `elpanctl backup asset` for the assets and their snapshots,
  and `elpanctl backup run` to back up
  everything that is due now.
- The [server API](../integrations/server-api.md), under
  `/api/v1/backup-locations` and the backup endpoints of an account, for
  your own systems.

Account holders see their own assets and snapshots in their panel, and
back them up, restore or download them there:
[Backups](docset:account/files/backups) in the account docs
covers that side. They see each asset's interval and retention, but can't
change them.

The server's [telemetry](../operations/telemetry.md) reports the last
successful run for each type of asset, the assets whose last run failed,
and the assets more than a day overdue.

:::danger[Keep the encryption password off the server]
Every backup location is encrypted. If the server is lost, the snapshots
can't be decrypted without the location's password. Store it, or the
[recovery kit](locations.md#the-encryption-password-and-the-recovery-kit),
somewhere other than the server as soon as the location is created.
:::

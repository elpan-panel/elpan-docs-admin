---
title: Verify the backups
description: "How a weekly job on the maintenance host reads the backups back to find damaged and overwritten files, what it downloads, what the server learns from it, and what to do when backups are damaged."
sidebar:
  order: 4.5
---

`verify`, a weekly job on the [maintenance
host](retention-and-pruning.md#the-maintenance-host), reads the backups back,
so that you learn of damage before you need to restore something.

Each run checks that no file of the backups is missing or has another size,
looks for files that somebody has overwritten, and reads one thirteenth of the
data, another part each week. So all of it is read about every three months.

| Damage | Found |
| --- | --- |
| A file is missing, or has another size | Within a week |
| Somebody has overwritten a file, and the bucket keeps old versions | Within a week |
| Somebody has overwritten a file, and there are no old versions | When its part is read |
| The storage gives back other data than it was given | When its part is read |

Overwriting is what an attacker with the server's key can still do to the
backups. The old version, which is the good one, is in the bucket for as long as
the [lifecycle rule](retention-and-pruning.md#protect-the-bucket) says, so a
weekly `verify` finds it in time.

`verify` is for rustic locations.

## What it downloads

Some storage bills for downloads, and some expects you to download no more in
a month than you store. `verify` downloads the part that it reads.
`ELPAN_BACKUP_VERIFY_PARTS` in the env file sets the number of parts:

| `ELPAN_BACKUP_VERIFY_PARTS` | Everything is read in | Downloaded each month |
| --- | --- | --- |
| `1` | A week | 4.3 times the size of the backups |
| `4` | Four weeks | 1.1 times |
| `13`, the default | Three months | A third |
| `26` | Six months | A sixth |
| `52` | A year | A twelfth |

Only the last two rows of the first table depend on it. Keep the default, or take fewer
parts if downloads cost you nothing. The location's page shows the size of the
backups.

After you change the number, run `verify --parts 1` once, or let every part have
its turn. The parts are cut differently, and one that was damaged counts as
damaged until it has been read again.

## What the server tells you

Each `expire`, `prune` and `verify` leaves a short report at the storage,
`elpan-maint-status`, next to the backups. The server reads it once a day, and
when you ask:

```
elpanctl backup location check <id>
```

The location's page and `backup location view` have the last run of each job,
what is damaged, and how much storage the backups use. When backups are damaged, or a job
failed or stopped, the admin app's home page and
[`elpan-check`](../operations/check-the-server.md) warn you, and the server
mails you once, to [system mail](../mail/system-mail.md). A job counts as stopped
after two days for `expire`, and ten for `prune` and `verify`.

:::caution[Watch the jobs on the maintenance host too]
The report is for monitoring. The server's key can write it, so an attacker on
the server can make it say that all is well. What they can't change is a job's
exit status, which is other than 0 when something is wrong. Let the maintenance
host mail you then: end each line of the crontab with

```
>> /var/log/elpan-backup-maint.log 2>&1 || echo "The backup maintenance failed"
```

and cron mails you that text, to its `MAILTO`, when the job fails.
:::

### Leave a job out on purpose

If you don't run `verify` because of its downloads, or prune only once a month,
accept it with a reason, on the location's page or with:

```
elpanctl backup location accept-maintenance <id> --reason "<why>"
```

The warnings about that job being late stop, until `backup location
withdraw-maintenance-acceptance <id>`. Damaged backups and failed jobs can't be
accepted.

## When backups are damaged

1. **Stop `prune`** until you know what happened. Leave `expire` and the backups
   on.
2. **Read the log of `verify`** on the maintenance host. It names each file, and
   for an overwritten one the version to put back. A file called `data/066c43…`
   is at `<path>/data/06/066c43…` in the bucket.
3. **Ask who did it.** Elpan never overwrites a file of the backups, and only
   `prune` deletes one. Take an overwritten file for a break-in on the server,
   and follow [After an attack](ransomware-resistance.md#after-an-attack), until
   you know better.
4. **Put the good version back**, with the maintenance key:

   ```
   aws s3api copy-object --bucket <bucket> \
     --key <path>/data/06/<name> \
     --copy-source '<bucket>/<path>/data/06/<name>?versionId=<version-id>'
   ```

5. **Run `verify` again.** For damaged parts, name the part that the location's
   page shows: `verify --part <number>`. Overwritten files are looked at in every
   run. The warning ends when the files are right.

If no good version is left, the snapshots that need the file have lost what was
in it, and so will new ones, which don't upload again what the location seems to
have. Create a [new location](locations.md#create-a-location) and make it active:
its first backups are complete. Keep the old one for the snapshots that are
whole.

## The maintenance key's rights

To look for overwritten files, `verify` lists and reads old versions. The
maintenance key needs `s3:ListBucketVersions` on the bucket and
`s3:GetObjectVersion` on its objects for that, as in the [quick start's
policy](quick-start.md#the-maintenance-key-with-delete). If the location's page
says that `verify` gets no list of old versions, add the two to the key's policy
at your storage. Without them `verify` still does everything else.

:::danger[Never give these rights to the server's key]
The server has no use for them, and they let an attacker on the server read what
you have overwritten or deleted.
:::

## Add it to a maintenance host you have

Get the newest image, as an older one doesn't have `verify`:

```
docker pull ghcr.io/elpan-panel/elpan-backup-maint:1
```

Then add [its line](retention-and-pruning.md#the-maintenance-host) to the
crontab, and the two rights above to the maintenance key. To read everything
right away:

```
docker run --rm --env-file /root/elpan-backup-maint.env \
  -v elpan-backup-maint-cache:/cache \
  ghcr.io/elpan-panel/elpan-backup-maint:1 verify --parts 1
```

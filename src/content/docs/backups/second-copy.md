---
title: A second copy
description: "How the maintenance host copies the backups to a second place that the server knows nothing of: setting it up, what it downloads, what it protects from, and restoring from it when the first place is gone."
sidebar:
  order: 4.7
---

`copy`, a daily job on the [maintenance
host](retention-and-pruning.md#the-maintenance-host), brings the backups to a
second bucket, at another provider or in another account. It is for the loss of the
first: a provider that fails for good, an account that is closed, or an attacker
with the storage's administrator key.

**The server knows nothing of it.** The second place has its own key and its own
encryption password, and both are on the maintenance host alone.

`copy` is for rustic locations.

## Set it up

You need a maintenance host that already works, and an administrator key of the
second storage. Take storage that [keeps old versions](compatible-storage.md).

```
docker pull ghcr.io/elpan-panel/elpan-backup-maint:1
docker run --rm -it --user 0:0 -v /root/elpan-backup:/out:Z \
  ghcr.io/elpan-panel/elpan-backup-maint:1 setup --copy
```

It makes the bucket, one key and a password, and adds them to
`elpan-backup-maint.env` in that directory. **Save the values that it shows with
the [recovery kit](locations.md#the-encryption-password-and-the-recovery-kit).**
Without the password nobody can read the copy.

Then make the first copy, which can take days:

```
docker run --rm --env-file /root/elpan-backup/elpan-backup-maint.env \
  -v elpan-backup-maint-cache:/cache \
  ghcr.io/elpan-panel/elpan-backup-maint:1 copy --init
```

You can stop it and run it again, and it goes on where it was. The newest backup of everything goes first.

Last, add the four jobs that `setup --copy` prints to root's crontab:

| Command | When |
| --- | --- |
| `copy` | Every day, after the night's backups |
| `expire --copy` | Every day |
| `prune --copy` | Every week |
| `verify --copy` | Every week |

`copy` can run at the same time as a backup or another job. For the other three the
rule is the same as [at the first place](retention-and-pruning.md#the-maintenance-host):
not two of them at once.

### By hand

Make a bucket as for the [quick
start](quick-start.md), with versioning and the lifecycle rule, and a key with the
[maintenance key's policy](quick-start.md#the-maintenance-key-with-delete) for
it. There is no server's key. Add to the env file:

```
ELPAN_BACKUP_COPY_URI=https://s3.example.com/<bucket>/<path>
ELPAN_BACKUP_COPY_ACCESS_KEY_ID=<key-id>
ELPAN_BACKUP_COPY_SECRET_ACCESS_KEY=<secret>
ELPAN_BACKUP_COPY_PASSWORD=<a-new-password>
```

`copy` refuses a place in the first one's bucket, and the first one's password:
the server has the key and the password for those. Give each server a path of its
own.

## What it downloads

The first run downloads all the backups from the first place, once. After that
each one downloads what was backed up since the last. [`verify
--copy`](verify.md#what-it-downloads) downloads a part of the copy each
week, from the second place.

## What it protects from

`copy` never deletes anything from the copy, and takes over no damage. Snapshots
leave the copy only when they expire, at the time they were given when they were
taken.

| At the first place | The copy |
| --- | --- |
| Backups are deleted | Keeps them until they expire. `copy` says how many it has that the first place lacks. |
| Backups are overwritten or damaged | Keeps its good ones. `copy` fails, and names the new backups that it couldn't copy whole. |
| Everything is deleted, or the location is made anew | Stays as it is. `copy` fails. |

An attacker on the server can still let it back up files that they have
encrypted, and these are copied like any backup. The earlier snapshots stay beside
them until they expire. If the server stops backing up, or `copy` stops,
`expire --copy` [stops removing
them](retention-and-pruning.md#when-the-server-stops-backing-up) after some days.

The server learns only that `copy` ran and how it ended. So [watch the jobs on the
maintenance host](verify.md#what-the-server-tells-you).

## When `copy` fails

Its log names the backups that the copy lacks. They are most likely
damaged at the first place: run `verify` there, and follow [When backups are
damaged](verify.md#when-backups-are-damaged). The next `copy` tries them again.

- **"There is no repository at the second place"**: if you have run `copy --init`
  before, somebody has emptied it.
- **"Not the one that the copy was made from"**: the first location was made
  anew, and its backups can't join the earlier ones. If you did that, set another path in
  `ELPAN_BACKUP_COPY_URI` and run `copy --init`. Keep the earlier copy for as long as
  you may need it.

## Erase an account's backups in both places

Run the [`erase` command](retention-and-pruning.md#erase-an-accounts-backups)
first as it is, and then once more with `--copy` after `erase`. In the other order, the next
`copy` brings the snapshots back.

## Restore from the copy

Make a new key for the second bucket, with the [server key's
policy](quick-start.md#the-servers-key-without-delete), which can't delete. The copy's
own key doesn't belong on a server.

**The server is lost.** Put this in a file on the new machine, mode `0600`. The
server ID is `ELPAN_BACKUP_HOSTNAME` in the env file:

```
{
  "engine": "rustic",
  "uri": "<ELPAN_BACKUP_COPY_URI>",
  "accessKeyId": "<new-key-id>",
  "accessKeySecret": "<new-secret>",
  "password": "<ELPAN_BACKUP_COPY_PASSWORD>",
  "serverId": "<server-id>"
}
```

Then follow [Bare-metal disaster
recovery](restore.md#bare-metal-disaster-recovery), with these options for
`--recovery-kit`:

```
sudo elpan-restore --credentials-file /root/second-copy.json --update-location
```

With `--update-location` the restored server backs up to this place. Without it,
its active location is still the one that is gone.

**The server is well, and the first place is gone.** Attach the copy as a location
and make it active:

```
elpanctl backup location attach rustic "Second copy" \
  --param uri=<ELPAN_BACKUP_COPY_URI> \
  --param accessKeyId=<new-key-id> \
  --param accessKeySecret=- \
  --param password=-
elpanctl backup location set-active <id>
```

You can restore its snapshots as before, and new backups go there.

Either way the server now has a key for that place, and it is no second copy
any more. On the maintenance host, move its values to the variables of the first
place, remove the `--copy` jobs, and set up a new second copy.

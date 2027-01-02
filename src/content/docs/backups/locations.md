---
title: Backup locations
description: The bucket and its key, creating and attaching a backup location, its encryption password and recovery kit, the one active location, and the other backup engines.
sidebar:
  order: 2
---

A *backup location* is a bucket (or a path in one) in S3-compatible object
storage, with the engine that writes to it, the key it uses and its
encryption password. The server has one *active* location, and every
backup and restore uses it.

## The engine

The backup engine is **rustic**, which runs in a container on the server:

- **No locks.** Backups don't wait for the
  [maintenance host](retention-and-pruning.md#the-maintenance-host), or
  fail because of it.
- **Files come back as they were**, with their POSIX ACLs, `user.*` extended
  attributes and hardlinks.
- **The server's key needs no delete permission**, so an attacker on the
  server can't delete the backups with it.

After a home directory restore the panel puts its own ownership and
permissions back on the home directory and the account's application
directories, and puts back everywhere beneath it the ACLs that
[web permissions](docset:account/web-hosting/user-security-model) set, so
the account keeps reaching what its websites write.

## The bucket and its key

[The wizard](quick-start.md#with-the-wizard) makes both. By hand, create the
bucket first, with versioning turned on, and a key for the
server that can list the bucket and read and write objects in it, but not
delete them:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::<bucket>"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::<bucket>/*"
    }
  ]
}
```

The server never deletes a snapshot. Another host does, with a key of its
own: [Retention and pruning](retention-and-pruning.md) has the setup, and
what versioning is for. That key also lists and reads old versions
(`s3:ListBucketVersions`, `s3:GetObjectVersion`), to [find overwritten
files](verify.md#the-maintenance-keys-rights). Never give those rights to the server's
key.

## Create a location

Add it in **Server → Backups → Add Backup Location**, or:

```
elpanctl backup location create rustic <description> \
  --param uri=https://<endpoint>/<bucket>/<path> \
  --param accessKeyId=<access-key-id> \
  --param accessKeySecret=<access-key-secret> \
  --set-active
```

The location's settings are repeatable `--param key=value` options; `--param
key=-` prompts for a value or reads it from standard input, and `--param
@params.json` loads them from a JSON object. The engine initializes the
location before anything is saved, so a target it refuses (unreachable,
wrong keys, already initialized) stores nothing.

## The encryption password and the recovery kit

Every backup location is encrypted. By default the panel generates a
strong password and shows it once: in the output of `backup location
create`, or on the location's screen after you add it in the admin app.
`--param password=-` reads your own password from standard input instead.

:::danger[Without the password, the snapshots are lost with the server]
If the server is lost, nobody can decrypt the snapshots without the
location's password and the server ID. Put them in an offline vault or a
password manager as soon as the location is created.
:::

```
elpanctl backup location export-recovery-kit <id> --format=json > recovery-kit.json
```

The recovery kit holds the location's identity and engine, the server ID,
the encryption password, `systemDatabasePath`, `systemFilesPath`,
`elpanRestoreCommand` for
[bare-metal disaster recovery](restore.md#bare-metal-disaster-recovery), and
a fallback container extraction command (`envFile` and `restoreCommand`).
It runs on the server only, and the audit trail records it. The kit leaves
out the key's secret from `parameters`: keep that alongside
`recovery-kit.json` in your offline vault, or be ready to make a new key at
your storage provider.

## The active location and the other commands

`backup location set-active <id>` makes another location active. `backup
location list` and `backup location view <id>` show them, and `backup
location delete <id>` forgets one (it asks; `--yes` answers): the panel
drops its stored credentials, and its snapshots stay in the bucket, out of
the panel's reach.

| Command | Use it when |
| --- | --- |
| `backup location attach rustic <description> --param uri=... --param accessKeyId=... --param accessKeySecret=... --param password=-` | The location already exists, e.g. on a replacement server after the old one was lost. It checks that the location opens, without initializing it again. |
| `backup location edit <id> --param uri=... --param accessKeyId=... --param accessKeySecret=...` | The location moved to another bucket or endpoint, or its keys were replaced. The new values are checked before they are saved; a secret you leave out keeps its stored value, except that a changed `uri` needs `accessKeySecret` again. |
| `backup location edit <id> --description=...` | A new description. |
| `backup location maintenance-command [<id>]` | You are setting up the host that expires, prunes and verifies the snapshots ([The maintenance host](retention-and-pruning.md#the-maintenance-host)). |
| `backup location check-maintenance [<id>]` | You want to know that expired snapshots are being removed ([When the maintenance stops](retention-and-pruning.md#when-the-maintenance-stops)). |
| `backup location check <id>` | You want to know that the server reaches the location with its keys, and that the location [resists ransomware](ransomware-resistance.md#what-the-server-checks) and [what its maintenance reports](verify.md#what-the-server-tells-you). It gives up after a short time limit. |
| `backup location accept <id> --reason=...` | The location doesn't resist ransomware and you [accept that](ransomware-resistance.md#accept-a-location-that-doesnt-resist). |
| `backup location accept-maintenance <id> --reason=...` | You [leave a maintenance job out](verify.md#leave-a-job-out-on-purpose) on purpose. |
| `backup location init [<id>]` | A registered location isn't initialized yet. It defaults to the active location, and on an initialized one it does nothing and says `initialized false`. |

## A server without backups

Without an active location, nothing is backed up. The home page of the admin
app and [`elpan-check`](../operations/check-the-server.md) say so, and the
server mails you once when it has had accounts for a week. If the server is
meant to have none, for example because it is only for testing, say so:

```
elpanctl backup location accept none --reason "<why>"
```

The warnings stop, and the Backups page keeps the reason. Making a location
active ends it.

## Other backup engines

The panel also offers **restic** and **kopia**, marked **Experimental**.
Elpan doesn't support these engines, so use rustic. They are still
maintained, in case they improve in the future.

What they lack today, compared with rustic:

- **Both** aren't [checked for ransomware
  resistance](ransomware-resistance.md#what-the-server-checks), and have no
  [`verify`](verify.md). Of their maintenance the server sees only the expired
  snapshots that are left.
- **restic** locks the whole location while snapshots are forgotten and
  pruned on the [maintenance
  host](retention-and-pruning.md#the-maintenance-host), so a backup that
  starts meanwhile can fail.
- **kopia** keeps no POSIX ACLs, extended attributes or hardlinks of its own.
  For a home directory the panel saves them in a file with each backup and
  puts them back after a restore. In a mailbox, hardlinked files come back as
  separate copies, each counting against the account's disk quota. A file
  name that isn't UTF-8 comes back with replacement characters in it, and a
  restored directory has the time of the newest file in it. A prune has no
  cap on how much it repacks.
- **Both** delete small files of their own on every backup, so the server's
  key also needs `s3:DeleteObject`, on these objects only: restic's lock
  files, `arn:aws:s3:::<bucket>/<path>/locks/*`, or kopia's session markers,
  `arn:aws:s3:::<bucket>/<path>/s*`.

To use one, give `restic` or `kopia` in place of `rustic` in the commands,
`elpan-restore --engine` included.
rustic writes the restic repository format, so the restic tool can also read
the snapshots of a rustic location.

:::note[A location keeps its engine]
Editing a location never changes its engine. Changing engines means a new
location, whose history starts empty, and restores read only the active
location.
:::

### Object Lock

kopia is the only engine that sets S3 Object Lock. On a bucket with Object
Lock turned on, the location can lock every object it writes, so that not
even a stolen maintenance key can erase a snapshot before the lock period
ends:

```
elpanctl backup location create kopia "Immutable backups" \
  --set-active \
  --param uri=https://<endpoint>/<bucket>/<path> \
  --param accessKeyId=<access-key-id> \
  --param accessKeySecret=<access-key-secret> \
  --param objectLockMode=COMPLIANCE \
  --param objectLockPeriod=30d
```

`objectLockMode` is `COMPLIANCE` or `GOVERNANCE`; `objectLockPeriod` takes
days or hours, such as `30d` or `720h`. The other engines refuse these
parameters.

kopia marks a snapshot as deleted by writing, not deleting. So a server
that was taken over can hide a kopia snapshot even with a key that can't
delete. The data stays in the bucket, but getting the snapshot back takes
work by hand.

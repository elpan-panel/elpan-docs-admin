---
title: Quick start
description: "From an administrator key of your storage to backups that run by themselves, with the wizard or by hand: a bucket with one key that can't delete and one that can, the backup location with elpanctl, and the maintenance on another machine."
sidebar:
  order: 1
---

Three steps: a bucket with two keys, the backup location on the server, and
jobs on another machine that remove expired snapshots and check that the
backups can be read.

The server gets a key that can't delete, so an attacker who takes it over
can't delete your backups ([Ransomware
resistance](ransomware-resistance.md)). The key that can delete stays on the other
machine, the *maintenance host*: any one with Docker or Podman that reaches
the storage. With Podman, write `podman` for `docker` below.

## With the wizard

The wizard makes the bucket and both keys, and takes you through the other
two steps. It works with Wasabi, AWS, Ceph, SeaweedFS, RustFS, MinIO and
others: [Compatible storage](compatible-storage.md) has the list, and what
each needs first.

If the maintenance host has used the image before, get the newest one first,
as older ones don't have the wizard:

```
docker pull ghcr.io/elpan-panel/elpan-backup-maint:1
```

Run it on the maintenance host, as root:

```
mkdir -p /root/elpan-backup
docker run --rm -it --user 0:0 -v /root/elpan-backup:/out:Z \
  ghcr.io/elpan-panel/elpan-backup-maint:1 setup
```

:::danger[Not on the server]
The wizard asks for an administrator key of your storage. It keeps the key in
memory only, but on a server that somebody has broken into, they could read
it as you type, and delete the backups with it.
:::

It asks for the storage, its region, the administrator key and a name for the
server. Then it makes the bucket, tests that the server's key can't delete,
and shows two commands to run on the server. The env file with the
maintenance key ends up in `/root/elpan-backup`.

Two things are left to you: add the jobs it prints to the maintenance
host's crontab, and [save the recovery kit](#save-the-recovery-kit).

The rest of this page is the same setup by hand.

## Create an S3 bucket

Any S3-compatible storage will do, if it can make a key that can't delete.
The policies below are in AWS's format.

On AWS, Wasabi and other storage with an IAM API, [a few AWS CLI
commands](bucket-with-aws-cli.md) do all of this section.

1. Create a private bucket for the backups, and turn on **versioning**. A key
   that can't delete can still overwrite an object, and versioning keeps the
   version before it.
2. Add a lifecycle rule that deletes noncurrent versions after 30 days, so
   that the space of removed snapshots comes back.
3. Create two users, or whatever your storage calls the owner of a key, each
   with its own access key and one of these policies.

### The server's key: without delete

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

### The maintenance key: with delete

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:ListBucketVersions"],
      "Resource": "arn:aws:s3:::<bucket>"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::<bucket>/*"
    }
  ]
}
```

It has no `s3:DeleteObjectVersion`, so even this key can't remove the older
versions. Only the lifecycle rule does. It can list and read them, to [find
overwritten files](verify.md): the server's key must not.

## Set up the server with elpanctl

On the server, as root:

1. Add the location, with the key that **can't** delete. The command asks for
   the key's secret:

   ```
   elpanctl backup location create rustic "Main backups" \
     --param uri=https://<endpoint>/<bucket>/<path> \
     --param accessKeyId=<server-access-key-id> \
     --param accessKeySecret=- \
     --set-active
   ```

   On AWS, the endpoint is the one of the bucket's region, e.g.
   `s3.eu-central-1.amazonaws.com`. The path keeps this server's backups
   apart from anything else in the bucket, e.g. `srv1`.

2. [Save the recovery kit](#save-the-recovery-kit).

3. Backups now start on [their schedule](what-is-backed-up.md). To start the
   first ones at once:

   ```
   elpanctl backup run
   ```

### Save the recovery kit

On the server, with the `<id>` that `backup location create` printed:

```
(umask 077; elpanctl backup location export-recovery-kit <id> --format=json > recovery-kit.json)
```

Move the file to a password manager or an offline vault, together with the
key's secret, which it leaves out.

:::danger[Without the encryption password, the backups can't be read]
The panel made the password when it created the location. The kit has it. If
the server is lost and nobody has the kit or the password, the backups are
lost too.
:::

## Run the maintenance off the server

The server never deletes a snapshot. The maintenance host does.

1. On the **server**, print the env file and the commands:

   ```
   elpanctl backup location maintenance-command --include-secrets
   ```

   `--include-secrets` puts the location's encryption password in the env
   file.

2. On the **other machine**, save the env file as
   `/root/elpan-backup-maint.env` with mode `0600`. Replace
   `<MAINTENANCE_ACCESS_KEY>` and `<MAINTENANCE_SECRET_KEY>` with the key
   that **can** delete. Don't put that key on the server.

3. Try it. `status` changes nothing, and shows how many snapshots the server
   has made:

   ```
   docker run --rm --env-file /root/elpan-backup-maint.env \
     -v elpan-backup-maint-cache:/cache \
     ghcr.io/elpan-panel/elpan-backup-maint:1 status
   ```

4. Add the three jobs to root's crontab there: `expire` removes expired
   snapshots every day, `prune` frees their space every week, and `verify`
   reads a part of the backups every week, to find damage. Look first whether your
   storage [bills for downloads](verify.md#what-it-downloads). Don't let two jobs
   run at once.

   ```
   15 5 * * * docker run --rm --env-file /root/elpan-backup-maint.env -v elpan-backup-maint-cache:/cache ghcr.io/elpan-panel/elpan-backup-maint:1 expire
   45 5 * * 0 docker run --rm --env-file /root/elpan-backup-maint.env -v elpan-backup-maint-cache:/cache ghcr.io/elpan-panel/elpan-backup-maint:1 prune
   15 6 * * 3 docker run --rm --env-file /root/elpan-backup-maint.env -v elpan-backup-maint-cache:/cache ghcr.io/elpan-panel/elpan-backup-maint:1 verify
   ```

The server [warns you](verify.md#what-the-server-tells-you) when a job fails or
stops, and when `verify` finds damage.

## Next

- [Try a restore](restore.md#download-a-snapshot) before you need one.
- [Backup locations](locations.md), [Retention and
  pruning](retention-and-pruning.md) and [Verify the backups](verify.md) have the details of each step.

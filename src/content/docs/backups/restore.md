---
title: Restore and recover
description: Restoring an asset from a snapshot in place, restoring files, mail folders or a database out of one without touching the rest, downloading a snapshot as a tar archive, and rebuilding a lost server with elpan-restore.
sidebar:
  order: 5
---

A restore puts a snapshot back over the asset it came from, on the same
server. For less than the whole asset, restore [parts of the
snapshot](#restore-parts-of-a-snapshot); for a copy to take elsewhere,
[download it](#download-a-snapshot). When the
whole server is lost, `elpan-restore` rebuilds a freshly installed EL10 Elpan
server from the backup location.

## Restore an asset

```
elpanctl backup asset snapshot list <uuid>
elpanctl backup asset snapshot view <uuid> <identifier>
elpanctl backup asset restore <uuid> <identifier> [--clean]
```

`elpanctl backup asset list` gives the assets' UUIDs, with filters for an
account or a type ([What is backed up](what-is-backed-up.md)), and
`snapshot list` the snapshots' identifiers.

:::danger[A restore is in place and overwrites current data]
`backup asset restore` overwrites the asset's files with the snapshot's.
A database is dropped and loaded again whole. In a home directory or a
mailbox, files created after the snapshot stay unless you pass `--clean`,
which deletes the files the snapshot doesn't have; use it to recover from
a compromised site. For one file or folder,
[restore only that](#restore-parts-of-a-snapshot).
:::

`--clean` keeps what the backup
[leaves out](what-is-backed-up.md): caches, logs, temporary files and the
trash, or a mailbox's Spam and Trash folders. After a compromise, look
through those too, since an attacker can have put files there. When
something can't be deleted, such as a file made immutable with `chattr +i`,
the task fails and names it; the snapshot itself is restored by then.

`backup asset restore` asks first (`--yes` answers), then queues the
restore as the asset's backup task and follows it until it ends. Account
holders restore their own assets from their panel, as a backup task too.

After a home directory restore, the panel puts back the home's ownership and
permissions and the ACLs that web permissions set beneath it. If the ACLs
can't be put back, the restore still succeeds, and the panel logs a warning.

The database of each git server and Matrix server in the home is copied
before a backup and put back from that copy after a restore. When either
fails, the task still succeeds, and its `message` and `affectedServices`
name the servers; the `backup.succeeded` or `restore.succeeded`
[webhook](../integrations/webhooks.md) then has the severity `warning`. Such
a server runs on database files that were copied while they were in use:
check it, or restore an older snapshot.

PostgreSQL goes on after a statement that fails, so the restore of a
PostgreSQL database can succeed with errors. The task's `restoreErrors` is
their number, its `message` says so, and the webhook has the severity
`warning` too. The panel's log has the first errors. A common cause is an
extension that the database's user may not create. MariaDB stops at the first
statement that fails, and the restore fails. `elpanctl database restore` works
the same way: its answer has `errors` and `firstErrors`.

## Restore parts of a snapshot

For files and folders of a home directory, mail folders of a mailbox, a
database without touching the present one, and files of the system. It needs a
location of the `rustic` engine. Account holders do the same with their own
assets, from their panel.

Look first. The first command lists one folder of the snapshot, or the mail
folders of a mailbox; the second says what a restore would do, and changes
nothing:

```
elpanctl backup asset snapshot files <uuid> <identifier> [<path>]
elpanctl backup asset preview-restore <uuid> <identifier> --path=<path>...
elpanctl backup asset restore <uuid> <identifier> --path=<path>...
```

Without a destination, each part goes back where it was. A restore that would
replace something is refused, and changes nothing, until you add `--replace`. A
folder keeps the files that the snapshot doesn't have. What is replaced isn't
kept.

| What | Where it can go |
| --- | --- |
| Files and folders of a home | Where they were; `--to=<folder>`; or `--new-folder`, which makes one in `restored/` in the home |
| Mail folders of a mailbox | Where they were, or `--new-folder`. Only messages that are missing are added, so it's safe while mail arrives, and never needs `--replace`. |
| A database | `--new-database=<name>`, which makes one in the same account, on its own server or the one `--database-server` names |
| System files, the panel's own database | `--to=<folder>`, never where they were |

- **`--to` a folder outside the account's home** is for root on the server
  itself: with a profile from another machine, `--to` stays in the home. Every
  directory on the way to it must be one that only root can change, so `/root`
  is good and another account's home is not. What is restored there is closed to everybody
  but root, since a snapshot of the system files has keys and passwords in it.
  Delete it when you are done.
- **Nothing of the system is put in place for you.** Compare a file of `/etc`
  with the present one and copy it yourself. The panel's database comes as a
  dump, for looking something up.
- **A git server's, a Matrix server's or containers' data** can't go back in
  place in parts: its files would be of different days. Use another folder.
- **A new database has its own login and password**, which the account holder
  finds in the panel. MariaDB's scheduled events run in it too, as soon as it
  is there. When the restore fails, the new database is removed again.

The task says what became of each part. It counts as failed when one of them
couldn't be restored, or not all of it, even if the others were:
`elpanctl task show <id>` lists them.

## Download a snapshot

```
elpanctl backup asset tar <uuid> <identifier> -o <file> [--compression=<type>]
```

`backup asset tar` downloads a snapshot as a tar archive, compressed with
`--compression`: `none` (the default), `gzip`, `bzip2`, `xz` or `zstd`.
`elpanctl` writes it to `<file>.part` and renames it once the archive is
complete, so a download cut short leaves no file that looks whole. Without
`-o` it goes to standard output, for a pipe (`| tar -t`). From another
machine, with a [profile](../getting-started/elpanctl.md), the file is
written there.

:::tip[Try it before you need it]
Reading a snapshot back to the end shows that the location, its password
and the snapshot are good, and changes nothing on the server:
`elpanctl backup asset tar <uuid> <identifier> | tar -t > /dev/null`.
:::

## Bare-metal disaster recovery

`elpan-restore` rebuilds a lost server onto a freshly installed EL10 Elpan
server from the remote backup location. Both `elpan-restore` and the backup
engine's container image are installed on every Elpan server as soon as
`install.sh` finishes.

### Prerequisites

1. Have an activation key. The dead server's activation still holds the
   license's slot, and `install.sh` installs nothing without a key, so ask
   whoever sold you the license, Elpan or the company you bought it from,
   to release it ([License](../operations/license.md#move-to-another-server)).
   It can take a while: do it first.
2. Install Elpan on a fresh EL10 server with `install.sh`
   ([Install a server](../installation/install-a-server.md)) and activate
   its license. Give it the lost server's hostname: the restore brings back
   the lost server's panel, which knows the server by that name. The
   restored shared IP address groups replace the ones the new install
   made; if the new machine has other addresses, `--ip-map` moves the groups
   to them. By default `elpan-restore` keeps the replacement server's
   active license so you avoid dual-instance conflicts; pass
   `--restore-license` only when replacing a failed disk on the same licensed
   machine without releasing the activation.
3. Copy the `recovery-kit.json` you saved off-server
   ([The encryption password and the recovery kit](locations.md#the-encryption-password-and-the-recovery-kit))
   onto the replacement host (mode `0600`), or have the engine, repository
   URI, S3 access key, S3 secret key, and encryption password ready.

### Restore a server

Run `elpan-restore` with `--dry-run` first. It fetches the system snapshots
into staging, checks the optional package differences and the UID/GID and
`subuid`/`subgid` collisions, and prints the full restore plan, without
changing the server. Then run the same command without `--dry-run`. The
restore replaces the new server's panel, its accounts and their data with
the lost server's.

With a saved recovery kit:

```
sudo elpan-restore --recovery-kit /root/recovery-kit.json
```

If the S3 secret key is omitted from the file, `elpan-restore` prompts for it
on `/dev/tty` (or reads `ELPAN_RESTORE_SECRET_KEY`).

Without a recovery kit, pass the location parameters directly. It prompts for
the S3 secret key and encryption password on `/dev/tty` (or reads
`ELPAN_RESTORE_SECRET_KEY` and `ELPAN_RESTORE_PASSWORD`), and auto-discovers
the server UUID when only one server is in the location:

```
sudo elpan-restore \
  --engine rustic \
  --uri https://s3.example.com/elpan-backups/srv1 \
  --access-key <access-key-id>
```

| Option | Effect |
| --- | --- |
| `--recovery-kit <file>` | Read location metadata, server UUID, and encryption password from an exported recovery kit JSON file. |
| `--engine rustic`, `--uri <url>`, `--access-key <key>`, `--credentials-file <file>` | Specify the backup location directly or from a JSON credentials file instead of a recovery kit. |
| `--update-location` | Store the address, the key and the password of this restore in the server's active backup location. For a restore from another place than the server backed up to, such as [a second copy](second-copy.md#restore-from-the-copy). |
| `--server-id <uuid>` | Select which server to restore when multiple servers share one bucket (auto-discovered when there is only one). |
| `--at <ISO-8601>` | Point-in-time recovery cutoff applied to system files, the system database, and every account asset. |
| `--dry-run` | Run preflight checks and print the restore plan without changing the host. |
| `--resume` | Continue an interrupted restore, skipping completed phases and already-restored account assets. |
| `--ip-map <old>=<new>` | Remap an IP address in restored [Shared IP Address Groups](../dns-and-addresses/shared-ip-address-groups.md) when the replacement host has different IPs (repeatable). Behind a 1:1 NAT these are the machine's own addresses; the public one stays with the group. |
| `--ip-public <address>=<public>` | Change the public address of an address behind a [1:1 NAT](../dns-and-addresses/shared-ip-address-groups.md#behind-a-11-nat), or remove it with `=none` (repeatable). Not needed when the public address moves to the new machine. |
| `--exact-packages` | Remove recommended Elpan packages that were not installed on the backed-up server (by default, missing packages are installed and extra ones are kept and logged). |
| `--keep-ssh-host-keys` | Keep the replacement server's newly generated SSH host keys instead of restoring `/etc/ssh/ssh_host_*` (restored by default so SSH and SFTP clients do not see host-key mismatches). |
| `--restore-ssh-hardening` | Apply the backed-up port and `sshd` drop-ins of [`elpan-ssh-harden`](../operations/firewall.md#harden-ssh). Off by default so an active SSH session on port 22 is not locked out. |
| `--restore-license` | Overwrite `/var/lib/elpan/license/` with the backed-up license activation instead of keeping the replacement server's active license. |
| `--remap-colliding-uids` | Allocate conflict-free UIDs, GIDs, and `subuid`/`subgid` ranges if a backed-up account collides with an existing non-Elpan user on the fresh server. Without this flag, collisions stop preflight. |
| `--skip-accounts` | Restore only system files and the panel database, leaving account homes, databases, and mailboxes to restore later. |
| `--keep-staging` | Keep `/var/spool/elpan/backup/restore-<id>/` (including the full extracted `/etc/`) after completion for manual inspection. |

### What `elpan-restore` handles automatically

- **Optional packages:** reads `/usr/lib/elpan/packages/` from the system
  files snapshot and installs any missing optional or recommended Elpan
  packages (such as `elpan-userdb-mariadb-12`, `elpan-userdb-postgres-18`,
  `elpan-clamav`, `elpan-privacy`, or `elpan-dns`) via `dnf` before reloading data.
- **Dynamic system UIDs and GIDs:** leaves the replacement server's system
  accounts intact and merges only backed-up hosting accounts into
  `/etc/{passwd,shadow,group,gshadow,subuid,subgid}`. Restored files under
  `/etc/elpan/` and `/var/lib/elpan/` are remapped by user and group name to
  the target host's IDs, firewall and Dovecot system user mappings are
  refreshed, and restored mailboxes are re-grouped to the target host's
  `elpan-mailbox` GID.
- **Database container passwords:** keeps the replacement server's fresh
  database container admin passwords instead of overwriting them. Accounts'
  SQL databases are recreated and loaded cleanly from their SQL snapshots, and
  Valkey logins and ACLs are recreated from the restored panel database.

### Supporting `elpan-maint` commands

Once the panel database and system files are in place, `elpan-restore` uses
two `elpan-maint` commands that you can also run directly (for example, after
`--skip-accounts` or to re-run part of a restore):

- `elpan-maint server restore-prepare [--ip-map=<old>=<new>]` — prepares each
  restored account's base directory (creating btrfs subvolumes where used),
  quotas, account sync, Valkey logins and ACLs, IP remapping, and host
  interface IP checks.
- `elpan-maint backup restore-all [--at=<ISO-8601>] [--concurrency=<n>] [--only=homes,databases,mail] [--state-file=<path>] [--credentials-file=<path>] [--update-location]`
  — restores account home directories, SQL databases, and mailboxes through
  the panel's restore pipeline.

### After the restore

Review the recovery report printed at the end of `elpan-restore` and confirm
[elpan-check](../operations/check-the-server.md) passed:

- **SSH hardening:** if the old server ran `elpan-ssh-harden` on a non-default
  port and you did not pass `--restore-ssh-hardening`, the report shows the
  old port. Verify you can sign in, then re-apply SSH hardening.
- **IP address drift:** if the replacement server has different IPs and you
  did not pass `--ip-map`, check the mismatched addresses listed in the report
  and update [Shared IP Address Groups](../dns-and-addresses/shared-ip-address-groups.md).
- **New addresses outside the server:** with new addresses, change what
  names them elsewhere: the glue records of the server hostname in its
  parent zone ([DNS for the server
  hostname](../installation/before-you-install.md#dns-for-the-server-hostname)), the
  reverse DNS of each address, and the address outgoing mail leaves from
  ([Get mail delivered](../mail/get-mail-delivered.md)).
- **The primary of a DNS cluster:** its database isn't loaded by itself, and
  until it is, no server of the cluster can change its zones. The report names
  the directory. Point the primary's name at this server, then, as root, run:

  ```
  /usr/libexec/elpan-dns-cluster/primary-backup restore /var/lib/elpan/dns-cluster/from-server-backup
  ```

  If the command is missing, [install the
  primary](docset:fleet/dns-cluster/install-the-primary) first.
  Delete the directory afterwards, since it has every zone's keys, and
  [publish the zones again](docset:fleet/dns-cluster/maintain-the-cluster#restore-the-primary)
  on every server of the cluster.
- **A secondary of a DNS cluster:** backups don't have it. [Add a
  secondary](docset:fleet/dns-cluster/add-a-secondary) on this
  server again, give `dns1` or `dns2` to it, and remove the lost one on the
  primary's web page.
- **Skipped assets:** if an account, database, or mailbox was created after
  its last scheduled backup, it has zero snapshots and is listed as skipped in
  the report.

### Emergency raw container extraction

If you only need to inspect or manually extract the panel database dump on a
recovery host without installing Elpan, your recovery kit still contains an
`envFile` template and a version-pinned `restoreCommand` (`docker run` or
`podman run`) that extracts the latest `SystemDatabaseAsset` dump into a local
directory. Save the environment variables in a mode-`0600` file and run the
command there.

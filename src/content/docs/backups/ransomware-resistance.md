---
title: Ransomware resistance
description: "What an attacker who takes over the server can and can't do to its backups, the four things that depends on, how the server checks it, what to do after an attack, and what isn't covered."
sidebar:
  order: 1.8
---

An attacker who wants a ransom deletes the backups too. On a server with
[the documented setup](quick-start.md) they can't: the server's key adds and
reads backups, and the storage refuses to delete with it. The key that can
delete is on another machine.

This is resistance, not immunity. It holds as long as the points below do.

## What an attacker on the server can do

This is about an attacker with root, who has every key and password on the
server.

| They try to | What happens |
| --- | --- |
| Delete the backups | The storage refuses. |
| Overwrite them | It works, but the storage keeps the version before. You can bring it back for as long as the lifecycle rule keeps old versions, 30 days with the wizard. The weekly [`verify`](verify.md) finds it. |
| Make the backups expire sooner | They can't: each snapshot carries its own expiry, and the server can't change it. |
| Stop the backups, and wait for the old ones to expire | Expiry [stops too](retention-and-pruning.md#when-the-server-stops-backing-up) once the newest snapshot is three days old. |
| Let the server back up damaged or encrypted files | The older snapshots stay as they were, until they expire. |
| Read the backups | It works. The server needs the encryption password to back up, so whoever holds the server can copy what is in the backups. |

## What it depends on

1. **The storage.** It has to offer keys that can't delete, and versioning.
   [Compatible storage](compatible-storage.md) says which do. On the others
   the backups work, without this protection.
2. **The maintenance key stays off the server.** So does the administrator
   key of the storage. Don't run the maintenance on the server, and don't
   let the server sign in to the maintenance host.
3. **The encryption password is kept elsewhere.** Without it, nobody can
   read the backups, you included. [Save the recovery
   kit](locations.md#the-encryption-password-and-the-recovery-kit).
4. **You notice in time.** You have the days of the lifecycle rule to undo
   an overwrite, and the retention of each asset to find a snapshot from
   before the attack. By default the oldest one of a home directory is about six
   months old, of a database two months, and of a mailbox a month. The server
   [mails you](what-is-backed-up.md#when-backups-fail) when backups stop.

[Protect the bucket](retention-and-pruning.md#protect-the-bucket) has the
settings, and the wizard makes them all.

## What the server checks

With its own key, the server tries what an attacker would: it writes a small
file, `elpan-probe`, next to the backups, and tries to delete it and its
version. It does that when you add, change or activate a location, once a day
for the active one, and when you ask:

```
elpanctl backup location check <id>
```

The location's page and `backup location view` have the result:

- **Resists ransomware:** the key can't delete, and the bucket keeps old
  versions.
- **Does not resist ransomware:** the key can delete files or old versions, or
  versioning is off. One of them is enough. With versioning off, a key that
  can't delete can still overwrite every backup. Each reason comes with what to
  do about it.
- **Could not be checked:** the storage was out of reach, or its answer was
  unclear. An earlier result stays, with its date.

The server mails you, to [system mail](../mail/system-mail.md), when a
location that resisted stops doing so. While the active location doesn't
resist, [`elpan-check`](../operations/check-the-server.md) warns you.

The check covers the first of the four points, and not all of it: it can't see
how long the bucket keeps old versions. The other three are yours to check.

### Accept a location that doesn't resist

Some storage can't protect the backups, and [a second copy](second-copy.md)
elsewhere may be enough for you. Accept the location with a reason, on its page or with:

```
elpanctl backup location accept <id> --reason "<why>"
```

`elpan-check` then stops warning, and the location keeps its badge. If a later
check finds another reason, or one you had repaired comes back, the warning
returns. `backup location withdraw-acceptance <id>` takes it back.

## After an attack

1. **Disable the server's key** at the storage, so that nothing more can be
   written or read with it. Don't delete anything in the bucket.
2. **Stop `expire` and `prune`** on the maintenance host until you are done, so
   that no snapshot expires while you work.
3. **Find the last good moment.** Look for when the attacker came in, not
   for when the damage showed.
4. **If backups were overwritten,** bring back the versions from before that
   moment with your storage's own tools and the administrator key. `verify`
   [names them](verify.md#when-backups-are-damaged).
5. **Rebuild on a new machine** with a new key for the server, made with the
   same policy, and a cutoff before the attack:

   ```
   sudo elpan-restore --recovery-kit /root/recovery-kit.json \
     --access-key <new-access-key-id> \
     --at 2026-12-24T00:00:00Z --dry-run
   ```

   [Bare-metal disaster recovery](restore.md#bare-metal-disaster-recovery)
   has the whole procedure. If the kit has the old key's secret in it, take
   that out first, so that `elpan-restore` asks for the new one. Don't clean the old server and go on with it.
6. **Change what the attacker could read:** passwords, API keys and the keys
   in the accounts' applications. The backups hold them as they were. They
   could read the encryption password too, so make a [new
   location](locations.md) with a password of its own.

When only one account was broken into, you don't need to rebuild the server. A [clean
restore](restore.md#restore-an-asset) of its home directory also removes the
files that were added since.

## What isn't covered

- **The storage account itself.** Whoever has its administrator key, or root
  on storage you run yourself, can delete everything. Turn on a second
  sign-in step for the account, and keep [a second copy](second-copy.md) at
  another provider.
- **The maintenance host.** Its key can delete backups. The versioning rule
  gives you the same days to bring them back.
- **The time since the last backup.** Work done after it is lost. Shorten
  the [interval](schedule.md) of what changes
  every day.

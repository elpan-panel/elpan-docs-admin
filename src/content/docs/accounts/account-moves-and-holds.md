---
title: Account moves and holds
description: Account holders moving a whole account into an account on another server, or another account on this one, with elpan-migrate. What you provide, the hold that keeps an account still for the last copy and what it stops, the Held page and elpanctl hold, clearing a stuck hold, and an abandoned move.
sidebar:
  order: 5.35
---

An account holder can move everything in their account, every domain, the
whole home, every database, app servers, containers, Allow/Deny List
entries, webhooks and the crontab, into an account on another Elpan server
or on this one. They run `elpan-migrate account …` on a machine of their
own and approve it in each account, as for a
[domain move](./domain-moves.md); every domain moves as it does there. For
the last copy, the tool *holds* the giving account still.

What the holder does and sees is in the account docs:
[Move your account to another server](docset:account/migration/move-your-account)
and [When your account is held](docset:account/migration/when-your-account-is-held).

## What you provide

The switches and limits of a [domain move](./domain-moves.md#the-switch)
apply to both accounts; nothing else turns account moves on or off. An
account without domains moves with a domain limit of 0, or with adding and
removing domains off: only the switch for moves and an active account
count for it.
Beyond them:

- **The receiving account.** A holder can't create an account, so you
  [create it](../getting-started/create-an-account.md), usually under
  another name: the tool renames the databases and rewrites the home path
  in the settings files it knows. It may already have content of its own:
  the move writes nothing over it.
- **Its limits**: room under the [domain limit](./limits.md#domains) for
  every domain, the storage for the home, the mail and the databases, the
  mailing list and webhook limits, the limit of
  [application servers](./limits.md#application-servers), and
  [persistent services](./limits.md#persistent-services) if the account
  has containers. The holder's `plan` names the one that is
  short, and they ask you.
- **The old account afterwards.** The tool deletes nothing. After the
  switch the giving account stays held, its domains as inactive copies,
  until its holder releases it or asks you to close it:
  [terminate or delete](./suspend-terminate-delete.md) it then. A held
  account can be suspended, terminated and deleted as any other; deleting
  it removes what the hold left on the server.

The approval shows two more choices: **Give everything in this account**
and **Receive a whole account**. The **Auth Log**'s **Domain transfer
authorized** row says which, e.g. "elpan-migrate may give everything in
this account to another account".

## What a hold does

A hold is a state of its own, not a suspension: the account's status
doesn't change, and suspending or unsuspending it leaves the hold as it is.
The tool sets it under the holder's giving approval for everything, and
nothing else can:

- **during the switch**, under a lease: the tool takes 30 minutes and
  renews it every ten (the panel allows at most six hours ahead). A sweep
  every minute releases a hold whose lease ran out, so an account comes back
  by itself within half an hour of the tool stopping;
- **during an `export --still`**, under a lease, released at the end;
- **after the switch**, with no lease, until released.

An account pending deletion or being deleted can't be held.

While an account is held:

- its users, `<u>`, `<u>-www` and `<u>-mail`, sign in over SSH only with a
  move's transfer access; their own keys and passwords are refused;
- its crontab is put aside, and its services, containers and app servers
  stop and don't start again, neither at a login, by linger, nor by a
  request;
- every process of the main and web users ends, except the move's own copy
  over SSH;
- FTP and SFTP logins with a share's address fail as unknown users;
- the panel and the API refuse every change by the holder (`403`,
  `account-held`), and so do the file API and the terminal.

The account's mail user is left: its processes are Dovecot's, and they
follow the domains' availability, which the switch sets as on a domain
move. The holder's panel shows a notice with **Release the hold**, and their
system mailbox gets a message when the hold begins and ends.

A release puts back what the hold stopped: the crontab (unless one was
installed meanwhile: that one is kept, and the old one stays in
`/var/lib/elpan/hold/`), the app servers, linger for an active account with
persistent services, and the user units that were running.

## See and clear holds

**Accounts** › **Held** lists every held account: since when, until when
(or **Until released**), by which application, and whether it is **In
effect**, with the processes left and the transfer sessions, and
**Release**. Each held account's pages show a banner with **Release** too.

```
elpanctl account hold list             # account, status, since, until, by, appliedAt
elpanctl account hold list --report    # and settled: whether the host agrees
elpanctl account hold clear tambora    # release the hold
```

**until** is empty for a hold kept until released. **appliedAt** is when
the host steps last finished; empty means they haven't yet. With
`--report`, `--format=json` also gives each hold's `processes` and
`transferSessions`, and `reportError` when the host could not be asked.
`account hold clear` on an account that isn't held answers `released
false` and changes nothing. **settled** asks the host now whether every
part of the hold is in effect, or, after a release, undone.

The panel logs `Account held` and `Account hold released` with the account
and who released it (`transfer`, `owner`, `operator`, `lease`):

```
journalctl -u 'elpan-panel*' -g 'Account hold'
journalctl -t elpan-ssh-held        # SSH logins refused for a held user
```

### A stuck hold

A hold under a lease ends by itself; one left after a move ends when
somebody releases it. Clear a hold when its holder asks and can't do it
themselves, or when it doesn't settle:

- **Not settled after a few minutes**: run `elpanctl account hold clear`, then let
  the tool hold the account again, or ask the holder to run the switch
  again. Every step is idempotent.
- **The tool is still running**: it renews the hold, which sets it again.
  To stop a move, disconnect its approval in the account
  (**Integrations** › **OAuth** › **Connected apps**, by
  [acting in the account](./acting-in-an-account.md)): the tool's tokens
  stop at once and its lease runs out.

:::caution[Releasing after a move]
A hold left after a move keeps the old account from running beside the new
one. Released, its cron jobs, containers and app servers start again on
this server while the same ones run on the receiving server. To retire the
account, terminate or delete it instead.
:::

## An abandoned move

A move abandoned before its switch leaves its state in the receiving
account's `~/.local/state/elpan-transfer/`, and the home then refuses a copy
from another giving account. Removing the directory ends that copy; what it
wrote stays, as the account's own files.

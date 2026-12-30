---
title: Git servers
description: "The server's side of the git servers (Forgejo) the accounts host: giving an account one, how it runs inside the account, its log, what an update of the package does to its database, backup and restore, and suspended and moved accounts."
sidebar:
  order: 8
---

An account holder can host a git server at a hostname of the account: a
[Forgejo](https://forgejo.org/) instance for the account's domain users,
whom the holder admits by group. The holder's side is in the account docs,
[Host a git server](docset:account/git/git-server). This page is
the server's side.

## Give an account one

Set **Git servers** above 0, on the account or on its hosting plan. It is 0
by default.

```
elpanctl account edit <username> --git-service-limit=1
```

See [Limits](../accounts/limits.md#git-servers). To see which accounts have
one:

```
elpanctl service list --type=gitservice
```

## It runs as the account

Each git server is an app server of its account, run by the account's login
user inside the account's limits, with a SQLite database. Nothing of it runs
as root or is shared between accounts. It starts on the first request and
stops after the account's [idle time](../accounts/limits.md#application-servers),
ten minutes by default, so an unused one costs no memory. There is no
administrator password: the people in the holder's administrators' group
run it, signed in through the panel.

Its log is in the journal, under the service's id without the dashes. A git
server that doesn't start says why there:

```
journalctl -u 'user-*-appserver-<id>-server.service'
```

If its units or its web server configuration need writing again, run
`elpanctl service refresh <service id>`.

Members' access is asked of the panel, and the answer is kept for 30
seconds. While the panel doesn't answer, people can't use their git server.

## Updates

An update of the `elpan-forgejo` package restarts the git servers that are
running; one that is stopped is updated at its next start. The first start
on a new version copies the database to `copies/` in its data directory,
then migrates it, so it can take several minutes on a large one. The two
newest copies are kept.

:::caution[A git server doesn't go back a version]
Forgejo's migrations can't be undone. After an older `elpan-forgejo` is
installed, a git server whose data is newer refuses to start.
:::

## Backup and restore

The repositories and the database are in the account's home, under
`.local/share/elpan/git/`, so they are in the
[home directory's backup](../backups/what-is-backed-up.md) and nowhere
else. The panel makes a consistent copy of the database just before the
backup, and puts it in place after a restore of the home. If the copy
can't be made, the backup goes on and its log has a warning.

Restoring a home directory that has the data of a git server whose service
was deleted doesn't bring the service back.

## Suspended, terminated and moved accounts

- **Suspended**: the git server stops, and its address answers 503 until
  the account is active again.
- **Terminated and deleted**: it goes with the account's home.
- **Moved to another server** by the holder: the data is copied with the
  home, but the git server isn't made on the new server.

---
title: Matrix servers
description: "The server's side of the Matrix servers (Tuwunel) the accounts host: giving an account one, how it runs inside the account, memory and disk, ports and DNS, its log, updates, backup and restore, and suspended and moved accounts."
sidebar:
  order: 9
---

An account holder can host a Matrix server for a mail domain of the account:
a [Tuwunel](https://github.com/matrix-construct/tuwunel) homeserver where
the domain's users chat, whom the holder admits by group. The holder's side is
in the account docs, [Matrix service](docset:account/domain-users/matrix-server).
This page is the server's side.

## Give an account one

Set **Matrix servers** above 0, on the account or on its hosting plan. It is
0 by default.

```
elpanctl account edit <username> --matrix-service-limit=1
```

See [Limits](../accounts/limits.md#matrix-servers). To see which accounts
have one:

```
elpanctl service list --type=matrixservice
```

## It runs as the account

Each Matrix server is an app server of its account, run by the account's login
user inside the account's limits. Nothing of it runs as root or is shared
between accounts. There is no administrator password and no registration:
its users are the domain's, signed in through the panel.

- **Memory**: about 30 MB with nobody connected, however many users it has,
  and more with busy rooms. It stops after the account's
  [idle time](../accounts/limits.md#application-servers), ten minutes by
  default, but an open app always holds a request, so a server in use stays
  up.
- **Disk**: messages and files count against the account's storage. A user who
  joins a large public room on another server brings its history here.
- **Network**: everything goes over port 443, other Matrix servers included.
  No other port needs opening. It connects out to the servers its users
  talk to.

Its log is in the journal, under the service's id without the dashes:

```
journalctl -u 'user-*-appserver-<id>-server.service'
```

One that fails to start is tried again, at longer and longer intervals up to
five minutes. `elpan-check` names those that are failing. If its units or its
web server configuration need writing again, run
`elpanctl service refresh <service id>`.

## Updates

An update of the `elpan-tuwunel` package restarts the Matrix servers that are
running; one that is stopped is updated at its next start. The first start on
a new version copies the database to `copies/` in its data directory. The
newest copy is kept.

:::caution[A Matrix server doesn't go back a version]
After an older `elpan-tuwunel` is installed, a Matrix server whose data is
newer refuses to start.
:::

## Backup and restore

The database and the files are in the account's home, under
`.local/share/elpan/matrix/`, so they are in the
[home directory's backup](../backups/what-is-backed-up.md) and nowhere
else. The panel makes a consistent copy of the database just before the
backup, and puts it in place after a restore of the home. If the copy can't
be made, the backup goes on and its log has a warning.

:::caution[Restoring turns the server back in time]
Other Matrix servers have seen what happened after the backup. Rooms shared
with them can miss messages or need to be joined again after a restore.
:::

## Suspended, terminated and moved accounts

- **Suspended**: the Matrix server stops, and its address answers 503 until
  the account is active again. Nobody is signed out.
- **Terminated and deleted**: it goes with the account's home.
- **Moved to another server** by the holder: the data is copied with the
  home, but the Matrix server isn't made on the new server.

---
title: elpan-maint
description: "The maintenance CLI. The commands that work while the panel's web process is down or not set up yet, initializing the server, the deploy tasks of an upgrade, the emergency sign-in and the configuration intent among them, and server refresh."
sidebar:
  order: 4
---

`elpan-maint` is the maintenance CLI: the few commands that must work while
the panel's web process is down, broken or not set up yet. The installer,
the upgrade, the packages' scripts and the password hook run them, and so
do you when you repair a server. Every other command is
[elpanctl](elpanctl.md)'s, and none of these is in elpanctl but
`server login`, which is `elpanctl server login` while the panel runs.

Like elpanctl, it runs in a root shell on the server
(`/usr/sbin/elpan-maint`, root only) and switches to the panel's own user
itself. It works on the panel's database and on the host directly, never
through the web process, and it takes the same command names, `list`,
`help` and options as elpanctl:

```
elpan-maint <command> [arguments] [options]
elpan-maint list
elpan-maint help deploy run
```

| Command | What it does |
| --- | --- |
| `server init <hostname>` | Creates the server. The installer runs it once. |
| `server login [<username>]` | A sign-in token for the admin app, the way in for any admin user, while the panel's web process is down; otherwise use `elpanctl server login` ([Emergency sign-in on the host](../admin-access/break-glass.md)). |
| `server refresh` | Re-runs the server-wide sync (below). |
| `server restore-prepare [--ip-map=<old>=<new>] [--ip-public=<address>=<public>]` | Prepares restored accounts' base directories, quotas, sync, Valkey logins/ACLs, and IP address groups during bare-metal recovery ([Restore and recover](../backups/restore.md#bare-metal-disaster-recovery)). |
| `backup restore-all` | Restores account home directories, SQL databases, and mailboxes on a replacement host ([Restore and recover](../backups/restore.md#bare-metal-disaster-recovery)). |
| `deploy run`, `deploy status`, `deploy mark` | The deploy tasks of an upgrade ([Updates](../operations/updates.md#deploy-tasks)). |
| `deploy is-initialized` | Exits 0 when `server init` has run, 1 when not, for scripts. |
| `intent status`, `intent rebuild` | Whether each daemon applied the configuration intent, and writing it again ([Server configuration](../operations/server-configuration.md)). |
| `account invalidate <username>` | Ends every session of an account ([Acting in an account](../accounts/acting-in-an-account.md#end-every-session-of-an-account)). The password hook runs it when an account's Unix password changes. |
| `mailing-list sync [<list address>]` | Rewrites the mail routing of the mailing lists. The elpan-list package runs it when it is installed or removed. |
| `toolchain cache refresh` | Finds the installed language toolchains again. The PHP packages run it. |
| `toolchain perl diagnose` | Which cpanm the panel pairs with each Perl it found, and why; when a probe now disagrees with the cached answer, run `toolchain cache refresh`. |
| `valkey memory check [--no-mail]` | How full the panel's durable Valkey is, against the alert threshold; over it, mails the operators as the ten-minute check does (at most once a day). When that Valkey is full it refuses the writes the panel needs: background jobs, locks, sign-in limits. |
| `cache orphans sweep [--dry-run]` | Deletes the cache entries in the durable Valkey that no installed build reads; `--dry-run` only counts them. |
| `db psql`, `db pg_dump` | psql and pg_dump on the panel's own database. Put their options after `--`: `elpan-maint db pg_dump -- --schema-only`, `elpan-maint db psql -- -At -c 'SELECT version()'`. `db psql` also reads SQL from standard input, for scripts. |
| `database shell <database>` | An interactive shell on an account's database. |

## `server refresh`

The server has configuration of its own: the system-wide config fragments,
the server-owned panel services (the admin app, the account panel, the mail
servers, the name servers), its keys, and the splash page on the bare
hostname. They are written when the server is created and whenever it
changes, which once installed is rarely. `server refresh` re-runs that
sync, and reads the [CAA name](../certificates/caa-records.md) of each ACME
client account's certificate authority, as the worker does once a day:

```
elpan-maint server refresh
```

Run it when a release adds something the server is expected to own (a
config fragment, say), or after installing or removing
`elpan-haproxy`, which decides whether the websites' HTTPS records advertise
HTTP/3; the command reports which it is and how many hosts' records it
resynced. The elpan-haproxy package runs it itself when it is installed or
removed.

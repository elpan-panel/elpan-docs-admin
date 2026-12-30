---
title: Database limits
description: "The connection cap and statement time limit of each MariaDB and PostgreSQL database (40 connections and 600 seconds by default), setting them per database server and per database, what 0 means on each engine, the reapply, and the server settings Elpan sets on the accounts' database servers (max_connections by sizing profile, lock_wait_timeout, the admin port 3307, the reserved connections) and how to override them."
sidebar:
  order: 2
---

Every MariaDB and PostgreSQL database has two limits on its login, so that
one account's stuck queries can't take a shared database server from every
other account:

- **Connections**: how many connections the database's login may hold at
  once. 40 by default.
- **Statement Time**: how long one of its statements may run before the
  server stops it. 600 seconds by default, the same as PHP's request
  timeout, so a request PHP has given up on can't leave its query running
  longer than the request could have.

Valkey has neither.

:::note[What they prevent]
A statement that never finishes while it holds a table lock, such as a
`SLEEP()` injected into a site's query, makes the next writer of that table
wait, and every reader then waits behind the writer. Each waiter keeps its
connection, visitors retry, and once the server's connections are all taken
every account on it is refused. The statement limit ends the statement; the
connection cap keeps one database from filling the server before that.
:::

## How they count

- **Per login.** Each database has a login of its own, so an account with
  three databases can hold three times the cap. Keep what one account can
  hold well below the server's connections
  ([below](#the-server-settings-elpan-sets)): at the defaults, 40 a
  database against 300.
- **What reads a dump into a database runs as the database's login.** The
  restore of an uploaded dump and `elpanctl database restore` count against
  its cap, so they are refused while the application holds every
  connection. A backup's restore ends the application's connections first,
  and refuses it new ones until the restore has ended. **Download Dump**
  and the scheduled backups run as the database server's administrator and
  don't count. None of them has a statement limit.
- **Everything else the holder runs as the login has the statement
  limit**: phpMyAdmin, Adminer, the database **Shell**, and a web
  application's installer or upgrade, whose migration is cut if it runs
  longer. Give such a database a longer **Statement Time** of its own while
  it needs one.
- **The holder's own session can lift its statement limit**, with
  `SET SESSION max_statement_time = 0` (MariaDB) or
  `SET statement_timeout = 0` (PostgreSQL). A query injected into a site
  doesn't do that, so the limit still stops it. The connection cap can't be
  lifted from a session.

A changed limit applies to the sessions the login opens from then on.
Sessions already open keep the statement limit they started with, and none
is closed to get under a lower cap.

## Set a server's defaults

The defaults apply to every database on a server that has no values of its
own. In the admin app, open **Server** > **Database Servers**, the server,
and **Edit** on its **Limits**. Or:

```
elpanctl database server set-limits mariadb-13 --connections=60 --statement-time=300
elpanctl database server set-limits mariadb-13 --default-connections --default-statement-time
```

An empty field, or `--default-connections` and `--default-statement-time`,
gives the server Elpan's 40 and 600 again. `elpanctl database server list`
shows each server's defaults.

A change queues the [reapply](#the-reapply) of that server's databases.

## Set one database's limits

A database's page is on its server's **Databases** tab: **Edit** on its
**Limits**. Or:

```
elpanctl database set-limits tambora_shop --connections=80
elpanctl database set-limits tambora_shop --statement-time=0
elpanctl database set-limits tambora_shop --default-connections --default-statement-time
elpanctl database view tambora_shop
```

An empty field, or a `--default-…` option, gives the database its server's
default again. The connections go up to 100000, the statement time up to
86400 seconds. A background worker applies a database's new values to its
login within moments, and `database view` shows its `limits`: the
effective values, its own and its server's.

The holder sees the effective values on their database's page, and can't
change them: no account form, account API operation or MCP tool writes
them. A database given to another account on this server
([Domain moves](../accounts/domain-moves.md)) keeps its values; one that
arrives from another server or from a cPanel import starts at its server's
defaults. An [upgraded](database-versions.md) database keeps its own
values, and where it has none, the newer server's defaults apply.

### What 0 means

0 is no limit of the login's own. Each engine then falls back to its
server-wide setting, which Elpan leaves at none:

| | MariaDB | PostgreSQL |
| --- | --- | --- |
| **Connections** 0 | `MAX_USER_CONNECTIONS 0`: the server-wide `max_user_connections` applies. | `CONNECTION LIMIT -1`: none. |
| **Statement Time** 0 | `MAX_STATEMENT_TIME 0`: the server-wide `max_statement_time` applies. | `RESET statement_timeout`: the server's `statement_timeout` applies. |

A server-wide value of your own ([Override a setting](#override-a-setting))
therefore reaches every login whose limit is 0.

## The reapply

The *reapply* applies every database's limits to its login again, in the
background (task kind `database-limits-reapply`). It runs:

- **once, when the server is updated to a panel that has these limits.**
  Until then a login had no limits; after it, every existing login has its
  server's defaults. A site that runs statements longer than 10 minutes on
  purpose, such as a nightly report, needs a longer **Statement Time** of
  its own from then on;
- **for one server, when its defaults change;**
- **when you ask**, e.g. after a run that failed because a server didn't
  answer:

```
elpanctl database reapply-limits
elpanctl database reapply-limits --server=mariadb-12
```

A database that fails is logged and the others go on; the task fails at
the end, with the count. A read-only database stays read-only, and a
suspended account's login stays locked. `elpanctl` follows the task as for
any [long job](../getting-started/elpanctl.md#long-jobs).

## The server settings Elpan sets

Each MariaDB and PostgreSQL server writes its settings at every start,
from the host's [sizing profile](../operations/sizing-profiles.md):

| Setting | MariaDB | PostgreSQL |
| --- | --- | --- |
| Connections | `max_connections` 100 on tiny, 150 on small, 300 on standard and large | the same |
| Lock waits | `lock_wait_timeout` 600 | |
| The admin route | `extra_port` 3307, `extra_max_connections` 16 | `superuser_reserved_connections` 10, `reserved_connections` 3 |
| A client that has gone | | `client_connection_check_interval` 10s |

- **`lock_wait_timeout`**: a statement waiting for a lock, MyISAM's
  table locks included, gives up after 10 minutes instead of MariaDB's
  default of a day.
- **The admin port 3307**: a second listener with 16 connections of its
  own, beside the accounts' 3306. Root uses it (`eudb`, the panel's
  connections as root, the telemetry agent), so it still gets in when the
  accounts have taken every connection of 3306. MariaDB would let an
  account's login in on it too; the firewall is what keeps it out, by
  admitting only root and the panel from the host, and the telemetry agent.
  Applications and SSH tunnels use 3306.
- **The reserved connections**: PostgreSQL keeps 10 connections for
  `postgres` (the panel and `eudb`) and 3 for the telemetry agent, so the
  accounts have 287 of 300.
- **`client_connection_check_interval`**: when PHP gives up on a request
  and its connection closes, PostgreSQL stops that connection's statement
  within 10 seconds instead of running it to the end. MariaDB has no such
  setting: there a statement runs on after its client has gone, until it
  ends or reaches its statement limit.

`max_statement_time` and `statement_timeout` stay 0 server-wide: the
panel's migrations, dumps, restores and upgrades run long statements on
purpose, and the limit is per login instead.

### Change the connections

`userdb_max_connections` in `/etc/elpan/sizing.conf` (20 to 10000) sets
`max_connections` for every MariaDB and PostgreSQL server, and their
systemd `TasksMax=` follows at that number + 100. Apply it, then restart
each server:

```
elpan-sizing apply
systemctl restart elpan-userdb-mariadb-13.service
systemctl restart elpan-userdb-postgres-19.service
```

:::caution[A restart cuts every connection]
Restarting a database server drops every account's connections to it.
Restart one at a quiet time.
:::

Each connection costs memory, and a server's memory is capped at 10% of
the host's RAM; PostgreSQL and Valkey are also slowed from 8%. On an 8 GB
host, 300 idle PostgreSQL connections already come close to the 8%. Raise the connections only on a
host with the memory for them.

### Override a setting

A file of your own in `/etc/elpan/userdb/<server>/conf.d/` is read after
Elpan's and wins: `*.cnf` with a `[mysqld]` section on MariaDB, `*.conf` on
PostgreSQL. For example, a server-wide statement limit for the logins whose
**Statement Time** is 0:

```
# /etc/elpan/userdb/mariadb-13/conf.d/local.cnf
[mysqld]
max_statement_time = 3600
```

```
# /etc/elpan/userdb/postgres-19/conf.d/local.conf
client_connection_check_interval = 5s
```

Restart the server to apply it.

:::caution[Two settings to leave alone]
- **`max_connections` in `conf.d` leaves `TasksMax=` where it was**: the
  server runs a thread (MariaDB) or a process (PostgreSQL) per connection
  and refuses connections once it runs out of tasks. Use
  `userdb_max_connections` instead, or raise `TasksMax=` to at least
  `max_connections` + 100 with a drop-in
  (`systemctl edit elpan-userdb-<server>.service`).
- **Don't turn `extra_port` off.** The panel connects as root to 3307 and
  fails without it, and `eudb` falls back to 3306, which the accounts can
  fill.
:::

The man page `elpan-userdb(7)` on the server has the files and the
resource limits of each server.

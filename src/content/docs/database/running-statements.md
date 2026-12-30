---
title: Running statements
description: "What the accounts' MariaDB and PostgreSQL servers are running, which sessions are listed, killing one (admin app, elpanctl database statement list and kill), and the log of kills."
sidebar:
  order: 3
---

What each MariaDB and PostgreSQL server is running for the accounts,
longest first, with **Kill** to end a session. In the admin app it's the
server's **Running Statements** tab, under **Server** > **Database
Servers**; on the command line:

```
elpanctl database statement list mariadb-13
elpanctl database statement list postgres-19 --database=tambora_shop
```

The list holds two kinds of session:

- **those running a statement**, with how long it has run, what it waits
  for and its first 200 characters;
- **those idle inside an open transaction**, timed from the start of the
  transaction. They run nothing, but they keep the locks the transaction
  took, so they can be what everyone else waits for. MariaDB shows one as
  `Sleep (in transaction)`, PostgreSQL as `idle in transaction`.

An idle session outside a transaction holds nothing and isn't listed, and
neither are the platform's own sessions: root, `postgres`, the panel's,
the telemetry agent's and the server's own threads. The panel reads the
list as root over the [admin route](database-limits.md#the-server-settings-elpan-sets),
so it works while the accounts' connections are all taken. The page is read
when it loads; **Refresh** reads it again.

## What to look for

A stuck server usually shows one old statement at the top and many
younger ones waiting for a lock behind it: on MariaDB `Waiting for table
level lock` or `Waiting for table metadata lock`, on PostgreSQL `Lock:
relation`. The old one is the cause; the waiters are its consequence, and
end by themselves once it does.

:::tip[SLEEP() in a site's query]
A statement with `SLEEP(…)` or `pg_sleep(…)` in a `WHERE` clause that the
application would never write is an attacker probing the site for SQL
injection. Kill it, then tell the account holder: the query that took it in
needs fixing in the site.
:::

## Kill a session

**Kill** ends the session: its statement stops and its open transaction is
rolled back. On a MyISAM table, rows the statement had already changed stay
changed.

```
elpanctl database statement kill mariadb-13 4711 --user=tambora_shop
elpanctl database statement list postgres-19 --format=json
elpanctl database statement kill postgres-19 81234 --user=tambora_app --since=2026-12-10T03:11:15.123456Z
```

A kill names the session as the list showed it: its id and its login, and
on PostgreSQL when it started (`since`, in the list's JSON). It is refused
when that session no longer runs, so an id the server has since given to
another session is never killed. A platform session is refused too. The
command asks first; `--yes` answers.

Each kill, done or refused, is logged with who asked (the admin user, the
API key, or `elpanctl`):

```
journalctl -u elpan-panel --grep 'kill'
```

The account holder sees their own database's running statements on its
page, without **Kill**
([Database limits](docset:account/development/database-limits)
in the account docs).

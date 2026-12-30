---
title: Housekeeping
description: "The panel's recurring sweeps, what each purges and after how long, the storage recount, deleted databases a server still holds, and the commands that run the same work on demand."
sidebar:
  order: 7
---

The panel's recurring work runs from one unit,
`elpan-panel-scheduler.service`, which sends each task to the background
workers at its time. There is exactly one scheduler; do not run a second.
`elpanctl housekeeping purge` runs the same purges on demand, with a
cut-off of your own.

## What is purged, and when

Every sweep below runs nightly unless said otherwise. `housekeeping purge`
takes the records to purge and `--before=<date>` (`"-30 days"`,
`2026-01-01`) for another cut-off than the default; a cut-off in the
future is refused. It asks before it deletes (`--yes` to answer for it),
runs in a background worker and says how many rows it removed.

```
elpanctl housekeeping purge mail-delivery --before="-30 days"
elpanctl housekeeping purge credential-use --yes
```

| Records | Removes | Default |
| --- | --- | --- |
| `mail-delivery` | Mail delivery records: the rows of the email traffic log. | Older than 100 days. |
| `mail-delivery-attempt` | The delivery attempts behind those records. | Older than 100 days. |
| `email-rejection` | Rejected-mail records, which follow the traffic log's window. | Older than 100 days. |
| `forwarder-bounce` | Forwarding delivery failures. | Older than 180 days. |
| `group-bounce` | Group delivery failures. | Older than 180 days. |
| `mail-login-source` | Mailbox sign-in sources. | Older than 180 days. |
| `credential-use` | The address of a credential's last use; the time stays. | Older than 180 days. |

The web application jobs have two sweeps of their own, in the `webapp`
commands ([Upgrade Runs](../websites/upgrade-runs.md) has the details):

| Command | Does | Default |
| --- | --- | --- |
| `webapp job purge` | Deletes settled web application jobs beyond the most recent ones per installation (`--keep`); asks first. | Keeps 50. |
| `webapp job reap` | Settles web application jobs whose worker died (`--after-hours`, at least 1), and lists them. Hourly, not nightly. | Silent for 6 hours. |

The retention of the traffic log is what an account holder sees in their
[Email Traffic Log](docset:account/email/email-traffic-log);
the admin app's view across accounts is
[Email Traffic Log](../mail/email-traffic-log.md).

Sweeps without a `housekeeping purge` of their own run on the same scheduler:
the auth log and resolved sign-in help requests after 90 days
([Auth Log](../admin-access/auth-log.md)), revoked API keys a week after
revocation, assistant conversations idle for two months
([AI assistant](../ai-features/ai-assistant.md)), Web Push devices unseen for a year,
expired certificates (`certificate purge run`), the DNS error log
(`dns error-log prune`), mailing-list posts and spool hourly
(`mailing-list housekeeping`), backup tasks finished 90 days ago, TLS
reports 90 days after the day they cover, and the
nightly `account purge due` that queues the deletion of terminated
accounts past their grace period when automatic deletion is on
([Suspend, terminate and delete an account](../accounts/suspend-terminate-delete.md)).

One MTA-STS task is not a purge but runs on the same scheduler: every 15
minutes the publication sweep takes each mail domain's next step towards
its MTA-STS setting. `service mail mta-sts sweep` runs it now
([Mail Transport Security](../mail/mail-transport-security.md)).

## The storage recount

Every ten minutes the scheduler re-measures the storage of up to 50
accounts: first those never measured, then the ones whose figure is more
than an hour old, oldest first. The figure drives the account's storage
ratio and the threshold notices to its holder. Accounts being purged are
skipped.

```
elpanctl account storage update tambora
```

measures one account now and shows its usage.

## Repairs

One command repairs the DNS records of web hosts rather than purge
anything. It is not scheduled.

```
elpanctl dns resync-web-records --dry-run
elpanctl dns resync-web-records
```

It asks every website what records it should have (its A and AAAA records
above all) and every other web service of the panel for its HTTPS service
binding record, and adds and publishes what a host lacks; a host that has
everything is not touched. `--dry-run` lists the hosts and the records
each lacks without changing anything. It runs in a background worker.

## Deleted databases a server still holds

When an account holder, an operator or an account deletion deletes a
database, the panel row goes at once, and the database and its login are
dropped from their server (PostgreSQL, MariaDB or Valkey) in a background
worker. When that server does not answer, because it is stopped, restarting
or unreachable, the database, its data and its login stay on it. The panel
keeps a record of each such removal and tries it again every minute at
first, then less often, up to once an hour, until the server answers. Each
failed attempt is a warning in the panel's log (`journalctl -u
'elpan-panel-*'`, channel `database`).

```
elpanctl database removal list
elpanctl database removal retry
```

`list` shows every removal still waiting, with its server, the attempts
and the last error. `retry` tries them all now, whatever the wait, in a
background worker that it follows to the end; run it once you have brought
the server back, rather than wait up to an hour. It fails when a database
is still on its server, or when the timer's own round is running.

A database created again under the same name on the same server, before
the old one was dropped, is never dropped: the new database keeps the
name, and the data that was still under it. With [Telemetry](telemetry.md)
enrolled, `elpan_database_removals_pending` and
`elpan_database_removal_oldest_age_seconds` show removals that wait.

## See that it ran

The scheduler's journal (`journalctl -u elpan-panel-scheduler.service`)
has each task. With [Telemetry](telemetry.md) enrolled,
`elpan_scheduler_task_last_success_timestamp_seconds{task}` and
`elpan_scheduler_task_next_run_timestamp_seconds{task}` say when every
scheduled task last succeeded and when it is next due, so a sweep that
stopped is visible from outside rather than silent.

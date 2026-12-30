---
title: Updates
description: The Elpan package repository, upgrading with dnf, what is interrupted meanwhile, what a panel upgrade does by itself (the 503 window, migrations, deploy tasks, the configuration intent), rebooting after an upgrade, and what to do when a deploy task fails.
sidebar:
  order: 2
---

Elpan is a set of RPM packages from one repository. `dnf upgrade` moves
the whole platform in one transaction, and the panel finishes its own
upgrade afterwards: it migrates the database, restarts its workers and
runs the one-time *deploy tasks* of the release, without you.

## The repository

The installer adds `/etc/yum.repos.d/elpan.repo`, which points at the
Elpan package repository, refreshes its metadata every hour and takes
priority over the distribution's repositories. `install.sh
--repo-url <url>` installs from a mirror instead and writes that URL into
the file. See [Install a server](../installation/install-a-server.md).

## Upgrade

```
dnf upgrade
```

The `elpan` metapackage requires every component at least at the release
that goes with it, so a plain `dnf upgrade` brings the whole set over
together. Then run [`elpan-check`](check-the-server.md), and reboot when it
says that one is pending ([Reboot after an
upgrade](#reboot-after-an-upgrade)).

Upgrade everything at once, not package by package. A component the
metapackage only recommends is upgraded when it is installed and stays
absent when it is not ([Sizing profiles](sizing-profiles.md)).

### What is interrupted

A package restarts its own service when it is upgraded, so an upgrade
that brings a new web server, mail server, name server or database server
interrupts it for the seconds its restart takes: websites, open mail
connections, database connections. Which ones depends on what the upgrade
brings; `dnf check-upgrade` lists it. Do it when few visitors are there.

### Before you upgrade

An upgrade migrates the panel's database, and no command undoes it:
downgrading the packages doesn't take the database back. For a way back,
take a snapshot of the whole machine first, at the provider or, on
hardware of your own, with your virtualization or storage. Going back to
it also takes back the mail and the changes that arrived since. With several servers, upgrade one that matters less, look at it for
a day, then do the rest.

A timer such as dnf-automatic can run the upgrade. The check and the reboot
after it are still yours.

## What a panel upgrade does

| Step | What happens |
| --- | --- |
| Before any file is replaced | The package creates `/run/elpan-panel-upgrading`. While it exists, the panel answers every request with **503** and `Retry-After: 5`: the admin app, the account and provider panels, the sign-in pages and the API. The accounts' websites and mail aren't part of it. |
| Right after the panel's files are installed | The web side (`elpan-panel-web.service`) restarts. Its start migrates the database and removes the flag before the new process takes the connections queued on the socket; the scheduler and the workers restart with it. |
| After every package in the transaction | `elpan-panel-upgrade.service` starts: it migrates again (a no-op by then), restarts the scheduler and every running worker, and runs `deploy run`. The transaction never waits for it. |

The package's own messages are in `journalctl -t elpan-panel-rpm`. If the
transaction dies before the web side restarts, a transient timer removes
the flag 15 minutes after the upgrade began and says so in its journal; a
reboot clears it too (`/run` is a tmpfs).

```
systemctl status elpan-panel-upgrade.service
journalctl -u elpan-panel-upgrade.service
```

The unit ends inactive on success and failed when a migration or a task
failed; the journal says which. Fix the cause and start it again:
starting it is always safe, and every step is a no-op when there is
nothing to do.

## Reboot after an upgrade

An upgrade that also installs a kernel wants a reboot. While
`elpan-panel-upgrade.service` runs, about 30 seconds on a normal upgrade,
it holds a lock that refuses every reboot and shutdown (`reboot`,
`shutdown -r now`, `systemctl reboot`), whoever asks: you in a terminal,
root included, a script, a cron job or dnf-automatic.
`systemctl reboot -i` does not override it. The refusal names the run (the
PID varies):

```
Operation inhibited by "Elpan Panel upgrade" (PID 7030 "systemd-inhibit", user root), reason is "migrating the panel database and running its deploy tasks; reboot once elpan-panel-upgrade.service has finished, or stop it first (systemctl stop elpan-panel-upgrade.service) and it resumes at the next boot".
```

So after `dnf upgrade`, reboot once the run is over. This waits for it, up
to ten minutes, and reboots only if it succeeded:

```
elpan-check --only upgrade --wait 600 && reboot
```

To reboot at once, stop the run
first; the lock goes with it, and the run starts again at the next boot:

```
systemctl stop elpan-panel-upgrade.service
reboot
```

:::caution[A scripted reboot fails, it does not wait]
A script or job that reboots right after `dnf upgrade` gets the refusal
while the run holds the lock. Use the command above in it.
:::

A power loss gets through, and the run resumes the same way: at
boot, `elpan-panel-upgrade-resume.service`, which starts with the panel,
starts again a run that was cut short or failed; there is nothing to
enable. An upgrade that lands while a run is
going gets its own run right after. Every step is safe to repeat.

:::caution[Units are replaced on upgrade]
The panel's units ship in `/usr/lib/systemd/system/` and every upgrade
replaces them. Put a change in a drop-in under
`/etc/systemd/system/<unit>.d/` (`systemctl edit <unit>` creates one),
which upgrades leave alone.
:::

## After an upgrade

Run [`elpan-check`](check-the-server.md): it says whether every service
came back on the new packages, and what to restart or merge where one did
not. What an upgrade changes in the panel's records runs as its deploy tasks,
once, on its own. `elpan-maint server refresh` re-runs the server-wide sync (configuration
fragments, the panel's services, keys);
[elpan-maint](../getting-started/elpan-maint.md#server-refresh) says when it
is needed.

## The operating system

`dnf upgrade` also brings the distribution's updates. Some packages the
distribution has too, Postfix among them, come from Elpan's repository in
its place: their fixes arrive with Elpan's updates, and the distribution's
advisories for them don't apply to what is installed. The telemetry agent
reports the updates pending, the security updates among them, and whether
a newer kernel is installed than the one running, so a central system can
tell which servers wait for a reboot ([Telemetry](telemetry.md)).

## Deploy tasks

The post-upgrade run does them by itself. This section is for when
`elpan-panel-upgrade.service` failed on one, or `elpan-check` reports one.

*Deploy tasks* are the work a release does on an existing server after its
code is in place: refresh every forwarder, re-render a fragment for every
website, republish DNS, backfill a value. Each one runs once per server,
from `elpan-maint deploy run`, and the panel keeps its state.

| State | Meaning | On the next run |
| --- | --- | --- |
| pending | The task has never run here. | Runs. |
| `done` | Ran and succeeded. | Skipped. |
| `baselined` | The server was installed after the task existed, so there is nothing for it to repair. | Skipped. |
| `marked` | You recorded it as done by hand. | Skipped. |
| `failed` | Stopped with an error. | Runs again. |
| `waiting` | A precondition is not met, typically a system package the task needs is not installed yet. The tasks after it wait too. | Checked again. |

A fresh install baselines every task that exists at the time, so it never
runs old repairs. A waiting task is not a failure: `deploy run` exits 0
and the upgrade unit ends inactive.

```
elpan-maint deploy status
elpan-maint deploy run
elpan-maint deploy run --dry-run
elpan-maint deploy run --task=<id>
elpan-maint deploy mark <id>
elpan-maint deploy mark <id> --pending
```

`deploy run` refuses while a migration is pending, and while a worker or
the scheduler started before the code on disk last changed: a worker that
still runs the code from before the upgrade loses the tasks' work without
an error. The upgrade unit restarts them at the
right moment; by hand, restart every `elpan-panel-worker@*` and
`elpan-panel-async@*` instance (`systemctl restart
elpan-panel-worker.service` restarts the whole pool) and
`elpan-panel-scheduler.service` first. `--task` runs one task whatever its
state; every task is written to be safe to run again. `deploy mark`
records a task you did by hand, and `--pending` deletes its record so it
runs again.

:::note[Supported upgrade paths]
The oldest release that upgrades directly to the current one is
elpan-panel 1.1.50. A release deletes the deploy tasks every supported
server has already run, and `deploy run` refuses a server that skipped
them. A server on an older release (1.1.0 among them) first upgrades to a
release from 1.1.50 to 1.1.87, lets its upgrade finish, and then upgrades
to the current one. A new major version is reached the same way, only from
the last release of the previous one.
:::

## The configuration intent

After its tasks, `deploy run` writes the [configuration
intent](server-configuration.md) again, every kind, when the release
writes a kind the server has not had or writes them differently. Only the
documents that differ are written, and the daemons' transformers apply
them within a minute. An object it cannot write fails `deploy run` after
the rest are written, and the next one tries again. An upgraded
transformer renders everything again on its next run, since its build is
part of what it compares.

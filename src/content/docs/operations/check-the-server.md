---
title: Check the server
description: elpan-check after every dnf upgrade and whenever something seems wrong; why it waits, reading its result and exit status, what to do about a container on its old image, a process using replaced files, a pending reboot, an .rpmnew file, a transformer that is not clean or an unfinished post-upgrade run; --json and last.json for scripts and monitoring; your own checks in /etc/elpan/check.d.
sidebar:
  order: 2.5
---

`elpan-check` says whether every part of the server works: the units and
containers, the database, DNS, the web edge, mail, the panel, the
packages, disk space and the clock. Run it after every `dnf upgrade`, and
whenever something seems wrong:

```
dnf upgrade && elpan-check
```

It changes nothing on the server: it starts, restarts and reloads no unit
and runs no transformer. Where it knows the repair, it prints it for you to
run. It needs neither the panel nor `elpanctl` nor `elpan-maint`, so it
still answers when an update broke the panel, and then says so. Run it as
root.

## After an update

Right after `dnf upgrade` the server is still settling: units restart,
containers start on their new images, the panel's post-upgrade run
migrates its database, and the transformers render the configuration
again. A check that fails then is tried again every 5 seconds, and
reported only if it still fails after 60 seconds. A run started the moment
dnf returns doesn't report a service that is still restarting.

```
elpan-check --wait 300    # a slow server: try failing checks for 5 minutes
elpan-check --wait 0      # report at once
```

`--wait 0` suits a run when nothing was updated: a check that fails then
is not waiting for anything.

## Read the result

```
# elpan-check
Elpan check of srv1.kerinci-data.test, 2026-12-12 10:14 UTC (elpan-panel 1.1.238, 91 elpan packages)

packages    ok    1012 packages, dependencies satisfied, nothing to merge
upgrade     ok    elpan-panel 1.1.238: the post-upgrade run has finished
units       ok    elpan.service and the 28 units it wants are active, 28 timers and path units waiting, none failed
containers  FAIL  run the image they had before the update: elpan-nginx.service
                  FAIL systemd-elpan-nginx runs image 346f901dba1b, but localhost/elpan-nginx:latest is now 9e01c2d4a7b3
                  next: systemctl restart elpan-nginx.service
restart     WARN  1 unit uses replaced files: elpan-ftp.service
                  WARN elpan-ftp.service: /usr/lib64/libssl.so.3.5.1
                  next: systemctl restart elpan-ftp.service
...
1 failed, 1 warning, 35 ok
```

A `FAIL` is something that doesn't work, or won't for long; a `WARN` works
for now but wants your attention. Under a check that isn't ok are the
items it found, and the `next:` line is the command to run or the place to
look. Run it, then `elpan-check` again. `--verbose` (`-v`) shows what
every check looked at, the ok items included.

The exit status gives the same result to a script:

| Exit status | Result |
| --- | --- |
| 0 | Every check is ok. |
| 1 | Warnings, no failure. |
| 2 | A check failed. |
| 3 | `elpan-check` could not run: an unknown option or check name, or not root. |

:::note[Local only]
Every probe runs on the server itself, through its sockets, its own
ports and the tools in its containers. A clean result doesn't say that
the world reaches the server: a firewall upstream, a DNS delegation or
a blocked port at the provider is for an outside monitor to see.
:::

## Common findings

### A container on its old image

An update that ships a new image loads it and restarts the service, so
this is the exception: the restart failed, was cut short, or was held back.
Until it restarts, that service runs the old code, without the fixes the
update brought. Restart the units named in `next:`; each one's service is
interrupted for the seconds its container takes to start.

### A process using replaced files

An update replaced a binary or a library that a running process still has
loaded, so that process runs the old code, often without a security fix.
It is common after an update of a shared library, such as OpenSSL: the
packages restart their own services, not every program that uses the
library.
Restart the units named; this is a warning because they keep working
meanwhile. When systemd itself is named, `systemctl daemon-reexec`
reloads it without stopping anything. "User sessions" are processes of
people logged in, over SSH among them: they end when those users log
out.

### A reboot pending

A kernel, glibc, systemd or firmware update takes effect only at the next
boot. Reboot when it suits you, after the panel's post-upgrade run is over:
until then the run refuses every reboot
([Reboot after an upgrade](updates.md#reboot-after-an-upgrade)).

### A configuration file to merge

A `.rpmnew` file beside a configuration file means that you had changed
that file and the update brought a new version of it: dnf kept yours, in
use, and put the package's new one beside it. Compare the two, copy into your
file what the new one added, and remove the `.rpmnew`. A `.rpmsave` is
the opposite case: the package's file replaced yours, and
yours was kept under that name. Only those beside an Elpan package's
configuration make a warning; `--verbose` lists the rest of the system's.

### A transformer not clean

A daemon's configuration doesn't match what the panel wants: its
transformer failed, hasn't run since the boot, or would change files a run
should already have written, e.g. a file edited by hand. Right after an
update this is usually the transformer rendering everything again, which
`--wait` covers. If it stays, [Server
configuration](server-configuration.md) says what each state means, and
the transformer's `diff` shows what a run would change ([The transformers'
commands](configuration-drop-ins.md#the-transformers-commands)).

### The post-upgrade run not finished

The panel's post-upgrade run migrates its database and runs the deploy
tasks of the release ([What a panel upgrade
does](updates.md#what-a-panel-upgrade-does)). While it runs, wait. When
it failed, its journal says which migration or task; fix the cause and
start it again, which is always safe. When it never ran or was cut short,
start it.

## For scripts and monitoring

`--json` prints the same report as JSON: the host, the time, the overall
`status` (`ok`, `warn` or `fail`), the `counts`, and for each check its
`name`, `status`, `summary`, `details`, `hint` and `seconds`. Every full
run, one without `--only` or `--skip`, also keeps its report in
`/run/elpan/check/last.json`, in the same form, readable by any user. It is
the last run's, as old as its `time` says, and a reboot clears it.

```
elpan-check --wait 300 --json > /root/after-update.json
jq -r '.checks[] | select(.status != "ok") | "\(.name): \(.summary)"' /run/elpan/check/last.json
```

`elpan-check` runs only when you run it. For a monitor, run
`elpan-check --wait 0` from it and alert on the exit status; the probes
take seconds.

## Choose the checks

```
elpan-check --list                       # every check, its order, where it comes from
elpan-check --only containers,restart     # these checks only
elpan-check --skip resources              # all but this one
elpan-check --deep                        # the slow checks too
```

`--list` shows only the checks that apply to this server: a package that
isn't installed has none. `--deep` adds `rpm -V` of every Elpan package's
files, which finds a file changed since it was installed, and takes
minutes rather than seconds.

## Your own checks

Each Elpan package that runs a service ships its checks in
`/usr/lib/elpan/check.d/<name>.check`, and they come and go with the
package. Yours go in `/etc/elpan/check.d/`, which package updates never
touch:

- **Add one**: a file with a new name. Its checks run with the rest, in
  the same report and the same exit status.
- **Replace a package's**: a file with the same name as the package's,
  e.g. a copy of it that you changed.
- **Turn one off**: a symlink with its name to `/dev/null`. This works for
  the built-in checks too (`packages`, `units`, ...).

```
ln -s /dev/null /etc/elpan/check.d/ftp.check
```

:::caution[A replacement doesn't follow the package]
Your file wins over the package's from then on, also after an update that
changed the package's check, e.g. for a port it moved. Compare the two
after updates, or remove yours when you no longer need it.
:::

A check file has the syntax of a systemd unit: a `[Check]` section, then
one `[Probe]` section for each thing to look at. A check that watches the
disk your own backups go to:

```ini
# /etc/elpan/check.d/backup-disk.check
[Check]
Description=the backup disk is mounted and has room
Hint=journalctl -u mnt-backup.mount

[Probe]
Description=/mnt/backup is mounted
Command=mountpoint -q /mnt/backup

[Probe]
Description=/mnt/backup is under 85% full
Command=sh -c "df --output=pcent /mnt/backup | tail -n 1 | tr -dc 0-9"
WarnAbove=85
```

`elpan-check --only backup-disk` tries it. A probe can also open a
connection and read its greeting, send an HTTP request, verify a
certificate or ask a DNS server; `man 5 elpan-check` has every key. A key
the file doesn't know, or a value it can't read, makes the check fail with
the file and the line, so a typo never passes as a check that checks
nothing.

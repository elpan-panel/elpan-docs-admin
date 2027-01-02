---
title: The host system
description: "What Elpan changes on the machine it is installed on: SELinux, firewalld, the repositories and the system resolver; what keeps accounts apart, each account's own /tmp and how to turn it off; process privacy, letting a monitoring agent of your own see processes and services, managing the system resolver yourself, changing an account's password as root, the log of files changed over FTP, and changing the password of the panel's own database."
sidebar:
  order: 9.7
---

What Elpan takes over on the machine, for when something of your own has to
live beside it.

## What the installer changes

| On the host | What changes |
| --- | --- |
| SELinux | Turned off on the kernel command line. Elpan runs only with it off: the installer waits for the reboot before it goes on. |
| Quotas | With `--setup-quotas`, turned on in `/etc/fstab` and, for the root filesystem, on the kernel command line. |
| firewalld | Removed. Elpan has its own [firewall](firewall.md). |
| dnf repositories | EPEL, Remi and Elpan are added and CRB is enabled. Elpan's takes priority over the distribution's. |
| DNS resolution | Elpan's resolver becomes [the system resolver](#the-system-resolver). |
| `/proc`, the system bus | Closed to other users ([Process privacy](#process-privacy)). |
| `fwupd`, the runtime journal | On the `tiny` and `small` profiles, `fwupd` is masked and the journal in RAM is capped. |

What you install yourself runs as on any EL10 host, as long as it leaves
the ports in [Firewall](firewall.md#what-is-open) to Elpan and opens its own
there.

## What keeps accounts apart

SELinux is not one of the layers: Elpan runs with it off and ships no
policy for it. These keep an account away from the other accounts and from
the server:

- **Unix users.** Each account has its own users
  ([What an account is](../accounts/index.md#what-an-account-is)): its
  websites and PHP run as `<username>-www`, its shell and cron jobs as
  `<username>`.
- **File permissions.** Other users can't list an account's base directory
  (mode 711). Its home directory is open only to the account, its `-www`
  user and the web server.
- **A file system of its own.** An account's programs have their own `/tmp`
  and see no other account in `/home` ([below](#what-an-account-sees-of-the-disk)).
- **Process privacy.** An account doesn't see other accounts' processes,
  logins or the state of system services ([below](#process-privacy)).
- **Resource limits.** Memory, CPU, I/O weight and the number of processes,
  in the account's systemd slice ([Resources](../accounts/limits.md#resources)).
- **The firewall.** An account can't reach the cloud's metadata service
  ([Outgoing traffic](firewall.md#outgoing-traffic)).
- **The script gate.** A file that a website wrote doesn't run as a script
  ([Which scripts websites run](../websites/script-gate.md)).

## What an account sees of the disk

Every program of an account, whether a website's PHP, an app server, a
container, a cron job or a shell, runs with a view of the file system that is
the account's own:

- `/tmp` and `/var/tmp` are `/home/<username>/private/tmp`. What is in it
  counts in the account's storage, so an account can't fill the server's
  `/tmp`, and a file unused for 10 days is deleted.
- `/home` shows the account's own directory alone.
- `/etc/hosts` is the server's, with the account's private address added as
  `private.internal`. A line you add to the server's file reaches the accounts'
  running programs within seconds.

So an account holder's file in `/tmp` isn't in the `/tmp` you see as root:
look in `/home/<username>/private/tmp`. And a file you put in `/tmp` for an
account isn't where the account looks: put it in its home directory. To see
what the account sees, be it: `su - <username>`.

If a view can't be made, the program starts all the same, with the server's
`/tmp`, and [`elpan-check`](check-the-server.md) fails with the reason. After
the update that brings the views, what was already running gets its own when
it's started again; `elpan-check` warns until then, and a reboot settles it
for all. To turn the views off for every account, e.g. to find out whether
one is behind a problem:

```
touch /etc/elpan/account-view.off    # and remove the file to turn them on
```

It applies to what starts from then on. `man elpan-account-view` has the rest.

## Process privacy

Every Elpan server hides from an account's shell what it could otherwise
read about other accounts and about the server: other users' processes
and their command lines, other accounts' logins and the addresses they
came from, the state of system services, and the exact versions of the
installed packages. The `elpan-privacy` package does it, and the `elpan`
package requires it; there's nothing to install or configure, and no
`/etc/fstab` line for `/proc`. An account still sees its own processes
and its own user services.

`elpan-privacy-check` verifies each part of it, probing as an
unprivileged user, and `elpan-check` runs it with the server's other
checks.

### A monitoring agent of your own

The same rules apply to every account that isn't root, including an
agent you install yourself (node_exporter, Zabbix, Netdata). An agent
that runs as root sees everything. One that runs as its own user sees
only its own processes and can't read service or login states. To let
one through, name its user, then restart the agent:

```
elpan-privacy-allow-monitoring node_exporter
systemctl restart node_exporter
```

Do it for each agent. It keeps through upgrades and reboots.
`elpan-privacy-allow-monitoring --list` shows who was let through, and
`--remove` with the user takes it back. An agent let through reads every
process's command line, so give it a user that nothing else runs as.

While an agent is let through, `elpan-check` shows the privacy
check as a warning, so it is never left behind by mistake. To accept it,
copy `/usr/lib/elpan/check.d/privacy.check` to `/etc/elpan/check.d/` and
delete its last `[Probe]` section, the one with `Severity=warn`
([Your own checks](check-the-server.md#your-own-checks)). An agent that lists
installed packages has to run that collector as root.

See `man elpan-privacy` for each part and how to turn one off.

## The system resolver

The accounts' database host names (`<owner>_<name>.db.internal`) resolve
only through Elpan's resolver, elpan-resolver, at 10.91.3.53, and the mail
stack and the panel expect it. Its package makes it the system resolver
each time it starts, and keeps it so while it runs:

- **With NetworkManager**: through NetworkManager's global DNS, a drop-in in
  `/run/NetworkManager/conf.d/`. It overrides the DNS servers and search
  domains of every connection without changing the connections' settings,
  so whatever edits a connection (cloud-init, `nmcli con mod`, a provider's
  tooling) doesn't undo it. `/etc/resolv.conf` then lists 10.91.3.53 as
  its only name server.
- **Without NetworkManager**: by writing `/etc/resolv.conf`, and putting the
  previous one back when the resolver stops.

While the resolver is stopped on purpose (`systemctl stop elpan-resolver`,
or the seconds of a restart during an upgrade), the server uses its
connection's own DNS, and the database host names don't resolve. A crash
doesn't switch it back, so a resolver that restarts in a loop doesn't flip
`/etc/resolv.conf` each time. At boot the server starts on its connection's
DNS and switches once the resolver answers.

To manage the system resolver yourself, mask the unit that sets it, and
restart the resolver to remove the setting it has made:

```
systemctl mask elpan-resolver-system-dns.service
systemctl restart elpan-resolver
```

:::caution[Database host names need the resolver]
With the unit masked, point the server at 10.91.3.53 yourself, or the
accounts' database host names don't resolve, for their applications or for
the panel.
:::

## An account's password, changed as root

An account's password is its Unix password. Change it with
`elpanctl account reset-password`, or as on any server, with `passwd`,
`chpasswd` or `usermod -p`. Whichever you use, whoever is signed in to the
panel as that account is signed out within seconds.

## Who changed a file over FTP

`/var/log/elpan/ftp/access.log` has a line for each file read, written,
renamed or deleted over FTPS and SFTP on the shares, kept for 14 days. Each
line gives the time, the client's address, the login, the protocol, the
command, its reply code, the bytes sent and the path. A rename (`RNTO`)
ends with the path the file had before. Folder listings and sign-ins are
not in it; sign-ins are in `system.log` beside it.

## The panel's database password

The panel keeps its own data in a PostgreSQL server that only the panel and
root can reach (`elpan-db`), with a password made on the server when it was
installed. Nobody needs to know it. If it may have leaked, e.g. in a copy of
`/etc` or a support bundle, change it as root:

```
/usr/lib/elpan/db/auth.sh rotate
```

The command makes a new password, gives it to the panel and restarts the
panel, so everyone's page fails for a moment and running tasks are
interrupted: a deployment, a restore, a database upgrade. Run it at a quiet
time. It ends with `sealed` when all is well. If it was interrupted, run it
again; until then `elpan-check` reports the database.

A server [restored](../backups/restore.md) from another server's
backup keeps the password it was installed with.

---
title: Firewall
description: "Elpan's own nftables firewall: the ports it opens, rules of your own in /etc/elpan/firewall, blocking an address permanently or until the next reboot, lifting an automatic ban, what accounts and outgoing traffic are held to, and hardening SSH with elpan-ssh-harden."
sidebar:
  order: 9.5
---

Elpan has its own firewall, `elpan-firewall`, in nftables. It drops
everything that comes in except what the server serves, and follows the
packages by itself: installing `elpan-ftp` opens its ports, removing it
closes them. Don't run firewalld or ufw beside it.

## What is open

| Port | For |
| --- | --- |
| 22 TCP | SSH, or the port `elpan-ssh-harden` moved it to |
| 53 TCP and UDP | DNS, with `elpan-dns` or a DNS cluster's secondary |
| 80, 443 TCP | Websites and the panels |
| 443 UDP | HTTP/3, with `elpan-haproxy` |
| 25, 465, 587 TCP | Mail in, and mail apps sending |
| 110, 143, 993, 995, 4190 TCP | Mail apps reading, and mail filters |
| 21, 990, 2222 TCP and the passive range 49152–65534 | FTP, FTPS and SFTP, with `elpan-ftp` |
| 51821, 51822 UDP | The tunnel of an [egress node](../mail/sending-from-another-address.md#an-egress-node), while there is one |
| 51830 UDP | The secondaries of a [DNS cluster](../dns-and-addresses/dns-cluster/index.md), on its primary |

`elpan-mail-plaintext-ports` and a telemetry collector that connects in
open ports of their own while they are in use.

Databases aren't open to the outside. An account reaches its own from its
programs, or through an SSH tunnel.

## Rules of your own

Put nftables statements in a file whose name ends in `.nft`, in the
directory of the chain it belongs to:

| Directory | For |
| --- | --- |
| `/etc/elpan/firewall/input.d/` | What comes in to the server |
| `/etc/elpan/firewall/output.d/` | What leaves the server |
| `/etc/elpan/firewall/forward.d/` | What passes through it, to containers of your own |

To let a monitoring server reach an exporter on port 9100, in
`/etc/elpan/firewall/input.d/monitoring.nft`:

```
ip saddr 203.0.113.10 tcp dport 9100 accept
```

Then check the whole ruleset and load it:

```
nft -c -f /usr/lib/elpan/firewall/rules.nft
systemctl reload elpan-firewall
```

Upgrades leave your files alone. Your input rules are read last, after the
server's own, so they open what is closed; to refuse an address on an open
port, use a blocklist. A reload has no gap, and if nftables refuses the
rules, the ones before stay. Don't use `restart`: it opens every port for
a moment and forgets the addresses blocked by hand.

### Containers of your own

An account's containers need nothing here: the panel runs them, and a
website points at them. That is the simplest place for your own software
too. Containers you start on the host as root, with Docker for example,
have a network of their own, and the firewall drops what passes to and from
it until a file in `forward.d/` lets it through. For Docker's default
network and a container that listens on port 8080:

```
ip saddr 172.17.0.0/16 accept
ip daddr 172.17.0.0/16 tcp dport 8080 accept
```

## Block an address

```
elpan-firewall block 203.0.113.5
elpan-firewall block 203.0.113.0/24 --until "2 hours"
elpan-firewall block 2001:db8::/32 --only ssh
elpan-firewall unblock 203.0.113.5
elpan-firewall blocked
```

The address is cut off at once, its open connections too, and stays blocked
after a restart. `--only` takes `ssh`, `mail`, `dns`, `http` or `ftp`. When a
customer can't reach the server, `elpan-firewall blocked` with their address
says whether the firewall is why.

The server's own addresses and its gateway can't be blocked, nor a network
that holds one of them. An address inside a blocked network can't be
unblocked alone: unblock the network, then block smaller ones.

A tool of yours, such as fail2ban, can add addresses to the sets
`blacklist_global`, `blacklist_ssh` and so on (`_v6` for IPv6) with
`nft add element`. Those last until the next reboot.
`/usr/share/doc/elpan-firewall/BLACKLIST.md` has the details.

:::note[Automatic bans]
The web server bans a visitor that floods it or probes for holes from ports
80 and 443, for a limited time. `elpan-firewall blocked` lists these bans
too, and `elpan-firewall unblock` lifts one early. An address in
`/etc/elpan/nginx/ratelimit-exempt.d/` is never banned; `man elpan-nginx`
has the format.
:::

## Outgoing traffic

Outgoing connections are open, for the accounts too, with two exceptions:

- **Port 25** is for root and the mail system only. An account's programs
  send through the server's mail system, where its limits apply.
- **The cloud's metadata service** (`169.254.169.254` and its IPv6
  addresses) answers root only, so a compromised site can't read the
  machine's credentials.

## Harden SSH

A new server's SSH daemon is the distribution's: port 22, and whatever
password logins it allows. `elpan-ssh-harden` makes it key-only and moves
it to a random port, and moves the firewall's opening with it:

```
elpan-ssh-harden --dry-run
elpan-ssh-harden
elpan-ssh-harden --status
```

It refuses when neither root nor you has a key to sign in with. Keep the
session you ran it in open until a second one works on the new port, and
open that port at the provider too. `--no-port` leaves the port alone, and
`--revert` undoes it all.

:::caution[It applies to the accounts]
Accounts sign in to the same daemon. Those that use a password over SSH need
a key from then on, and everyone needs the new port.
:::

`man elpan-ssh-harden` has every option and what each setting is for.

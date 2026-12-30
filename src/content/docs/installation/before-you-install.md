---
title: Before you install
description: "What to check before you rent or prepare the machine: an empty Enterprise Linux 10 host, public addresses that are on the machine itself, port 25 and reverse DNS, the ports to open at the provider, the DNS delegation of the server hostname, and running the installer from a provisioning tool."
sidebar:
  order: 1
---

Most of what can stop an install, or the mail after it, is decided when you
choose the machine. Check these before you rent it. On this page, *the
provider* is the company you rent the machine from, or your own data
center.

## The machine

- **Enterprise Linux 10**: Rocky, Alma or RHEL. The installer refuses
  anything else.
- **3 GB of RAM at least**, and 8 GB for virus scanning.
  [Sizing profiles](../operations/sizing-profiles.md) says what a host of each
  size runs. On a host of 8 GB or more, add a swap file of 1 to 2 GiB if it
  has none; a smaller one gets compressed swap in RAM from Elpan.
- **Empty.** Elpan takes over the web server ports, mail, DNS, the firewall
  and the system resolver, and the installer doesn't look for what is there
  already. Never run it on a machine that hosts sites or mail with other
  software. [The host system](../operations/host-system.md) lists what it
  changes.
- **Room on the disk.** A 30 GB disk holds everything the installer can put
  on it, and a 20 GB one the least it needs, before the first account. Add
  what your accounts will store. The installer refuses to start when `/usr`,
  `/var` or `/home` is on a filesystem with less free space than this:

  | For | Free space | On |
  | --- | --- | --- |
  | Elpan | 11 GiB | 6 GiB `/usr`, 5 GiB `/var` |
  | The programming languages | 3.5 GiB | `/usr` |
  | Homebrew | 1.2 GiB | `/home` |
  | Each version of PostgreSQL | 1.5 GiB | half `/usr`, half `/var` |
  | Each version of MariaDB | 0.9 GiB | half `/usr`, half `/var` |
  | Virus scanning | 0.6 GiB | `/usr` and `/var` |

  On a small disk (20 GB is one), the installer's `--no-devtools` and
  `--no-brew` leave out the programming languages and Homebrew. They are for
  the accounts: an application managed with Composer, or a site built with
  Node.js, needs its tools on the server.
- **Root access**, and the provider's console for the moment the network
  configuration changes.
- **A license activation key**, one per server. Editions, prices and the
  trial are on [elpan.io](https://elpan.io/pricing/).

## Public addresses

One IPv4 address is enough, with one IPv6 address beside it if you use IPv6.
The sites, the panels, mail and DNS answer on a *shared IP address group*,
and the group can use the address the machine already has. You need another
address only for each further group, or to keep the machine's own address
apart from the one your customers' sites are on.

Every address must be configured on the machine's own network interface,
and stay the same:

- **A 1:1 NAT works, if you name both addresses.** Many clouds give the
  machine a private address and map a public one to it (an elastic,
  floating or reserved address). The group then takes the pair
  ([Behind a 1:1 NAT](../dns-and-addresses/shared-ip-address-groups.md#behind-a-11-nat)).
  Reserve the public address, so that it stays yours when the machine
  stops, and open the server's ports in the provider's own firewall too.
- **A NAT that forwards only some ports doesn't work**, nor do several
  machines behind one public address. Web, mail, DNS and FTP each need
  their own ports in full.
- **DHCP** is fine only if the provider always hands out the same address,
  and it rarely hands out a second one. Set them statically
  ([Install a server](install-a-server.md#static-addresses)).

## Mail

Two things depend on the provider. Without the first, mail doesn't leave.
Without the second, it doesn't arrive reliably:

- **Outgoing port 25.** Many clouds block it on new machines, and some
  never open it. Ask before you rent.
- **Reverse DNS** (PTR) for the group's address, which you must be able to
  set.

[Get mail delivered](../mail/get-mail-delivered.md) has the values to set and
the order to do it in. If the provider never opens port 25, mail can leave
through a small machine elsewhere
([Sending mail from another address](../mail/sending-from-another-address.md)).

## Ports at the provider

A cloud's security group or a firewall in front of the server must let in
what the server serves. Elpan's own firewall opens the same ports by
itself:

| Port | For |
| --- | --- |
| 22 TCP | SSH |
| 53 TCP and UDP | DNS, unless the server [has no DNS service](../dns-and-addresses/server-without-dns.md) |
| 80, 443 TCP; 443 UDP | Websites and the panels; HTTP/3 |
| 25 TCP | Incoming mail |
| 465, 587 TCP | Mail apps, sending |
| 143, 993, 110, 995, 4190 TCP | Mail apps, reading, and mail filters (ManageSieve) |
| 21, 990, 2222, 49152–65534 TCP | FTP, FTPS and SFTP, if the accounts use them |

Let all outgoing traffic through. [Firewall](../operations/firewall.md) has
the rest: rules of your own and blocking an address.

## DNS for the server hostname

Choose a name that the server can keep permanently, such as
`srv1.kerinci-data.test`, below a domain you control. The server hosts
the zone of that name itself, on its own name servers, and everything it
runs is named below it. For the world to find it, the parent domain has to
delegate the name to the server, with glue records:

```
; in the zone of kerinci-data.test, wherever it is hosted
srv1.kerinci-data.test.       NS  dns1.srv1.kerinci-data.test.
srv1.kerinci-data.test.       NS  dns2.srv1.kerinci-data.test.
dns1.srv1.kerinci-data.test.  A   198.51.100.21
dns2.srv1.kerinci-data.test.  A   198.51.100.21
```

The address is the shared IP address group's. Add an AAAA beside each A if
the group has an IPv6 address, and create the records once the installer has
finished. Without the delegation the panels'
hostnames don't resolve, their certificates aren't issued, and the domains
of your accounts can't use the server as their name server.

Both name servers are this one machine. A registry that asks for two different
addresses, as DENIC does for `.de`, needs a second machine: a small one that
answers DNS for the server too, in a [DNS
cluster](../dns-and-addresses/dns-cluster/index.md). You can add it at any time
after the install.

A server on the tiny profile comes without a DNS service, so don't delegate
the name to it. Its records go to your DNS provider instead: [The zone of the
server
hostname](../dns-and-addresses/server-without-dns.md#the-zone-of-the-server-hostname).
To have the server answer after all, install `elpan-dns` first.

:::tip[Check it from outside]
`dig +trace admin.srv1.kerinci-data.test` on another machine should end
at your server's address.
:::

## Install from a provisioning tool

`install.sh` runs without a terminal with `-y`. With `--reboot` it reboots
by itself and goes on after the reboot, so one command in the machine's
user data is the whole installation. [Its environment
variables](install-a-server.md#run-the-installer) do the same as the
options:

```
curl -fsSL https://repo.elpan.io/install.sh | bash -s -- -y --reboot \
  --setup-quotas --license <key> --hostname <server hostname> \
  --admin-email <address> --ip-group <IPv4 address>,<IPv6 address>
```

The command returns before the installation is finished. `elpan-maint deploy
is-initialized` tells a script whether the server is initialized, and
[The reboot](install-a-server.md#the-reboot) says where to look when it
doesn't get there.

cloud-init and the provider's agent run as root and still reach the cloud's
metadata service, which the firewall refuses to every other user, so a
site or an account can't read the machine's credentials there.

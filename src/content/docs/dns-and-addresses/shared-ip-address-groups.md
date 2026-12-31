---
title: Shared IP Address Groups
description: "What a shared IP address group is, how accounts are assigned to one, the Shared IP Address Groups screen and the certificates for the addresses, the ip-address-group commands, adding a group after install, a server behind a 1:1 NAT, and the accounts' private addresses."
sidebar:
  order: 5
---

A *shared IP address group* is a set of public addresses, IPv4 and IPv6,
that accounts' websites share. Every account belongs to one group, whose
addresses its websites' A and AAAA records point at. Each group also gets a
web server instance of its own.

The groups' addresses are the server's public ones. The server hostname and
the names below it (the panels, the mail servers, the name servers) resolve
to the addresses of every group, and the server's SPF record, which every
domain's includes, lists them all. In a [DNS
cluster](docset:fleet/dns-cluster/) the name servers have their secondaries'
addresses instead. A server needs at least one group before it can have an
account.

A group can use the machine's own address, so a server with one address
works. When the machine's own address is in no group, outgoing mail leaves
from it until you choose a group's address ([Get mail
delivered](../mail/get-mail-delivered.md#4-mail-leaves-from-that-address)).

## At install

The addresses are configured on the machine first, one IPv4 (and one IPv6,
if used) per group. One of the groups can have the machine's own.
`install.sh` creates a group per `--ip-group`:

```
install.sh --ip-group 198.51.100.21,2001:db8:1::21 --ip-group 198.51.100.22,2001:db8:1::22
```

Each one is `elpanctl ip-address-group create` with the addresses.
[Install a server](../installation/install-a-server.md) has the whole
sequence, including the NetworkManager side.

## The screen

**Shared IP Address Groups**, in the admin app's **Server** menu, lists each
group with its ID, its addresses, how many accounts use it, and when it was
created. There is no name: a group is known by its UUID.

A group's page has:

- **General Information**: the ID and the **Systemd Service** of the
  group's web server instance.
- **IP Addresses**: the public addresses, copyable.
- **IP Certificates**: one row per address, with its setting, the
  certificate pinned for it, and how the last provisioning round ended.
- **Accounts**: the accounts assigned to the group.

### IP certificates

The panel gets a certificate for each address itself, so that a connection
to the bare address is served with one. **Edit** on a row sets whether it
does (**Automatic**, **On** or **Off**), the same setting as
`certificate ip set`; a change acts at once, and an address that no longer
asks loses its certificate at the edge and on disk.
[Certificates](../certificates/index.md#ip-addresses) has the
settings, the rounds and the badges.

## The commands

```
elpanctl ip-address-group list
elpanctl ip-address-group create <address> [<address>...]
elpanctl ip-address-group address edit <address> --public=<public address>
elpanctl ip-address-group detect
elpanctl ip-address-group refresh <group UUID>
```

`ip-address-group list` shows each group's ID, its addresses, how many
accounts are in it, and which one is the `default`, where an account goes
when none is named; the default is listed first.

```
ID                                    ADDRESSES                        ACCOUNTS  DEFAULT
01a15290-cc41-7372-b260-ec3684893d9c  2001:db8:1::21, 198.51.100.21    6         true
01a15290-d74a-7714-81d3-4fec735a8743  2001:db8:1::22, 198.51.100.22    0         false
```

With `--format=jsonl` each group is one line,
`{"id": "…", "addresses": ["…", "…"], "accounts": 6, "default": true}`.

`ip-address-group create` takes the addresses separated by spaces, and
prints the new group. Each address must be configured on the machine and in
no group yet; one that is not is refused, and nothing is made. It is root's
on the server alone: an API key in
[remote mode](../getting-started/elpanctl.md#what-you-can-run) does not have it, since it
decides which of the host's addresses its web servers, name server and mail
filter listen on. There is no command that removes a group.

`ip-address-group refresh` rewrites everything that names the group's
addresses: the group's web server configuration (its httpd instance and the
nginx frontend), the name server's listening addresses, the outgoing-mail
filter's map of local addresses, and the server's own DNS records.

An account is assigned to a group when it is created, with the optional
`--ip-address-group`:

```
elpanctl account create <username> --ip-address-group=<group UUID>
```

Without it the account goes to its hosting provider's default group, when
the provider has one, and otherwise to the server's `default` group, the
one the list shows first. The account holder never sees the group; they see its addresses in their generated records.

## Add a group after install

Configure the new addresses on the machine, as at install, then create the
group and give its ID to the accounts you create from then on:

```
elpanctl ip-address-group create 198.51.100.23 2001:db8:1::23
elpanctl account create <username> --ip-address-group=<group UUID>
```

The group's web server instance and its certificates follow from the
creation. Existing accounts stay where they are, and there is no command
that moves one to another group.

:::caution[The address must be on the machine first]
The panel does not configure the network interface: it refuses an address
that is not configured on the machine ("is not configured on the system").
Add the address to the interface, then create the group. An address the
group already has must stay on the machine: once it is gone, the group's
web server cannot listen on it, while the DNS still points the accounts'
websites at it.
:::

## Behind a 1:1 NAT

Many clouds give the machine a private address and map a public one to it:
an elastic, floating or reserved address. Name both when you create the
group, the machine's own first:

```
elpanctl ip-address-group create 10.0.0.5=203.0.113.5 2001:db8:1::5
```

The web servers, the name server and the rest listen on the private address.
Everything other people see has the public one: the DNS records, SPF, the
certificate for the address, and the FTP server's replies. An IPv6 address
usually has no NAT, and is given alone.

A private address without a public one is refused, because no site on it
could be reached from the internet. For a server that only an internal
network uses, `--allow-private` accepts it.

Three things are the provider's side:

- **Its firewall.** A security group in front of the machine has to let in
  the same ports as the server's own firewall.
- **A public address that is yours.** An address that wasn't reserved can
  change when the machine stops.
- **Other machines on the same private network.** The server reaches its own
  sites and mail at the public address by itself. Whether its neighbors do
  depends on the provider's NAT.

### When the public address changes

Once a day the server compares the public address it is seen with to the one
it publishes, and warns you when they differ. It asks Elpan's license server,
which keeps nothing of the question. It doesn't change the DNS by itself:
until you do, the sites' records point at the old address.

`ip-address-group detect` asks at once and shows the result for each
address. Then set the new one:

```
elpanctl ip-address-group address edit 10.0.0.5 --public=203.0.113.9
```

The records in this server's DNS and its SPF follow, and the new address
gets a certificate. The command says how many hosts have their DNS elsewhere:
their owners have to change those records themselves. `--public=none` removes
the public address.

## The accounts' private addresses

Beside the shared public addresses, every account has a private address of
its own, where its containers publish their ports and its programs listen.
Only the account, its containers and the web server reach it; nothing from
outside does.
`account list` shows each account's (the `privateIpAddress` column) and
`account view` one account's; `account refresh` writes the account's
configuration again, its rules with it:

```
elpanctl account list
elpanctl account refresh <username>
```

### Change their network

The addresses are in `10.64.0.0/13`, or another private network if the server
was already on one that overlaps it when Elpan was installed. It exists on
this server only, and hides a real network with the same addresses. When the
server has to reach one, over a VPN for example, choose another private
network, from `/8` to `/24`, in `/etc/elpan/account-network.conf`:

```
ACCOUNT_NETWORK=172.24.0.0/16
```

Then load it, and give every account an address in it:

```
systemctl restart elpan-account-network elpan-firewall
elpan-maint account address move
```

Mounts and the containers the panel runs move along, and those containers
restart. Whatever a customer wrote the old address into, such as a compose
file or an app's settings, they have to change themselves:

```
elpan-maint account address find
```

lists such files, and the programs that still listen on an old address.

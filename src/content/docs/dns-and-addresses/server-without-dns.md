---
title: A server without its own DNS
description: "Running a server without the elpan-dns package: when it comes without, who answers for its domains then, what doesn't work, choosing where the server hostname's zone is published, removing elpan-dns from a server whose zones use it, and adding it."
sidebar:
  order: 7
---

The DNS service of a server is a package of its own, `elpan-dns`. A default
install brings it and an update keeps it. The [tiny
profile](../operations/sizing-profiles.md#what-tiny-leaves-out) leaves it
out, and you can remove it from any server. If you do, it stays away at
updates.

`elpanctl dns status` says whether the server has a DNS service, and which
zones nothing answers for.

## Who answers instead

- **A DNS provider.** Each domain's records are published there by the panel,
  at a [backend](dns-backends.md) it can write to, or entered by hand. A new
  domain starts on **Manual update**, and its owner can move it to a provider.
- **A [DNS cluster](docset:fleet/dns-cluster/).** The server needs no DNS service
  of its own there, and has the **Built-in** backend like any other.
  [Joining without `elpan-dns`](docset:fleet/dns-cluster/move-a-servers-zones#a-server-without-elpan-dns)
  has the order.
- **This server after all.** [Add `elpan-dns`](#add-it).

## What doesn't work without it

On a server with no `elpan-dns` and no cluster:

- **The Built-in backend.** No zone can be moved to it, and the server has no
  name servers to delegate a domain to. An account holder who [adds a
  domain](docset:account/domains-and-services/add-a-domain) can prove it
  with the TXT record only.
- **Private nameservers of hosting providers.** There is nothing for those
  names to stand for, so the panel refuses them.
- **What a zone on Manual update can't have**: [wildcard certificates and
  MTA-STS](dns-backends.md#manual-update), and [dynamic
  hosts](dynamic-hosts.md#dns). A zone on Cloudflare or another PowerDNS has them
  all; one at deSEC can't have dynamic hosts.

Websites, mail, databases and certificates for single names work as anywhere,
once the records are right where the domain's DNS is.

## The zone of the server hostname

The names of the panels and the mail servers are in the zone of the server
hostname, such as `srv1.kerinci-data.test`. On a server installed without DNS
that zone starts on Manual update too. **DNS Records**, in the admin app's
**DNS** menu, lists what it needs; enter those records at the provider that
serves the domain above it.

It is better at a backend the panel writes to, because it changes by itself:
the server's [DKIM key](../mail/dkim-keys.md) is in it and is replaced every
90 days, for the mail of all your domains. By hand, each new key is yours to
enter, and until you do, mail goes on being signed with the old one. The backend publishes the hostname as a zone of its own, so
the provider has to accept a zone below your domain, and not all do. Then
delegate the hostname to the provider's name servers in the zone above.

Choose it under **This server's own zone** on **DNS Cluster**, in the **DNS**
menu, or with:

```
elpanctl dns server-zone backend desec --settings=desec.json
elpanctl dns server-zone backend manual
```

The file has what the backend's form asks for, as JSON: `{"token": "…"}` for
deSEC, `{"apiToken": "…"}` for Cloudflare. Delete it afterwards. A record
that only the provider has is
[deleted there](dns-backends.md#switch-a-zone-to-another-backend).

## Remove it

:::danger[Domains on Built-in stop resolving]
Unless the server's zones are in a DNS cluster, removing `elpan-dns` stops the
answers for every zone on Built-in, the server hostname's included. The package
manager doesn't warn you, and the panel moves no zone by itself. See which they
are first: `elpanctl dns status --zones`.
:::

1. **List the zones on Built-in:**

   ```
   elpanctl dns status --zones
   ```

2. **Move them**: into a [DNS cluster](docset:fleet/dns-cluster/move-a-servers-zones), all
   at once and with their DNSSEC keys, or each to another backend by its owner,
   and the server hostname's [by you](#the-zone-of-the-server-hostname). A
   domain with a DS record at its registrar needs that record removed before it
   changes provider. Zones in a cluster stay on Built-in, and so in the list;
   otherwise go on when it is empty.
3. **Remove the package:**

   ```
   dnf remove elpan-dns
   ```

A zone that was still on Built-in keeps its backend and its records, and the
server mails its [administrators' address](../mail/system-mail.md) once with the
list. Its wildcard certificates, DNSSEC key changes and dynamic hosts are
refused meanwhile. If its owner can't move it soon, install the package again.

The firewall closes port 53. The zones and their DNSSEC keys stay on the disk,
in `/var/lib/elpan/dns/lmdb`; leave them there for as long as you may want the
service back.

## Add it

```
dnf install elpan-dns
```

It starts at once, and the firewall opens port 53. Within minutes the panel
publishes every zone again by itself, and removes the zones of domains that
were deleted meanwhile. If the zones' keys are still on the disk, the DS
records at the registrars stay right.

Zones that started on Manual update stay there. Each owner can move theirs to
**Built-in**, then change the name servers at the registrar. For the server
hostname's zone:

```
elpanctl dns server-zone backend builtin
```

Then delegate the hostname to the server, as [after an
install](../installation/before-you-install.md#dns-for-the-server-hostname).

---
title: Dynamic hosts
description: "Names in an account's domains that a router or a script keeps pointed at a changing address. Where devices send their updates and what that needs of port 80, moving hosts and their passwords from another provider with dns dynamic-host import, the limits and refused addresses behind a support request, and what to expect from DNS."
sidebar:
  order: 3.5
---

A *dynamic host* is a name in an account's domain, e.g. `home.example.com`,
whose A and AAAA records follow a device's changing address: a router on a
home or office line, a server, a script. The device reports its address over
DynDNS2, the protocol most routers and dynamic DNS clients already speak.
Account holders create and manage them themselves, in the account panel,
its API and its MCP tools; [Dynamic
hosts](docset:account/domains-and-services/dynamic-hosts) in
the account docs is what they are told, client setup included.

**Services**, in the admin app's **Server** menu, lists them with the type
**Dynamic Host**, and so does:

```
elpanctl service list --type=dynamicdnsservice
```

They have no admin screen of their own. The holder's page for one shows its
addresses, the last change with the address and the client software it came
from, and the last refused update; [act in the
account](../accounts/acting-in-an-account.md) to see it. `service remove`
removes one like any other service
([Hosts and services](hosts-and-services.md#remove-a-service)).

## Where devices send their updates

To `/nic/update` on the hostnames of the account's own **Identity Provider**
and **Mail Server** services, by default `accounts.<domain>` and
`mail.<domain>`, on any of its domains. The holder's page lists them as the
update URLs; an account with neither service has none. A request updates
only the names of the account that owns the hostname it came to, so the
server's own identity provider (by default `accounts.<server hostname>`), or
another account's hostname, answers `nohost`.

The path answers over HTTPS and over plain HTTP, and plain HTTP is not
redirected to HTTPS there, because many routers and older scripts speak
only HTTP. A password sent over HTTP can be read on the way; it lets
whoever reads it move that one name and nothing else.

:::caution[Keep port 80 open]
A device set up with an `http://` update URL needs port 80. A firewall or a
cloud security group in front of the server that closes port 80, or a proxy
or CDN in front of these hostnames that redirects HTTP to HTTPS, breaks
those devices, and most of them report no more than a failed update.
:::

[Browser verification](../websites/browser-verification.md) never gates
`/nic/update` (that exact path), whatever rules a website on the domain has:
a router cannot solve a challenge. The edge's rate limits and the ban daemon
treat it like any other request, and a device that updates every few
minutes stays far below them.

## Move hosts from another provider

When a domain comes to this server, its dynamic hosts can come with the
passwords their devices already use:

```
elpanctl dns dynamic-host import <account> <hostname> [--address <ip>]... --password
```

`--password` with no value asks for the password without echo, or reads it
from standard input when that is not a terminal, so it never shows in the
process list:

```
elpanctl dns dynamic-host import tambora home.example.com --address <ipv4> --address <ipv6> --password < password.txt
```

- `<account>` is the account's username, and the name must be in one of
  its domains, already on this server.
- `--address`, at most one IPv4 and one IPv6, gives the name the addresses
  it had at the other provider, so that it keeps resolving until the
  device's first update here. Each must be reachable from the internet
  ([below](#refused-addresses)).
- The password is kept as given. The import checks neither its length nor
  its strength.
- Run again for the same name, it sets the password and the addresses
  again, and answers `created` `false`.
- It is refused where the holder could not create the name either (another
  service publishes the name's address, a CNAME is there, the domain's DNS
  is entered by hand or at deSEC), and for a name that is another account's
  dynamic host.

The server API does the same: `POST /api/v1/dynamic-host-imports` with
`account`, `hostname`, `password` and `addresses`, a list.

The devices keep working unchanged only if their update URL was already
`/nic/update` on `mail.<domain>` or `accounts.<domain>` of the domain that
moved, with the hostname as the username; once the domain's DNS points
here, this server answers that URL. A device that updates another
provider's own server must be given the new update URL either way.

The holder can do the same without you: a dynamic host created with its
**Password** filled in keeps the password they type, such as the one the
device already has. A password a holder sets must be 8 to 128 characters
of letters, digits and punctuation, and the account panel's form also
refuses one that is too easy to guess. For an old password that fails
either rule, the import is the way.

## Limits and `abuse`

A device gets `abuse`, and nothing changes, when it goes over one of these
limits or while its account is not active:

- **Per dynamic host**: one request every 30 seconds, and one change of
  address a minute, each with two in a row allowed so that a device can
  send IPv4 and IPv6 in separate requests. The next request after the
  interval is answered as usual. A client set to update every few seconds,
  or two devices updating one name with different addresses, runs into
  these.
- **Failed sign-ins**: five a minute for one name from one address make
  that name answer `abuse` to that address; 25 a minute from one address,
  whatever the names, make every name answer `abuse` to it. Both last until
  the minute is over, and the right password gets `abuse` meanwhile. A
  wrong password counts, and so does a request for a name the update URL's
  account doesn't have (`nohost`). Devices behind one shared address, an
  office or a carrier's NAT, share the 25.
- **An account that is not active**: while the account is suspended,
  terminated or being deleted, every update with the right password gets
  `abuse`, and its names keep the addresses they had until it is active
  again. For a suspended account, the holder's page shows the refusal under
  **Last Refused Update**. The reply is the same on the mail server and the
  identity provider; the rest of the suspended account's webmail shows the
  503 page.

`911` means the panel couldn't save a change; the reason is in the panel's
log:

```
journalctl -u 'elpan-panel*' -g DDNS
```

The other replies, and what the holder does about each, are in the
[account docs](docset:account/domains-and-services/dynamic-hosts#how-often-to-update).

### Refused addresses

An address that can't be reached from the internet is refused with
`dnserr`, and the name keeps the address it has: private ranges, loopback,
link-local, the documentation ranges, carrier-grade NAT (`100.64.0.0/10`)
and IPv6 unique local addresses. The refusal is recorded on the dynamic
host, and the holder's page shows the latest one under **Last Refused
Update**, with the address and the reason.

When a request names no address (`myip` left out, or `myip=auto`), the
panel takes the address the request came from. A device that reaches the
server over a private network, a VPN or the server's own LAN is refused for
that reason. A device behind carrier-grade NAT whose router sends nothing
gets the carrier's shared public address published, which is accepted, and
nothing can connect to it;
[the account docs](docset:account/domains-and-services/dynamic-hosts#carrier-grade-nat)
explain that to the holder.

## DNS

The name gets an A and an AAAA record, each once the device has sent an
address of that family, with a TTL of 60 seconds. They are generated by the
dynamic host, as a website's are, so **DNS Records** shows them as
generated and the holder changes them only from the device. A name with an
address and no Mail service also gets the [null-mail
hardening](dns-records.md#the-null-mail-hardening).

- **A Mail service may share the name.** It publishes its MX, SPF, DKIM and
  DMARC records beside the dynamic host's addresses, and mail to
  `you@home.example.com` comes to this server whatever the device's
  address.
- **Nothing else that publishes the name's address may**: a Website, a Mail
  Server, an Identity Provider and the other web services are refused on a
  dynamic host's name, and a dynamic host on theirs. So is a CNAME at the
  name. Where a website serves `www` and `www.<domain>` is a dynamic host,
  the dynamic host's address is the one published, and the website is not
  served on `www`.
- **`mta-sts.<domain>` belongs to the MTA-STS policy while the domain has
  a Mail service**, MTA-STS on or off. Senders fetch the policy from this
  server at that name, and a dynamic host there would publish the device's
  address instead, so one is refused. One made before the Mail service is
  kept, and the domain serves no MTA-STS policy, its status naming the
  dynamic host, until it is removed ([Mail Transport
  Security](../mail/mail-transport-security.md#a-dynamic-host-on-the-policy-name)).
- **`autoconfig.<domain>` and `autodiscover.<domain>` are not kept from a
  dynamic host.** The name then has the device's address, and mail apps or
  Outlook find the domain's settings there no longer.
- **The zone's DNS must be written by the panel, at a backend that keeps a
  60-second TTL**: **Built-in**, **PowerDNS** or **Cloudflare**. A domain on
  **Manual update** ([DNS backends](dns-backends.md)), whose records the
  holder copies to their provider by hand, can't have a dynamic host, nor can one on Built-in while the server [has no
  DNS service](server-without-dns.md), and neither can one on **deSEC**, which keeps a record for at least 3600
  seconds on an ordinary domain. A domain under `dedyn.io`, whose minimum at
  deSEC is 60, is refused too: the panel doesn't ask deSEC for each domain's
  minimum.

A change of address reaches the server's name servers within a second or
so of the `good` reply on an ordinary zone. The changes of one zone are
published one after another, and each takes longer the larger the zone: on
a zone of about 5,000 records, about half a second. A hundred dynamic hosts
in such a zone changing at once, as when an ISP renumbers its lines, take
about a minute until the last one is published. Their devices get `good`
within seconds; the name servers follow.

Each change of address is also a webhook event,
`dns.dynamic_host.updated`. It goes to the account's own endpoints only,
not to the server's ([Webhooks](../integrations/webhooks.md)).

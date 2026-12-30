---
title: Outgoing Gateways
description: "How a mail domain's third-party outgoing gateway reaches the outgoing mail server, the Postfix maps that route it, the client certificate a gateway is shown, and how to check a domain's route."
sidebar:
  order: 10
---

An account holder can send a mail domain's outgoing mail through a
smarthost of their own, the **Third-Party Outgoing Mail Gateway** of the
domain's Mail service, instead of straight to each recipient. What they
set and why is in the
[account docs](docset:account/email/third-party-mail-gateway).
This page is what the server does with it.

elpan-mail-out's transformer turns the gateway into Postfix maps and, for
a gateway with a client certificate, a transport of its own
([Server configuration](../operations/server-configuration.md)). The man
page `elpan-mail-out-confgen(8)` has every detail.

## The routes

The maps are in `/var/lib/elpan/mail-out/config/`, owned by the
transformer: `sender_dependent_relayhost` holds the next hops of each
domain with a gateway, `sasl_passwd` its credentials (root only), and
`sender_dependent_default_transport` the route of each domain whose
gateway is shown a client certificate. That route goes through a
transport of its own, `gwc-<hash>`, one per host whose certificate is
shown.

## The client certificate

Some gateways recognize their senders by a TLS client certificate rather
than by IP address, and the server's addresses are shared: Microsoft 365's
inbound connector from an organization's own server is the common case. For
those, the account holder picks one of their own hosts with a certificate as
the gateway's **Client Certificate**, usually the domain's mail server, by
default `mail.<domain>`.

- **Only that gateway sees it.** The route is keyed on the envelope sender's
  domain, and its next hops are the account holder's gateway, so the
  certificate goes out only with that domain's mail and only to its
  gateway. Forwarded mail and bounces have the server's own envelope
  sender and never match.
- **Only over TLS.** The transport is at `encrypt`: a gateway that offers
  no TLS gets no mail, which waits in the queue, rather than mail sent in
  clear to a destination that would refuse it anyway.
- **Renewals need nothing.** The transformer installs a renewed
  certificate and reloads elpan-mail-out, which starts its `smtp`
  processes again with the new key.
- **No certificate, no route.** If a domain names a host the transformer
  has no certificates for, it refuses the domain, which keeps its last
  good route, rather than install a transport Postfix would defer the mail
  on. The refusal is on the **Configuration** screen.

The panel takes any of the account's hosts with a certificate, and shows
the account holder whether it is usable: issued by a certificate
authority, not expired, and covering the host's name. A temporary
self-signed one is taken too, so that the gateway can be set up while the
real certificate is being issued; Microsoft refuses mail sent with it
(`550 5.7.64 TenantAttribution`), and it bounces.

## Checking a domain's route

As root:

```
postconf -c /var/lib/elpan/mail-out/config -M | grep gwc-
postmap -q @example.com lmdb:/var/lib/elpan/mail-out/config/sender_dependent_default_transport
postmap -q @example.com lmdb:/var/lib/elpan/mail-out/config/sender_dependent_relayhost
```

The first lists the client certificate transports, the second the route of
a domain with a client certificate, the third the route of a domain with
a gateway. A message to a gateway that offers no TLS waits in the queue, and
**Mail** › **Outgoing Mail Queue** shows the TLS failure as the reason
([Outgoing Mail Queue](outgoing-mail-queue.md)). A refusal comes back to
the sender as a bounce: `550 5.7.64 TenantAttribution` from Microsoft is a
connector that doesn't match, or a certificate it doesn't accept.

---
title: Get mail delivered
description: "What to do on a new server before its accounts send mail: open port 25, send from the shared IP address group's address, set its reverse DNS, delegate the server hostname, check a message at an outside mailbox, and what to watch afterwards."
sidebar:
  order: 0.5
---

The panel signs every domain's mail and publishes its SPF, DKIM and DMARC
records. Four things it can't do for you, since they are at the machine's provider
(the company you rent it from) or the registrar, or decide which address the mail leaves from. Do them in
this order on a new server, then send a test message (step 5), before the
first account sends.

## 1. Port 25 is open

From the server, as root:

```
timeout 5 bash -c '</dev/tcp/gmail-smtp-in.l.google.com/25' && echo open || echo blocked
```

Run it as root: the firewall lets nobody but root and the mail system
connect out to port 25. Test before step 4, after which root connects only
from the address chosen there. When it is blocked, ask the provider to open
it. If it never will, send through [an egress
node](sending-from-another-address.md#an-egress-node); there is no setting
that sends the whole server's mail through an outside relay, only one per
mail domain, which the account holder sets
([Outgoing Gateways](outgoing-gateways.md)).

## 2. The server hostname is delegated

Every domain's SPF includes the server hostname's, and its DKIM records
point at names below it, so receivers must be able to look them up. From
another machine:

```
dig +short TXT srv1.kerinci-data.test
```

shows a record that starts with `v=spf1` and lists the server's shared
addresses. If it shows nothing, see [DNS for the server
hostname](../installation/before-you-install.md#dns-for-the-server-hostname).

## 3. The address has reverse DNS

Ask the provider, or set in its control panel, the PTR record of the shared
IP address group's address, IPv4 and IPv6. Point it at
`mail-out.<server hostname>`, a name the panel already publishes with that
address and an SPF record that allows it:

```
21.100.51.198.in-addr.arpa.  PTR  mail-out.srv1.kerinci-data.test.
```

## 4. Mail leaves from that address

By default mail leaves from the machine's own primary address, the one its
default route uses. The server's SPF lists only the shared IP address
groups' addresses. If the machine's own is one of them, as on a server with
one address, there is nothing to do. If it isn't, choose a group's address:

```
elpanctl server mail-egress local 198.51.100.21 2001:db8:1::21
elpanctl server mail-egress status
```

Give one IPv4 address, and one IPv6 if the group has it. The command checks
the reverse DNS, the SPF and the blocklists first, and says which record is
wrong when it refuses. `status` shows when mail leaves from the new address.
Its checks stay inside the server, so they don't prove step 1.

## 5. Send a message

Send one from a mailbox on the server to a mailbox elsewhere, and look at
the full headers there: SPF, DKIM and DMARC should all say `pass`. For a
domain whose DNS is somewhere else, the records are the account holder's to
copy ([DNS Records](../dns-and-addresses/dns-records.md)).

An address that has never sent mail has no reputation yet, and large
receivers may defer or file its first messages as spam even when
everything passes. Start with ordinary mail, not a newsletter.

## Afterwards

- **Something is stuck or refused**: the reason the receiver gave is on
  [Outgoing Mail Queue](outgoing-mail-queue.md) while the message waits and
  in the [Email Traffic Log](email-traffic-log.md) afterwards.
- **An account sends spam**: [Outgoing Mail
  Quarantine](outgoing-quarantine.md) holds an address's mail without
  losing it.
- **Complaints**: abuse reports for every domain are copied to you, once
  [System mail](system-mail.md) has an address to forward them to.
- **The address is listed**: [Sending mail from another
  address](sending-from-another-address.md).

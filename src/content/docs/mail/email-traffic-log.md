---
title: Email Traffic Log
description: The delivery record of every message the server handled, across all accounts. How to find one message from a queue ID or delivery ID, how the records reach the panel, and how long they are kept.
sidebar:
  order: 3
---

A structured record of every message the mail system handled, for the
whole server. Each account holder sees their own share of the same
records in their panel; this screen has all of them, with the account
behind each.

The record itself is explained in the
[account docs](docset:account/email/email-traffic-log):
what a row holds, the hops, the authentication results, the spam score.
What differs for you is finding a message across accounts, where the
records come from, and retention.

## The screen

**Mail** › **Email Traffic Log** lists the records newest first, with
the sender, the recipients, the time and the size. A record's page shows
everything the account holder's does, plus **Parties**: the accounts
involved in the delivery, linked to their pages.

**Filter** narrows the list:

| Filter | Takes |
| --- | --- |
| **Type** | One of the types below. |
| **From**, **To** | A time range. |
| **Account** | An account's username: everything it sent or received. |
| **Sender** | A sender address, or a domain (`@example.com`) for everyone on it. |
| **IP Address** | One address or a CIDR network, e.g. `192.168.1.0/24`. |

**Lookup** opens one record directly from its **Delivery ID or Queue ID**.

| Type | What it is |
| --- | --- |
| **Incoming email** | Mail from outside, received for a hosted address. |
| **Outgoing email** | Mail a mailbox or send-only address submitted for sending. |
| **Local forwarding** | A forwarder or a group passing mail on. |
| **Application-generated email** | Mail an account's programs sent through `sendmail`. |
| **Email that a mailbox started** | Mail the system generates for a mailbox. |
| **Mailing list post** | A post arriving at a mailing list, and the copies sent to its members. |
| **Mailing list administrative email** | A mailing list's own messages, e.g. a confirmation. |

## From the command line

`elpanctl` lists the same records with the same filters, for a script or a
spam run you follow from a terminal:

```
sudo elpanctl server email-traffic-log list --account=<username> --since='-2 hours'
sudo elpanctl server email-traffic-log list --type=sendmail --format=json
sudo elpanctl server email-traffic-log view <queue ID or delivery ID>
```

A list shows the newest 50 records that match. For the ones after them,
give `--cursor` the `next` of the `--format=json` reply. The messages still waiting are `elpanctl server outgoing-queue
list` ([Outgoing Mail Queue](./outgoing-mail-queue.md)).

## Trace one message

Every message has two identifiers:

- the **queue ID** the mail system logs for it, which also appears on the
  [Outgoing Mail Queue](./outgoing-mail-queue.md) while the message
  waits; a message's page there has **Open in the traffic log**;
- the **delivery ID**, the record's own UUID in the panel.

Paste either into **Lookup**. For a message an account holder asks about,
the account docs explain
[how to read the identifiers out of its headers](docset:account/email/tracing-a-message).

:::note[A queue ID isn't unique forever]
The mail system reuses queue IDs. **Lookup** opens the newest record
with that ID; an old mail log line can name an ID that now belongs to
another message.
:::

Two sections of a record tell you what happened after the server accepted
the message:

| Section | Source |
| --- | --- |
| **Delivery Attempts** | One row per recipient per attempt, from the outgoing mail system's log: deferred with the reason, sent, bounced, or expired, and how the connection to the receiving server was protected. |
| **Deferral** | The recipients still deferred right now, read from the mail queue when you open the page. Empty once the message has left the queue. |

For a complaint about a message read or changed on its way, the
encryption shown with each attempt is the evidence. Most mail shows
**Encrypted (TLS)**, since outgoing mail checks a certificate only where a
policy asks for it. **Encrypted, certificate verified** is the result of
such a policy: the destination's MTA-STS policy
([MTA-STS on outgoing mail](./outbound-mta-sts.md)) or an entry in a TLS
policy map of yours. **Encrypted, verified by DANE** appears only where a
policy of yours asks for DANE; the server doesn't use it by itself. An
attempt shows nothing when it reached no server, when it delivered to a
mailbox on this server, and when it was recorded before the server ran
Postfix 3.11: older attempts aren't filled in.

## Where the records come from

The mail system uploads one record per message once it has accepted the
message, and each delivery attempt as it logs it. An attempt can arrive
before its message's record, and the page shows both as soon as both are
there.

A record that the panel refused as unprocessable, or couldn't take while
it was unavailable, is kept by the uploader in its failed spool and isn't
in this log until it is replayed.

## Retention

Records, their delivery attempts and the rejected-mail records are kept
100 days and purged nightly; [Housekeeping](../operations/housekeeping.md)
lists the three commands and their schedules. To purge earlier by hand:

```
elpanctl housekeeping purge mail-delivery --before="-30 days"
```

:::note[What this log doesn't hold]
Mail the server refused before it was queued leaves no delivery record. A
script's message that the sender check or the spam filter refused is on
the account's **Sendmail Failures** page instead
([account docs](docset:account/email/sendmail-failures)).
:::

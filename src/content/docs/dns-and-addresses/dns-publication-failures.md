---
title: DNS Publication Failures
description: The DNS Publication Failures screen, the zones that are behind without a recorded failure, the four kinds of backend failure and who sees each, the common causes, and dns error-log notify and dns error-log prune.
sidebar:
  order: 4
---

**DNS Publication Failures**, in the admin app's **DNS** menu, answers
one question: is DNS healthy on this server? A row means the panel holds
records that the name servers are not serving. An empty **Failures** tab
says **Every zone on this server is published.**

Publication runs in the background workers, so a failure there surfaces
nowhere else by itself. This is also the only place where a whole-server
failure reads as one problem: a rotated API key is a row per zone, and a
list ordered by last occurrence puts them together, where each zone's own
page would tell a different account holder the same thing.

## Zones Behind

The **Zones behind** tab, with their number on it while there are any,
lists zones that hold changes the name servers were never given, and for
which nothing failed anywhere the panel could record it: the zone, how many
record sets are waiting, and the oldest change. A zone is listed once a record set has been pending for
five minutes.

This is what it looks like when the panel's workers are stopped, when they
still run the code from before an upgrade, or when a change was lost before
it was queued for publication: the failure happens before anything can be
logged, and every zone quietly falls
behind. Check that the panel's workers (`elpan-panel-worker@*` and
`elpan-panel-async@*`) are running. Once they are, the five-minute pass
(`dns publish-pending`) catches up by itself, or `dns republish` converges
everything at once.

A zone on the **Manual update** backend is never listed here: its
outstanding rows are its owner's to-do list, not a fault, and they would
sit on this page for ever. The owner sees them on their own zone page, in
the vocabulary that fits ([DNS backends](dns-backends.md#manual-update)).

## The failures

Each row is one problem between the panel and a backend, for as long as it
is one:

| Column | What it holds |
| --- | --- |
| **Zone** | Linked to the zone's service. **Deleted** when the panel no longer has the zone and the backend is still serving it (a failed teardown). |
| **Kind** | Whose problem it is (below). |
| **Operation** | **Publishing records**, **Applying zone settings**, **Republishing the zone**, **Removing the zone** or **Reading zone state**. |
| **Record** | The record set the failure was about, as `name type`. Empty when the operation was about the whole zone, or a batch covered several names. |
| **Backend** | The backend's identifier: `builtin` on an ordinary install, else `powerdns`, `cloudflare`, `desec`. |
| **Message** | The backend's own words, with any secret the configuration held redacted, and the exception class under it. A `TypeError` about a constructor argument means a worker still runs the code from before an upgrade: restart the workers. |
| **Since**, **Occurrences** | A row coalesces every repetition of one problem, so "since 14:02, 340 times" is one row. That is also what tells a flapping backend from a permanently refused value. |

A later success closes only the rows about what it published:
publishing `www` says nothing about a LOC record at `hq` that has been
refused for a week. Resolved rows leave the page and are kept 30 days; an
open one stays however old, because a record refused six weeks ago is
still refused. A zone holds at most 100 open problems; past that it has
one problem, its backend.

### The four kinds

| Kind | Meaning | Retried | Who acts |
| --- | --- | --- | --- |
| **Backend unavailable** | The backend is down, slow, restarting, or answered 5xx. Also everything a driver did not classify. | Yes; usually the retry works. | You, when it lasts. |
| **Rejected by the DNS server** | The backend refused this value and will refuse it again. | No. The row is the durable record; `dns republish` is the repair once the value changes. | The account holder, who typed the value. |
| **Backend credentials refused** | The key or token in the zone's backend configuration is not the backend's. | Yes: the next delivery opens a connection with whatever credential is on disk by then. | You for the built-in backend; the account holder for a hosted one. |
| **Backend misconfigured** | The install has no usable default backend at all. Every zone has it. | Yes, except where the server [has no DNS service](server-without-dns.md). | You. |

### What the account holder sees

Only a refusal shows the account holder the backend's message, on the
record it is about and in the zone's **Publication Issues** tab. For every
other kind their page says **Publication is delayed. The server operator
has been notified.**; the endpoints and exception classes are yours alone.

A refusal that has stood for an hour is also mailed to the account holder,
once per problem, by an hourly pass; a new problem is a new row and gets
its own notice. The same pass emits a `dns.publication_failed` event for
the server's [Webhooks](../integrations/webhooks.md).

```
elpanctl dns error-log notify
```

runs that pass now. It sends real mail.

## Common causes

| You see | Likely cause | What to do |
| --- | --- | --- |
| **Backend unavailable**, `builtin`, a burst of occurrences | The name server (the `elpan-dns` container) is down or restarting. For about six seconds after its API key is rewritten it refuses the new key too. | Check that the name server is running; the deliveries are retried and the next one lands. |
| **Backend unavailable**, `builtin`, on a server in a [DNS cluster](docset:fleet/dns-cluster/) | The cluster's primary is down or can't be reached. The domains go on resolving. | [Bring the primary back](docset:fleet/dns-cluster/when-something-fails#the-primary-is-down); the changes are published by themselves. |
| **Rejected by the DNS server**, `builtin`, the whole zone, in a DNS cluster | Another server of the cluster has the zone, or one above or below it. | After a domain move, [release it on the old server](docset:fleet/dns-cluster/move-a-servers-zones#a-zone-that-wasnt-released) with the command in the message. Otherwise [decide whose it is](docset:fleet/dns-cluster/move-a-servers-zones#zones-the-cluster-refuses). Then `dns republish <zone>`. The account holder can't. |
| **Backend misconfigured**, `builtin`, "This server has no DNS service" | `elpan-dns` was removed from the server while zones were on Built-in. Nothing answers for them. | [Install it again, or have the zones moved](server-without-dns.md#remove-it). These deliveries aren't retried; once it is back, every zone is published by itself. |
| **Backend credentials refused**, `builtin` | In a DNS cluster, its administrator removed this server or made it a new key. Otherwise the PowerDNS API key was rotated under long-running workers. | In a cluster, ask its administrator. Otherwise nothing: the retry that follows opens its connection with the fresh key. |
| **Backend credentials refused**, `cloudflare` or `desec` | The account holder's API token was revoked or changed at the provider. | They re-enter it on the zone's **Backend** card; the panel verifies it against the provider before storing it. |
| **Rejected by the DNS server**, one record | A value the panel accepted and the backend renders differently or does not take. The message quotes the format it wanted. | Fix or remove the record, then `dns republish <zone>`. |
| **Zones Behind** growing across every zone, no failures | The workers are stopped, or still run the code from before an upgrade. | Restart `elpan-panel-worker@*` and `elpan-panel-async@*`, then `dns republish`. |

## Housekeeping

```
elpanctl dns error-log prune
```

Drops resolved rows older than 30 days and trims any zone holding more than
100 open ones. A nightly task runs the same prune.

:::tip[Where to look next]
A record that looks wrong while nothing is waiting and nothing has failed
means the panel believes it has published. `dns inspect <zone> <name>
<type>` reads both sides and says whether they agree; see [How DNS
publication works](how-dns-publication-works.md#the-commands).
:::

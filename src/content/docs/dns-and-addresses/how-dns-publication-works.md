---
title: How DNS publication works
description: "The server's own name servers, how a change travels from a service to the name servers in the background, DNSSEC and the zone's SOA, the self-repair that runs on timers, and dns publish-pending, dns republish and dns inspect."
sidebar:
  order: 2
---

The server is an authoritative DNS server. Every zone on it is published to
its own name servers, in the background, a few seconds after each change.
The panel holds what a zone *should* say, the name servers hold what it
*does* say, and the gap between the two is where DNS problems live.

In a [DNS cluster](docset:fleet/dns-cluster/), "its own name servers" are the
cluster's: the panel publishes to the cluster's primary, and the secondaries
on other machines answer. Everything else on this page is the same there.

This page describes a server with a DNS service. One can also run [without its
own](server-without-dns.md), with its zones at DNS providers.

## The server's name servers

The `elpan-dns` package runs PowerDNS in a container. The panel knows it as
two **DNS Server** services on the server's own hosts, `dns1.<server
hostname>` and `dns2.<server hostname>`. Both are this one machine, unless
the server is in a [DNS cluster](docset:fleet/dns-cluster/). Every zone on the built-in
backend publishes those two as its NS records. The account holder gives the
same two names to their registrar; the **Delegation** tab in their
[DNS Records](docset:account/domains-and-services/dns-records#delegation)
lists them, with the glue and DS records the parent zone needs.

A zone of a hosting provider's account publishes the provider's own
nameservers instead, once it has two in use: other names for the same name server
([White label](../providers/white-label.md#private-nameservers)).

A zone can be served elsewhere instead ([DNS backends](dns-backends.md));
everything below applies to all of them.

## From a service to the name servers

Most records are not typed by anyone: a Website service publishes its A and
AAAA records, a Mail service its MX, SPF, DKIM and DMARC, the zone its NS
set. [DNS is managed for you](docset:account/getting-started/dns-is-managed-for-you)
is the account holder's view of that. A change travels in four steps:

```mermaid
flowchart TD
    A["A service changes, or a record is added"] --> B["Record rows<br/>one per statement, with who made it"]
    B --> C["Compiled per name into record sets<br/>SPF merged, one DMARC, expired dropped, TTLs collapsed"]
    C --> D["Raw record sets stored<br/>with a signature of their content"]
    D --> E["A worker delivers each changed record set to the zone's backend"]
    E --> F["The published signature is stamped back on the row"]
```

1. **Records.** A service regenerates its records when it changes, and the
   account holder adds their own. Each record is one statement, kept with
   who made it.
2. **Compilation.** Everything at one owner name, whoever wrote it, is
   compiled into record sets: expired records drop out, several SPF records
   become the one a name may publish, one DMARC is selected, TTLs collapse
   to the smallest, and the records a terminated account's holder added are
   marked as suspended, which stops them.
3. **The raw layer.** The compiled record sets are stored with a signature
   of their content. This is the publication queue: a row whose signature
   differs from the one it was last published with is, by definition, not
   published yet.
4. **Delivery.** A worker locks the zone, reads what the backend holds, and
   writes only what differs, then stamps the published signature back. A
   record set the backend already agrees with is never rewritten, so a
   converged zone is never re-signed and never costs a hosted backend its
   write quota.

Compilation and delivery run in the background workers, so the request
that changed a record returns at once and the name servers follow within
seconds.

## What a record set's state means

The account holder sees a badge on a record only when there is something to
say. The states, for a zone the panel publishes:

| State | Meaning |
| --- | --- |
| **Published** | The backend has exactly what the row holds. |
| **Publishing** | Changed within the last five minutes and not delivered yet. Normal. |
| **Not published** | Pending for more than five minutes. The state that means something is wrong: a lost trigger, a stopped worker or a refused value. |
| **Never published** | Written and never published, with no useful "since". |
| **Not supported** | The zone's backend cannot store this record type. Not a fault; the record is kept and published if the zone moves to a backend that takes the type. |

Every record of a zone on Built-in reads **No DNS service** while the server
[has none](server-without-dns.md#remove-it).

A zone on the **Manual update** backend, where a person makes the name
servers agree, has states of its own
([DNS backends](dns-backends.md#manual-update)).
[DNS Publication Failures](dns-publication-failures.md) is where the whole
server's **Not published** rows and the backends' refusals are listed.

## DNSSEC

Every zone is signed by default (**DNSSEC Status** on, denial of existence
**NSEC**; NSEC3 is the alternative). The name server signs; the panel
controls the setting and reads the DS records back from it after each zone
change, since a zone that has just been told to sign has no DS records until
it is signed.

The DS records are the one piece of DNSSEC state that has to leave the
server: the account holder gives them to their registrar, and the
Delegation tab reports whether the parent zone carries them.

### The signing algorithm

A zone the server's own name servers sign is signed with ECDSA P-384,
algorithm 14. A zone at Cloudflare, deSEC or another PowerDNS is signed by
that provider, which chooses its algorithm.

## The SOA

The panel owns the zone's SOA *policy*; the name server owns the serial.

| Field | Value |
| --- | --- |
| MNAME | The first of the zone's own nameservers: on this server's name servers, the first **DNS Server** host or the first of the hosting provider's own nameservers; on another PowerDNS, the first of the nameservers given for it. |
| RNAME | `hostmaster.<zone>` |
| Minimum (negative caching) | 300 s, so that a name queried a moment before it is published, such as an ACME challenge, is not denied for hours. |
| SOA TTL | 1800 s |
| NS TTL | 21600 s |
| Refresh, retry, expire | 86400, 7200, 3600000; they matter only to a zone-transfer secondary, which is opt-in per zone. |

## What repairs itself

Timers in the workers close the gaps the event path cannot see:

| Every | What | Command for the same pass |
| --- | --- | --- |
| 5 minutes | Offers every outstanding record set to its backend again: up to 50 zones and 200 record sets per zone in a pass, zones the panel publishes first, nothing changed less than two minutes ago. On a manual zone, checks whether the person has entered it. | `dns publish-pending` |
| Hour (a slice; every zone once a day) | Recompiles a rotation of zones from their records, catching a compilation whose message was lost. | |
| Minute | Removes expired temporary records ([DNS Records](dns-records.md#temporary-records)). | `dns purge-expired-records` |
| 5 minutes | Resolves SPF records that need flattening and refreshes the flattened ones. | `dns spf-refresh` |
| Hour (a slice; every zone once a day) | Asks the parent zone what it carries for the zone. | |

`dns republish` is deliberately **not** on a timer: a converger that quietly
repaired everything every hour would hide the signal that the normal path
is broken.

## The commands

```
elpanctl dns publish-pending
```

The five-minute pass, by hand. Bounded, so run it again for more, or use
`dns republish` for a whole zone. It runs in the background workers as a
task, which `elpanctl` follows to its end (`--no-wait` returns at once); so
does `dns republish`.

```
elpanctl dns republish
elpanctl dns republish <zone>
elpanctl dns republish <zone> --dry-run
elpanctl dns republish <zone> --verify
elpanctl dns republish --remove-unknown
```

Recompiles the raw layer of one zone or every zone from its records, hands
each zone to its backend to be swept, and converges the zone-level settings
(signing, denial of existence, transfer ACL, SOA policy). A zone that is
already correct is left untouched. Run it after a deployment that rebuilds
the raw layer, after the workers were stale, or when a zone is suspected
out of step. The task logs a line for each zone that changed, and its
result counts the zones and lists the changes; with `--dry-run`, what would
change. A second run must report no changes; anything it keeps reporting is
real drift. It is safe on terminated accounts, since the raw
layer carries which of their records are stopped.

Ordinarily the comparison is through a marker the panel stamps into each
record set at the backend (for PowerDNS, the record set's comment), which
is blind to one thing: a record set somebody edited at the name server
behind the panel's back. `--verify` compares the records themselves and
repairs what it finds, at no more cost than an ordinary run.

A run over all zones also names the zones that the built-in name servers have
and the panel does not. They are left after the name servers were restored from
a backup older than a domain's removal, or somebody made them by hand, so they
stay unless you add `--remove-unknown`.

```
elpanctl dns inspect <zone> <name> <type>
elpanctl dns inspect <zone> @ TXT
elpanctl dns inspect <zone> <name> <type> --mirror
```

One record set from both sides: what the records compile to, what the panel
holds, when it last changed and published it, what the name servers hold
and when they last took it, the marker, and a verdict: `converged`,
`pending` (the next publication writes to the name servers),
`edited-outside` or `never-compiled`, with a sentence saying what to do.
Use it when a record looks wrong and nothing is waiting in the publication
queue: that means the panel believes it has published, and this is the only
tool that asks the name servers. Records with no raw record set beneath
them are `never-compiled`, because nothing in the pipeline is waiting for
them; `dns republish <zone>` compiles them. A record set the name servers
hold differently under the panel's marker is `edited-outside`: `dns
republish <zone> --verify` puts it back. In a DNS cluster it asks the
primary, so ask the secondaries yourself with `dig` when a record is right
there and wrong on the internet. `--mirror` asks this
server's own name servers about a zone that is served elsewhere
([DNS backends](dns-backends.md#the-mirror)).

Zones that fall behind without any failure being recorded, as they do when
the workers are stopped, are listed under **Zones Behind** on
[DNS Publication Failures](dns-publication-failures.md#zones-behind).

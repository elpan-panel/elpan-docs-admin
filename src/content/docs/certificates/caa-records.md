---
title: CAA records
description: "The CAA record every zone publishes for the certificate authority the server orders from. Where the authority's name comes from, an authority with none, changing the active ACME account, the zones that existed before, and the dns caa check and dns resync-caa-records commands."
sidebar:
  order: 2.5
---

Every zone the server hosts publishes a CAA record that allows the
certificate authority the server orders its certificates from, and through
it no other public authority:

```
tambora-supply.test.  CAA  0 issue "letsencrypt.org"
```

The account holder sees it as the first entry of the zone's list of
allowed authorities, adds authorities of their own beside it, and can
switch it off per zone; the account docs'
[Allowed certificate authorities](docset:account/domains-and-services/allowed-certificate-authorities)
covers that side. In the admin app it's the same pages, [acting in the
account](../accounts/acting-in-an-account.md). This page is the server's
side: where the name comes from, and what to do when it changes or a zone
needs more than one authority.

## Where the name comes from

An ACME certificate authority names itself for CAA in its directory, the
`meta.caaIdentities` list (Let's Encrypt lists `letsencrypt.org`). The
panel reads it from the directory of each of the server's [ACME client
accounts](acme-client-accounts.md), keeps the first name, and every zone
publishes the name of the **active** account. You type nothing.

The directory is read:

- when an ACME client account is created or edited, in the admin app or
  with `elpanctl certificate acme create`;
- by `elpan-maint server refresh`;
- once a day by the panel's worker.

An account's page shows the name as **CAA name**, and when it was read as
**CAA name read**. A read that fails (the CA is down, the directory doesn't
answer) leaves the stored name as it is, so an outage at the CA doesn't
take the record out of every zone. Editing the account and saving it
unchanged reads the directory again at once.

### An authority with no name

A CA whose directory lists no name, typically a private CA such as an
out-of-the-box step-ca, gets no record: **CAA name** says the authority
names none, and the zones publish no CAA record of the panel's. Such a CA
doesn't check CAA, and a name made up for it would only forbid every
public CA. The account holders' own CAA records are published as usual.

## Changing the authority

**Set as active** on another ACME client account changes the name every
zone publishes, when the new CA's name is a different one (two accounts at
Let's Encrypt change nothing). A CA that renames itself in its directory
does the same at the next daily read. Either way a background task brings
every zone's record to the new name on its own: `dns-caa-records-resync`
in `elpanctl task list`.

:::note[The first half hour after a change]
The record's TTL is 30 minutes. Until a resolver's cached answer expires,
the new CA can still read the old name and refuse an order: the host
records `caa_refused` (`host view <hostname>`), and the order is held and
retried like any refused one ([Renewal](./index.md#renewal)).
:::

The record follows the active account only, never the accounts held by
account holders
([Accounts owned by account holders](acme-client-accounts.md#accounts-owned-by-account-holders)).

## Zones that existed before

Zones created before the server published CAA records publish the record
too, with the switch on. Those zones used to allow every authority and now
allow one, so run the check below over the whole server.

## What the record can break

A name in the zone that another service serves gets its certificate from
that service's authority, and the zone's record decides for it too. A
subdomain pointed at a CDN or a store platform by CNAME can't carry a CAA
record of its own (DNS allows nothing beside a CNAME), so the lookup climbs
to the zone's own name and finds the server's authority only. The other
service's certificate keeps working until its next renewal, which its
authority refuses, weeks after the record appeared. The zone needs one more
`issue` record, for that authority; the account docs tell the holder how
to add one.

A zone on the **Manual update** backend publishes what its holder copies;
the panel's record is in the list they copy from. On the **Cloudflare**
backend, Cloudflare documents that it adds the CAA records of its own
authorities to a zone that publishes any, so proxied names keep their
Cloudflare certificates.

### `dns caa check`

```
elpanctl dns caa check <zone>...
elpanctl dns caa check --account=<account>
elpanctl dns caa check --all
elpanctl dns caa check --all --add
```

For each zone it compares the authorities the zone's CAA records allow,
name by name, with the authorities seen issuing for its names:

- **Names served elsewhere.** Every name with an A, AAAA or CNAME record
  the holder added, and no service of the panel's on it, gets a TLS
  handshake on port 443 from this server, with the name as SNI and a
  timeout of a few seconds; nothing is sent after the handshake. The
  issuer is read from the certificate the name serves. Addresses in
  private and other special ranges are skipped, and at most 200 names a
  zone are looked at.
- **Certificates the holder uploaded**: their own certificates in the
  panel (not self-signed, not expired), for the names in the zone.

The issuer is matched to its authority's CAA domain through the same list
of authorities the account holder picks from. An issuer the list doesn't
know is reported as written in the certificate, for you to look up.

It runs as a [background task](../getting-started/elpanctl.md#long-jobs);
its log has a line for each name that isn't allowed, and its result lists
every name, the authority seen, its CAA name and whether the zone allows
it. Without `--add` it changes nothing.

`--add` writes each missing authority whose CAA name is known as the
holder's own `issue` record at the zone's own name, with a note saying the
check added it. The holder sees it in their list like any other and can
remove it. A name decided by the holder's CAA records further down the
zone is reported, not changed: their records there are theirs to extend.

:::note[What the check can't see]
A service that hasn't fetched its certificate yet, one that serves on
another port, and a certificate used somewhere that doesn't answer from
this server. Nothing schedules the check: run it after the upgrade, and
whenever a holder reports a refusal elsewhere.
:::

### `dns resync-caa-records`

```
elpanctl dns resync-caa-records --dry-run
elpanctl dns resync-caa-records
```

Brings the panel's CAA records of every zone in line with the active CA's
name and each zone's switch, in a background task: the task a change of
the name queues by itself, run by hand. Only a zone that differs is
touched; the result lists each zone and the records added or removed, and
`--dry-run` lists them and changes nothing. Nothing runs it on a timer: it
is a repair, for after a fault.

## A refusal because of CAA

An order an authority refuses because of a name's CAA records is recorded
as `caa_refused`, not as a plain refusal, and the holder's certificate page
says that the CAA records are the cause. It's held and retried like any
refused order. On a holder's zone it is almost always their own list, with
the switch off; on a domain whose DNS is elsewhere, the records there.

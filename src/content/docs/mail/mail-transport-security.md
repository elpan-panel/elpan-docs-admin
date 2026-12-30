---
title: Mail Transport Security
description: "MTA-STS and TLS reporting for the server's mail domains, which the panel runs, MTA-STS on by default. The one per-domain setting and what is served, when a domain publishes a policy, turning it off, the pace of the rollout, the admin view with each domain's TLS reports, the dynamic host rule, and the service mail mta-sts commands."
sidebar:
  order: 7
---

Every mail domain on the server asks senders for an encrypted, verified
connection (MTA-STS) and for reports on it (TLS-RPT), as it publishes SPF
and DMARC. MTA-STS is one setting per domain, on or off, on by default;
the account holder sets it beside SPF, DKIM and DMARC on the mail
service's **Sender Verification** tab, and you set the same setting here
or with `elpanctl`. TLS reporting has no setting, and its reports are
yours: the account holder doesn't see them. The
[account docs](docset:account/email/sender-verification#mta-sts)
explain MTA-STS from the holder's side.

Honouring *other* domains' policies when this server sends is a separate
piece, [MTA-STS on outgoing mail](outbound-mta-sts.md).

## The setting and what is served

The setting is **On** (`enforce`) or **Off** (`off`), and nothing refuses
either. What the domain serves follows it, and the panel alone moves it:

| Served | Published |
| --- | --- |
| **Off** | No policy. |
| **Enforced** | The policy with `mode: enforce`, the `_mta-sts` TXT record, the name `mta-sts.<domain>`. |
| **Turned off** | The same, with `mode: none`. |

The `_smtp._tls` record, which asks senders for reports, is published
wherever the domain can have a policy, MTA-STS on or off.

### When a domain publishes a policy

A domain that is on serves **Enforced** when all of these hold:

- its mail comes to this server: no third-party incoming mail gateway;
- the panel writes its DNS: its zone's backend is not
  [Manual update](../dns-and-addresses/dns-backends.md#manual-update),
  since the TXT record's id changes with every policy change and a zone
  kept by hand could not follow;
- `mta-sts.<domain>` is not a [dynamic host](#a-dynamic-host-on-the-policy-name);
- the certificates the panel has installed for the MX host and for the
  policy host are issued, not self-signed, not expired, and cover the MX
  host (by default `mail.<domain>`) and `mta-sts.<domain>`, wildcards
  included.

The panel reads all of it from its own records; it runs no network check
before publishing. The policy host exists as soon as the domain is on and
can have a policy, so its certificate can be had before anything is
published. Until then, the domain serves **Off**, and its status says what
it waits for.

:::caution[A published policy stays as set]
Once a domain enforces, the panel doesn't weaken the policy when a
certificate goes bad later. A sender that honours it can't verify the MX
and keeps the mail, retrying, until the certificate is fixed. Nothing tells
the account holder or you yet: keep an eye on [Certificates](../certificates/index.md).
:::

### Turning off

A domain that published a policy is turned off by the setting, by a
gateway taking its MX, or by a zone the panel stops writing. It then
serves `mode: none` with a new id at once, and keeps serving it, with the
TXT record and the name, for as long as that lasts: a sender holding the
enforced policy learns that there is none any more before it refuses a
gateway or a changed MX. There is no deadline after which it is withdrawn.
When the cause goes (the setting is on again, the gateway is removed), the
domain is enforced again once covered. A domain that never published a
policy just stays **Off**.

Removing the mail service removes its policy, its records and the name
with it.

### The pace

The panel takes one step per domain a minute after a change: of the
setting, of the domain's certificates (the edge serves a new certificate
within the minute after it is installed), or of the zone's DNS backend. A
sweep every 15 minutes takes every step still due.

The sweep starts at most 100 domains a run and takes at most 500 steps,
about 400 new domains an hour, so a server with 10,000 mail domains gets
there in a day. Certificates follow at their own pace: a name the domain's
wildcard certificate already covers needs no order, and an order goes to
the CA at most once every 36 seconds, Let's Encrypt's own rate.

## The admin view

**Mail** › **Mail Transport Security** lists every mail domain by the
mode it serves, with its setting and **Turn MTA-STS on** or **Turn MTA-STS
off**, which set the setting as the account holder could. A note under the
served mode says why while it differs from the setting.

A domain's page has its MTA-STS, the switch, the report address and the
reports of the last 30 days summed, and its **TLS Reports** tab the
reports themselves, one row per sender and day. A certificate name
mismatch that a sender reports on the domain's own `mail.<domain>` is
named as such on the page: see
[When an account holder calls](#when-an-account-holder-calls).

## How the policy is served

- `mta-sts.<domain>` is a host of its own, a secondary host of the mail
  domain, with its own server block and its own certificate and the
  account's addresses (A and AAAA, no HTTPS record). **Hosts** lists it as
  "MTA-STS policy of `<domain>`". The domain's wildcard certificate usually
  covers it already, so it needs no order of its own; the domain's host
  doesn't have to name it, so a certificate imported for the domain alone is
  served there. A website of its own on `mta-sts.<domain>` takes the
  addresses over and serves the policy too. While a domain that never
  published a policy is off, or can't have one, and no website has the
  name, there is no such host: `certificate apply mta-sts.<domain>` lists
  the name under `notFound`, and fails when it is the only name given.
- The web server passes `/.well-known/mta-sts.txt`, in every virtual host
  and default host, to the panel. The panel answers the domain's policy as `text/plain`, or 404
  for a domain that publishes none.
- The policy's `mx` lines are the domain's MX records, by default
  `mail.<domain>`, and its `max_age` is a week for every domain. The TXT
  record is `v=STSv1; id=<YmdHis>`, and the id changes when the policy does,
  and only then.

:::note[A suspended account keeps its policy]
The policy endpoint comes before a suspended site's 503, and the panel
doesn't look at the account's state. The policy is still true, the MX
still answers, and withdrawing it would leave senders enforcing a policy
they can no longer refresh.
:::

## A dynamic host on the policy name

Senders fetch the policy from this server at `mta-sts.<domain>`, so a
[dynamic host](../dns-and-addresses/dynamic-hosts.md) there, which
publishes a device's address, is refused while the domain has a mail
service, MTA-STS on or off. One made before the mail service, or before
this rule, is kept: the domain then serves no policy, and its status names
the dynamic host, until it is removed. The setting itself is never
refused.

## When an account holder calls

"Mail from X doesn't arrive." Look at the domain's TLS reports first. A
certificate name mismatch on `mail.<domain>` comes from a sender that
sends no SNI and is shown the certificate of `mail.<server hostname>`
instead of the domain's; the page says so and names the senders. A sender
that enforces MTA-STS is required to send SNI, so this is rare; if such a
sender does refuse the mail, turning MTA-STS off for the domain lets it
deliver, here with **Turn MTA-STS off** or with:

```
elpanctl service mail mta-sts mode <domain> off
```

The policy says `mode: none` with a new id at once. A sender that looks
the TXT record up again sees it within the record's TTL; one that waits
for its cached copy to expire, within a week.

`elpanctl service mail mta-sts status <domain>` shows what the domain
serves and what it waits for. The server's side, the certificate the
incoming mail server shows a sender without SNI, is checked by
`elpanctl mail tls status` ([MTA-STS on outgoing mail](outbound-mta-sts.md#see-what-outgoing-mail-requires)).

## Where the reports go

One address takes the reports of every domain:
`tlsrpt@bounces.<server hostname>`, on the bounce host, beside the
forwarder bounces. The incoming mail server pipes each message (at most
10 MB) to the panel, which reads the report and keeps, per domain, one
row per day and reporting organisation, with the session counts and the
failures by type and MX. Nothing the panel does depends on a report.

The address takes mail from anyone, so the panel accepts and drops,
without an error, a message that is not a report, a report about a domain
that is not on this server, a report whose period starts more than 31
days back or more than a day ahead, a second copy of a report, and the
101st organisation for a domain's day.

The rows are deleted 90 days after the day they cover, by a daily task
(see [Housekeeping](../operations/housekeeping.md)). Deleting a mail
service deletes its rows.

## Commands

| Command | Does |
| --- | --- |
| `service mail mta-sts status <domain>` | The setting and the served mode (`mode`, `servedMode`), the `status`, whether its mail and DNS are this server's, the names still without a certificate, the `policyId`, `maxAge`, the `policyHost` and the certificates it serves (`policyHostCertificates`: names, issuer, end of validity), the `mxTargets`, and the TXT `record` and `policy` served (`policyError` when one cannot be). |
| `service mail mta-sts mode <domain> enforce\|off` | Sets the setting; the served mode follows. Answers the status. |
| `service mail mta-sts sweep` | Takes the publication steps due, as the schedule does, as a task: its result counts those `stepped`. |

---
title: MTA-STS on outgoing mail
description: "The server honours other domains' MTA-STS policies when it sends mail, through the resolver elpan-mail-sts. What it requires of a destination, the order of the lookups, why mail still flows when the resolver is down, and the mail tls probe and mail tls status commands."
sidebar:
  order: 8
---

When this server sends mail to a domain that enforces an MTA-STS policy,
it connects only to the MX hosts the policy names, and the mail leaves
only over TLS with a certificate verified for that host. Everywhere else,
outgoing mail uses opportunistic TLS as before: encrypted when the
receiving server offers it, delivered anyway when it doesn't.

The outgoing mail server (Postfix) can't fetch an HTTPS policy itself. A
resolver does it for it: **elpan-mail-sts**, which runs
[postfix-mta-sts-resolver](https://github.com/Snawoot/postfix-mta-sts-resolver)
as `elpan-mail-sts.service`, on every server. The other direction, the policies of the server's own
domains, is [Mail Transport Security](mail-transport-security.md).

## What the resolver answers

For each destination domain, the outgoing mail server asks the resolver,
which only it and root can reach. The resolver looks up
`_mta-sts.<domain>`, fetches and caches the policy, and answers:

| The destination's policy | What outgoing mail requires |
| --- | --- |
| `mode: enforce` | Only the MX hosts that match the policy's `mx` lines are tried, each over TLS with SNI and a certificate valid for its own name. An MX host that DNS lists and the policy doesn't is skipped, with a `does not match STS MX pattern` warning in the mail log that names the host and the domain. A delivery that can't meet the policy, or that has no MX host the policy names, is deferred, and in the end returned to its sender. |
| `mode: testing`, `mode: none`, no policy | Nothing more than usual. The resolver answers "not found". |
| Can't be fetched, nothing cached | Nothing more than usual. An unreachable policy host never holds up mail. |

The resolver caches policies in `/var/lib/elpan/mail-sts/cache.db` for
their `max_age` and refreshes them ahead of time. Its configuration is
`/etc/elpan/mail-sts/mta-sts-daemon.yml`, a configuration file the package
doesn't overwrite.

## The order of the lookups

The outgoing mail server asks its own TLS policy map first and the
resolver second, and takes the first answer:

```
smtp_tls_policy_maps = $elpan_smtp_tls_policy_maps, $elpan_mta_sts_policy_maps
```

So an entry for a destination in a map asked before the resolver wins over
the destination's published policy. The panel's own map has no entries
today; a map of yours goes in a drop-in in `/etc/elpan/mail-out/main.cf.d/`
(see [Configuration drop-ins](../operations/configuration-drop-ins.md)),
ahead of the resolver in `smtp_tls_policy_maps`. That is the way to exempt
a destination whose policy is broken, or to set the level for an outgoing
gateway's next hop: Postfix looks a relay host up like a domain, and a
relay host whose name publishes a policy of its own is held to it.

## When the resolver is down, mail still flows

The outgoing mail server names the resolver in
`$elpan_mta_sts_policy_maps` only while it runs: it is reloaded with the
resolver when the resolver is ready, and without it when the resolver
stops, fails or is killed. Stopped, crashing, failing to start or not
installed, the resolver is simply not asked, and mail goes out without
MTA-STS.

:::note[Why the lookup isn't always there]
Postfix treats a policy table it can't query as an error and defers the
message (`4.7.5`, "TLS policy lookup error"). A lookup that always named
the resolver would hold up every outgoing message, to every destination,
while the resolver was down.
:::

:::note[What is not covered]
Messages in flight between a crash and the reload are deferred and
retried. A resolver that hangs while it still accepts connections isn't
detected: Postfix waits for the lookup to time out, then defers.
:::

To stop honouring MTA-STS on purpose:

```
systemctl disable --now elpan-mail-sts
```

The resolver logs to the journal (`journalctl -u elpan-mail-sts`), a
failed fetch as a warning with the domain. The manual page is
`elpan-mail-sts(8)`.

## See what outgoing mail requires

When an account holder says "mail to X stopped",

```
elpanctl mail tls probe <domain>
```

runs a task on the server that shows what outgoing mail would require for
that destination, in the order the outgoing mail server asks:

1. the panel's TLS policy map (your own maps in
   `/etc/elpan/mail-out/main.cf.d/` are not read here),
2. the resolver's answer,
3. the destination's own `_mta-sts` record and policy, fetched directly
   and not cached, so a policy in testing mode shows too,

and a summary, `requires`:

```
domain                 example.com
resolver.state         active
resolver.consulted     true
policyMap              -
resolverAnswer.raw     OK secure match=mail.example.com servername=hostname policy_type=sts policy_domain=example.com mx_host_pattern=mail.example.com { policy_string = mx: mail.example.com } { policy_string = version: STSv1 } { policy_string = mode: enforce } { policy_string = max_age: 604800 }
resolverAnswer.secure  true
resolverAnswer.match   mail.example.com
resolverError          -
record                 v=STSv1; id=20261211053227
policy.mode            enforce
policy.mx              mail.example.com
policy.maxAge          604800
policyError            -
requires               TLS with a verified certificate, to an MX matching mail.example.com (MTA-STS enforce). A delivery that cannot meet it is deferred.
```

`resolver.consulted` is whether the outgoing mail server names the
resolver; `resolverError` says why the resolver did not answer, and
`policyError` why the destination's policy could not be fetched or read.
`--format=json` gives the whole task, the result under `result`.

A probe asks the resolver as the outgoing mail server would, so it warms
the resolver's cache.

:::tip[Right after a destination changes its policy]
The resolver may answer from its cache, and it caches the `_mta-sts`
record for the record's TTL, so it can lag behind a change for a while,
as any sender does. The third section of the probe shows what the
destination publishes now. As root,
`/usr/lib/elpan/mail-sts/mta-sts-query <domain>` fetches a policy without
the cache, too.
:::

```
elpanctl mail tls status
```

checks the server's side now: the certificate the incoming mail server
shows a sender without SNI, and whether the resolver runs and outgoing
mail names it, each with `outcome` (`pass`, `warn` or `fail`) and `why`.
It stores nothing; nothing runs it on a schedule. Both commands are tasks,
since the checks can take most of a minute; both need a key that may write
when run with a profile.

---
title: "Relay to an account holder's own server"
description: "A domain's MX points at the server, but some of its addresses live on a mail server the account holder runs. The service mail relay commands that set up, inspect and repair that relay, and where the outside gateways in front of or behind a domain are set."
sidebar:
  order: 4
---

An account holder can keep a domain's MX here and still have some of its
mail delivered on to a server they run: an Exchange, a groupware
appliance, a departmental application. The server accepts the mail,
filters and logs it like any incoming mail, and passes it on from a
*relay spool* inside the account, either by connecting to the holder's
server (**push**) or by letting that server collect it over POP3
(**pull**).

The feature, its two kinds of relayed address, and the choices the account
holder makes are in the
[account docs](docset:account/email/relay-to-your-own-server).
They do the whole setup from their panel. You have the
`service mail relay` commands in addition: they set the same things, see
what the panel doesn't show, and `service mail relay resync` is the repair
that has no screen.

Every command takes the domain's mail service, by hostname or by ID:

```
elpanctl service mail relay status example.com
```

## Inspect

`service mail relay status` shows three things at once:

| Fields | What they show |
| --- | --- |
| The settings | `relaying`: `enabled`, `disabled`, or `draining` what was queued before it was turned off (since `drainingSince`); the `method`; for push the target (`host`, `port`), the encryption (`tls`) and the `saslUsername` (never the password), for pull the `collectionUsername` and the number of `credentials`; `maxAgeDays` (how long a message is retried) and `logRetentionDays`. |
| `spool.*` | Whether the drain has a target for the domain on disk (`configured`), how many messages wait (`queued`), how many were not relayed because of a spam score (`notRelayed`), how many the server gave up on (`failed`), and the oldest waiting message. A count the server could not read is `-`, never 0. |
| `drain.*` | For push: the last attempt, the last success, the number of consecutive failures, the next attempt, and the last error the holder's server gave; `-` when the drain has never reported for the domain. |

`note` says what is still missing for the relay to work: a pull domain
with no collection credential, or a target that has not reached the mail
system yet.

`service mail relay list` lists the spool's messages, oldest first (the
next to expire on top): `--folder=queue` (waiting, the default),
`--folder=notrelayed` (held back as spam) or `--folder=failed` (given up
on), at most `--limit=<n>` (50 unless given). The columns are `uid`,
`receivedAt`, `mode`, `sender`, `recipient`, `subject` and `size`.

`service mail relay log` is the relay log, newest first: every message
that reached a final state, with the holder's server's reply where there
was one. Narrow it with `--status=` (`relayed`, `collected`,
`not_relayed_spam`, `failed`, `expired`), `--mode=` (`both` for a
dual-delivery copy, `only` for a relay-only address), `--recipient=` and
`--sender=` (a substring, e.g. `@example.com`), and `--limit=` (50 unless
given). The columns are `receivedAt`, `status`, `mode`, `sender`,
`recipient`, `target`, `attempts` and `reply`.

Like every listing, `service mail relay list`, `log` and `credential list`
take `--format=tsv`, `jsonl` or `json`.

## Set up or change

```
elpanctl service mail relay edit example.com --enabled --method=push \
  --host=mail.example.com --port=25 --tls=encrypt \
  --sasl-username=<user> --sasl-password --max-age-days=5
elpanctl service mail relay edit example.com --method=pull
elpanctl service mail relay edit example.com --enabled=off
```

| Option | Meaning |
| --- | --- |
| `--enabled`, `--enabled=off` | Relaying on or off for the domain. Off deletes nothing: the relayed addresses, the dual-delivery settings and the spooled mail survive, and the spool keeps draining. |
| `--method=push` or `pull` | We connect to the holder's server, or their server collects over POP3. |
| `--host`, `--port` | Push only. Where we deliver; the port is usually 25. |
| `--tls=none`, `may`, `encrypt`, `verify` | Push only. No encryption; encrypt when offered (the panel's **Opportunistic**); always encrypt (**Necessary**); encrypt and check the certificate against the hostname (**Verified**). |
| `--sasl-username`, `--sasl-password` | Push only. Set both when the holder's server asks us to authenticate; an empty string clears, both halves together. `--sasl-password` without a value asks for it without echo (or reads it from standard input), so it stays out of the shell's history. |
| `--max-age-days=<1-30>` | How long a message is retried, or waits to be collected, before the server gives up on it and reports it. The default is 5. |

The settings are checked together before anything is saved (a SASL
password with `--tls=may` would go out unencrypted, `verify` needs a
hostname to check, a pull domain needs a way to collect); a refusal names
each problem and changes nothing. Give at least one option. The reply is
the relay as `status` shows it.

`service mail relay flush` tries the whole spool now, for a push domain:
the same as **Send now** in the account panel. It runs in a worker, which
writes the target first, starts the drain and follows its run for up to two
minutes; the result is the spool as the run left it (`queued`, `failed`,
`lastError`), `settled: false` when the drain had not reported by then (it
goes on).

:::caution[The common failure is at the holder's end]
A push target that refuses our address, or a collector whose credential
is held to addresses it no longer connects from, looks the same in the
spool: mail waits until it expires. **Drain** in
`service mail relay status` shows the last error for push; for pull, a
growing **Waiting** count with no **collected** rows in the log is the
sign.

Once mail of a domain has waited six hours and the holder's server has
done nothing in that time, the panel writes to the account's system
mailbox and to [yours](./system-mail.md), and repeats it once a day
until the server is back.
:::

### Collection credentials

A pull domain's server signs in with a *collection credential*: the
username is the same for every credential of the domain and names the
shared spool, and the password is shown once, at creation. The same
credential can also send through the server, as the domain's relayed
addresses only.

```
elpanctl service mail relay credential create example.com "<description>" \
  --allowed-ip=203.0.113.10 --allowed-ip=2001:db8::/64
elpanctl service mail relay credential list example.com
elpanctl service mail relay credential revoke example.com <credential-id>
```

`--allowed-ip` is repeatable and sets the credential's list. Without it,
the credential inherits the domain's own allowed-address policy; there is
no way to make a credential that works from nowhere. The description is
what the account holder sees in their panel. `create` answers the
credential's `id`, `username` (`_relay@<domain>`) and `password`, the
password this once, and a `note` when it does not work yet (relaying off,
or a push domain: only a pull domain's credentials sign in). `credential
list` shows `id`, `description`, `username` and `allowedAddresses`, never a
password. `revoke` asks first (`--yes` for a script); a revoked credential
stops at once.

## Repair

The relay is written to the mail system per address, from the panel's
own records, every time one of them changes. When a domain's relayed mail
behaves as though the panel and the mail system disagree, resync it:

```
elpanctl service mail relay resync example.com
elpanctl service mail relay resync --all
```

The signs: a dual-delivery mailbox whose copies never arrive, a relay-only
address that answers `550`, mail spooling for an address the holder has
already removed, or `service mail relay status` saying that the drain has
no target for the domain on disk. The resync runs in a worker and its log
names each domain written; whether the mail system applied it, or refused
part of it and why, is `elpan-maint intent status`. It is served to root
on the server only, not to an API key from another machine.

The rewrite is safe at any time and on a domain that is already correct:
it writes what the panel would have written anyway, removes only what the
records no longer relay, and never touches the spool. A domain with
relaying turned off is skipped by `--all`, so a sweep tears nothing down,
and refused by name.

## Where the spool lives

The spool is inside the account, so waiting mail counts against the
account's storage limit ([Limits](../accounts/limits.md)). A dual-delivery
copy is stored twice while it waits, once in the mailbox and once in the
spool, and a long `--max-age-days` lets a server that is down for long
fill the account's allowance.

## Outside gateways in front of or behind a domain

The opposite arrangement, an outside anti-spam appliance, compliance
filter or smarthost in a domain's path, is the *third-party mail gateway*:
an incoming gateway whose MX records replace ours and whose addresses are
the only ones we accept the domain's mail from, or an outgoing gateway we
deliver the domain's mail through. The account holder sets it on the
domain's **Mail** service, DNS included
([account docs](docset:account/email/third-party-mail-gateway)).
It has no `elpanctl` command.

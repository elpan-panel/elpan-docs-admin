---
title: Certificates
description: What the server gets TLS certificates for, how it issues and renews them, the Certificates screen, and the certificate commands for inspecting and repairing them.
sidebar:
  order: 0
---


Every hostname the server serves has a TLS certificate, and the panel gets
and renews all of them itself: for its own hosts, for every account's hosts,
and for the server's IP addresses. What an account holder sees of theirs is
in the
[account docs](docset:account/domains-and-services/certificates).

## What gets a certificate

- **The server's own hosts.** `server init` creates them under the server
  hostname: the hostname itself, `admin`, `control`, `accounts`, `mail`,
  `mail-out`, `bounces`, `phpmyadmin`, `adminer`, `dns1` and `dns2`. The
  server owns their certificates.
- **Every account host**: each hostname on **Hosts**
  ([Hosts and services](../dns-and-addresses/hosts-and-services.md)). The
  account owns the certificate. A host is served by its own account's
  certificates or the server's, never another account's, apart from a
  parent's wildcard covering a subaccount's delegated subdomain.
- **The server's IP addresses**, so that `https://<address>/` shows no
  warning. See [IP addresses](#ip-addresses).

A host gets two certificates, one RSA and one ECC, and a client negotiates
the one it supports. The files live under `/var/lib/elpan/pki/<hostname>/`,
root-owned, and every daemon that terminates TLS for the hostname reads them
from there: nginx, Dovecot, Postfix and ProFTPD. Mail and FTP on a hostname
use the same certificate as its website.

## How the panel issues

A new host is served at once with a certificate the panel already holds for
its domain, and otherwise with a self-signed placeholder while an order runs.
The order goes to the server's active ACME account
([ACME Client Accounts](acme-client-accounts.md)), Let's Encrypt on a
default install.

An automatic order asks for the domain and its wildcard together,
`example.com` and `*.example.com`, so every host under the domain shares one
certificate and a new subdomain needs no new order. The wildcard is
validated with a DNS record, which the panel can write only into a zone it
hosts for the same account, and not into one on [Manual
update](../dns-and-addresses/dns-backends.md#manual-update). Where it can't, the order falls back to the
host's exact name, validated over HTTP. This is the default;
`certificate provision auto --exact` orders each host's own name instead.

Each host orders and chooses for itself, a secondary host included: a
website's `www.<domain>` and a mail domain's `mta-sts.<domain>`,
`autoconfig.<domain>` and `autodiscover.<domain>`
([Hosts and services](../dns-and-addresses/hosts-and-services.md)) promote
to the domain's `{example.com, *.example.com}` like any other subdomain, so
they share its certificate with no order of their own; with exact coverage,
each orders its own name. A certificate imported for `example.com` and
`www.example.com` serves those two, chosen on validation level, then owner,
then remaining validity, and `mta-sts.example.com` keeps the one that names
it.

:::note[Why the panel orders wildcards]
A certificate authority limits certificates per registered domain per week.
Thirty subdomains ordered one by one are sixty certificates (RSA and ECC
each); as one coverage set they are two.
:::

## Renewal

A certificate's renewal point is two-thirds of the way through its lifetime
(halfway for a lifetime under 10 days). Every hour, at 23 minutes past, the
panel looks at every host that has no certificate, a self-signed one, or one
past its renewal point, and orders for those that are ready. The server's IP
addresses come last. `host view <hostname>` shows the last outcome, its
reason, the last attempt and the failure count.

### When a host is ready

| The host's DNS zone | Ready when |
| --- | --- |
| Is on this server, and the domain's registrar names this server's name servers | Always, wherever the host's own records point |
| Is anywhere else, or the registrar doesn't name them yet | The host's name leads to this server at **every** address it has, IPv4 and IPv6 |

A host that isn't ready costs the certificate authority nothing, so the panel
keeps looking every hour for as long as it takes. A domain can be pointed at
the server long after its account was created; its certificates follow by
themselves, within the hour at most. Usually they come sooner: when a visitor
opens a host over HTTPS that waits for its certificate, the panel checks that
host at once (each host at most once in ten minutes, and 60 hosts an hour).

An IPv6 address left over from an earlier server is a common reason a host
stays not ready: some visitors, and the certificate authority, reach the other
machine.

### When the authority turns a ready host down

The panel orders again every hour, or when the authority says it may. After 24
refusals in a row it orders once a day and writes the authority's answer to its
log as an error, since a host that is ready and still refused points at a fault
that needs you. The host's page shows what the authority said.

Where the CA publishes renewal information (ACME Renewal Information;
Let's Encrypt does), an hourly check at 13 minutes past moves the renewal
point into the window the CA suggests, and the renewal order names the
certificate it replaces. `certificate renewal-window check` runs that check
by hand.

:::caution[Don't force repeated orders]
A certificate authority's rate limits can block a domain for days. After you
correct DNS for a host, the next hourly run picks it up; run `certificate
provision auto` once if you don't want to wait.
:::

## When the panel's own certificate has expired

The server's own hosts, webmail, and Git and Matrix hosts tell browsers to
use only HTTPS for 180 days after a visit. A browser that has been there
before therefore refuses the panel when its certificate has expired, with
no way to continue past the warning, and the panel is where you would look
for the cause. Fix it from a root shell on the server, where
[elpanctl](../getting-started/elpanctl.md) does not go through HTTPS:

```
elpanctl host view <hostname>
elpanctl certificate provision auto --force
```

The first says why the renewal failed, the second orders again. The browser
takes the page again as soon as the new certificate is served. If the order
can't succeed yet, use a browser that has never opened the panel: it still
lets you continue past the warning.

The same goes for a host you move away: `webmail.example.com` on a provider
without HTTPS stays closed to the browsers that knew it here, for up to 180
days.

## The Certificates screen

**Security** › **Certificates** lists every certificate on the server, the
server's and the accounts', one row per key algorithm: its **Common Name**,
**Status**, **Algorithm**, the ACME **Provider** that issued it, and **Valid
To**. **Issued** means issued but not yet valid, and **Self-signed**,
shown beside the status, marks the placeholder.

A certificate's page shows whether it is **Trusted** (its chain validates
against the server's trust store), the hosts and IP addresses that use it,
and the certificate itself. The screen is read-only; the certificate's
lifecycle is the panel's.

## IP addresses

A request to `https://<address>/` carries no hostname, so it is answered by
the address's default server. The panel gets a certificate for each of the
server's addresses too, from the active ACME account, and serves it there.
Let's Encrypt issues an address certificate for 160 hours, under a week,
under its short-lived profile and only for a public address, so the panel
renews it about every three days. Let's Encrypt also allows five
certificates per exact set of names a week, and those renewals use most of
that; a forced order on top of them can lock the address out until the
oldest ages out, which is why `certificate provision manual --force` for an
address is refused unless you add `--force-address`.

Each address has a setting, on **Server** › **Shared IP Address Groups** ›
the group ([Shared IP Address Groups](../dns-and-addresses/shared-ip-address-groups.md)),
under **IP Certificates**, or with `certificate ip set`:

| Setting | Effect |
| --- | --- |
| **Automatic** | The default. A certificate only for a public address. |
| **On** | A certificate whatever the address's range: for a private certificate authority. |
| **Off** | None. |

```
elpanctl certificate ip set <address> auto|on|off
```

An address that stops asking loses its certificate at once: the edge goes
back to the fallback certificate and the files under
`/var/lib/elpan/pki/@ip-<address>` are removed. The screen also shows what
each address serves, a pending install or removal, and how the last round
ended, including a wait the CA asked for.

## Who is told about a problem

The daily run at 06:53 sends at most one mail to you, whatever the number of
names in it, and at most one to each account concerned. You're told, in the
server's root mailbox ([System mail](../mail/system-mail.md)), about:

- **A certificate in use that ends soon**, when it has 30 days left and
  again at 7. One the panel renews is listed only when its renewal is about
  three days overdue, so with a 90-day certificate you hear at about 27 days.
- **A name with no trusted certificate**, when every attempt has failed for
  a day or longer, with the reason. Once per name, and again only if it got
  a certificate in between.

The account holder gets a notice in their system mailbox only about what
they can correct: a certificate they uploaded or requested, a domain whose
DNS doesn't point here, a CAA record that leaves out the authority. An
outage or a rate limit of the certificate authority is told to you alone.

## Inspection and repair

All of these run in a root shell on the server, or from another machine in
remote mode ([elpanctl](../getting-started/elpanctl.md)). The ones marked
*task* run in the background workers: `elpanctl` follows the task to its
end and shows its progress and log (`--no-wait` returns at once, and
`elpanctl task show <id> --follow` picks it up again).

| Command | What it does |
| --- | --- |
| `certificate provision auto` | *Task.* The hourly round, now; its log says what it ordered and its result counts the hosts and addresses. `--dry-run` says of every host whether it would order for it, and why not, `--exact` orders each host's own name, `--force` ignores the six-hour floor on reordering a set and includes hosts held after a failure. |
| `certificate provision manual <name>...` | *Task.* Orders a certificate for the names you type, wildcards included, as typed and without widening, and puts it into service on their hosts. Also for the server's IP addresses (not both kinds at once). `--force` orders again within six hours of the last; for an address it needs `--force-address` as well. The task shows the order's progress; it ends `issued`, `already-covered` (a live certificate covered the names and was applied) or `deferred` (not possible yet, retried by the hourly round), and fails when the CA refuses. |
| `certificate apply <hostname>... [--force]` | Chooses the best available certificate for the hosts and installs it. A name that is no host on this server is skipped and listed under `notFound`, and `hosts` lists only those it was applied to; when no name is a host, nothing is applied and the command fails (exit 1; 404 through the API). `--force` rewrites the files and the daemons' configuration even when the choice is unchanged, e.g. after a configuration template changed. |
| `certificate audit-ownership [--backfill]` | *Task.* Reports certificates that name hosts of another owner, wildcards whose base host changed owner, or names not hosted here. `--backfill` hands a server certificate whose names all belong to one account to that account. |
| `certificate view <certificate-id>` | Status, owner, names, issuer, validity, whether the chain is trusted, and each certificate of the chain. Never the private key. |
| `certificate import <file>` | Imports a certificate you obtained elsewhere. |
| `certificate renewal-window check` | *Task.* Asks the CAs for the renewal windows of the certificates due to be asked about. |
| `certificate expiry announce` | The daily expiry notices, now (see below). |
| `certificate purge preview` | Lists the expired certificates that no host uses, which `certificate purge run` would delete; keeps those expired within `--grace-days` (30), at most `--limit` (1000). |
| `certificate purge run` | Deletes them, and their private keys. Asks first (`--yes` in a script); same options. |
| `certificate provider list` | The server's CA relationships. |

A certificate id is on its page under **ID**, and in `host view`.

Two sweeps run daily: at 06:53 the panel announces the certificates in use
that crossed 30 or 7 days left and are not being renewed by it, or whose
renewal is overdue, by mail ([below](#who-is-told-about-a-problem)) and as
the webhook event `certificate.expiring`
([Webhooks](../integrations/webhooks.md)); at 04:41 it purges expired
certificates that no host uses, a month after their expiry, so that their
private keys don't accumulate.

:::tip[A warning on a live site]
The certificate page of the site's host tells you which case it is. A
self-signed placeholder on a new host means the order hasn't succeeded yet;
`host view` has the reason, which is almost always that the name doesn't
resolve to this server. A valid certificate that is not **Trusted** was
issued by a CA the server doesn't trust: the staging account, or a private
CA whose root is not installed.
:::

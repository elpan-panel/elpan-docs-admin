---
title: Create an account
description: The first hosting account on the server. elpanctl account create and the setup link, the shared IP address group, the first services on a domain, and what the account holder sees next.
sidebar:
  order: 5
---

From an initialized server to an account whose holder can sign in and has a
domain with a website and mail. One command does it all:

```
elpanctl account create <username> --domain=<domain>
```

It prints the link the holder signs in with. The rest of this page is what
it makes, and how to make the parts one by one.

## The account

```
elpanctl account create <username>
```

An account is three Unix users on the server (`<username>`,
`<username>-www` and `<username>-mail`), and its username follows from
that: a lowercase letter, then up to 15 lowercase letters or digits. The
name of a deleted account is never reused. It belongs to the server's
[default provider](../providers/default-provider.md), the provider of your
own customers, unless `--provider` names another.

The account is born without a password. The command prints a *setup link*
into the account panel (by default
`https://control.<server hostname>/r/<code>`) and an eight-digit PIN, which
you hand to the account holder so they choose their own password or passkey.
The reply's `setupLink` holds the link (`url`), the claim page (`claimUrl`),
the PIN (`pin`) and when the link expires (`expiresAt`); `--format=json`
gives the reply as JSON, for a script. The PIN is shown once and can't be
shown again; `account reset <username>` issues a new link. The link's rules
are in [Accounts](../accounts/index.md), and what the holder sees in the
account docs: [Your setup
link](docset:account/getting-started/your-setup-link).

The same in the admin app: **Accounts** › **Create Account** asks for the
username, a domain if you want one, the hosting plan when there is more
than one, and the account's limits, filled with the defaults
([Limits](../accounts/limits.md)). It shows the setup link once, on the
account's page.

### The shared IP address group

Every account belongs to one *shared IP address group*: the set of addresses
its websites are served from. `account create` puts the account in its
provider's default group, or in the server's first group when the provider
has none, unless you name another:

```
elpanctl ip-address-group list
elpanctl account create <username> --ip-address-group=<group ID>
```

`ip-address-group list` marks the first group `default`.

The admin app's **Create Account** has no group field: it uses the
provider's default group, which for a provider with none (the default
provider, until you set one) is the first group. The groups were created at install (`--ip-group`); adding one
later is in
[Shared IP Address Groups](../dns-and-addresses/shared-ip-address-groups.md).

### Limits

A new account gets the memory cap of the host's sizing profile. Storage,
processes, CPU, mail rates and the rest are set with `account edit`, or on
the account's **Edit** page: [Limits](../accounts/limits.md). `account
create` takes the same options, to set them at creation:
`elpanctl account create shop --storage-limit=10Gi`.

## The first services

A domain gets its capabilities from the *services* attached to its
hostnames, and the standard set for a domain is five services on three
hostnames:

| Hostname | Service | Command |
| --- | --- | --- |
| `<domain>` | DNS zone: the server answers DNS for the domain and every name beneath it. | `service domain create <username> <domain>` |
| `accounts.<domain>` | Identity provider: the sign-in portal of the domain users, which the website and mail services name. | `service identity create <username> accounts.<domain>` |
| `mail.<domain>` | Mail server: webmail and the host mail apps connect to. | `service mailaccess create <username> mail.<domain>` |
| `<domain>` | Mail: the domain sends and receives mail, with its MX, SPF, DKIM and DMARC records. | `service mail create <username> <domain>` |
| `<domain>` | Website, with the DNS records that point it at the server and a certificate. | `service website create <username> <domain>` |

`accounts.<domain>` and `mail.<domain>` are the default names; the identity
provider and the mail server can be on other hostnames of the account.

The order matters: the mail server and the website need the account's
identity provider to exist, and the mail service needs the mail server.
Each command creates the hostname if the account doesn't have it yet, and
answers the new service (`id`, `type`, `typeName`, `host`, `owner`). The
mail server and the website sign in through the domain's own
`accounts.<domain>`, and the mail service uses `mail.<domain>`; `--identity`
and `--mail-access` name another of the account's. A missing one is
refused with the command that makes it.

The whole set at once, together with the account, is one command:

```
elpanctl account create <username> --domain=<domain> [--ip-address-group=<group ID>]
```

It checks the name first, and refuses it before anything is made (no
account is left behind); then it creates the account and the five services
above, and prints the setup link with the domain beside it
(`"domain": "<domain>"` in `--format=json`). In the admin app, **Add Domain**
on the account's **Domains** tab does the same for an existing account, and
is how you give it a second domain. A name the server already knows, or one
inside another account's domain, is refused: see
[Which names are refused](../accounts/domains.md#which-names-are-refused).

To see what an account has:

```
elpanctl account view <username>
elpanctl service list --owner=<username>
```

:::note[Who adds the next domain]
By default, you: an account's domain limit is 0, and its holder builds
inside the domains you give them. Raise the limit and the holder adds and
removes domains, after proving that each is theirs
([Limits](../accounts/limits.md#domains), [Domain
Claims](../accounts/domain-claims.md)).
:::

:::note[Why a domain is several services]
A hostname does nothing by itself; a service is the job it does. Splitting
the jobs lets a domain have mail without a website, a website on a
subdomain, or a mail server shared by several domains. The account docs
explain the model:
[Domains, zones, and services](docset:account/domains-and-services/introduction).
:::

:::caution[The domain's name servers are at its registrar]
On the server's own name servers, the default, the domain works once its
registrar delegates it to the server: its name servers there are
`dns1.<server hostname>` and `dns2.<server hostname>`.
Whoever holds the domain at the registrar sets them, the account holder or
you ([The server's name
servers](../dns-and-addresses/how-dns-publication-works.md#the-servers-name-servers)).
Until then the world doesn't see the records the server publishes: the
website gets no certificate, and the domain's mail doesn't come to the
server.

On a [server without its own
DNS](../dns-and-addresses/server-without-dns.md), the domain starts on
**Manual update** instead: the holder enters its records at the provider that
has its DNS, or moves the zone to a provider the panel can write to.
:::

## What the account holder sees next

After the setup link, the holder signs in to the account panel and finds
the domain ready: a **Website** and a **Mail** service on it, the **Mail
Server**, the **Identity Provider** and the `www` alias, with the DNS zone
already publishing the records they need. The account docs take it from
there:

- [Services](docset:account/domains-and-services/services):
  what the standard set is and how they add more.
- [Put a website online](docset:account/getting-started/put-a-website-online)
  and [Set up email on your domain](docset:account/getting-started/set-up-email).
- [DNS is managed for you](docset:account/getting-started/dns-is-managed-for-you):
  the records the panel generates from the services.

Unless the server has no DNS service, the zone is served by its own name servers, `dns1.<server
hostname>` and `dns2.<server hostname>`.
[How DNS publication works](../dns-and-addresses/how-dns-publication-works.md)
covers them and what happens when records don't arrive.

On your side, the account appears on **Accounts**
([Accounts](../accounts/index.md)), and a billing system can create
accounts the same way over the server API:
[Billing systems](../integrations/billing-systems.md).

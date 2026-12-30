---
title: Hosts and services
description: The hostnames the server knows and the services attached to each, across all accounts and the system; the Hosts and Services screens, and the host commands, service list, service refresh, service remove and host remove-dangling.
sidebar:
  order: 1
---

Everything the server answers for hangs on two things: a *host*, which is a
hostname the server knows, and the *services* attached to it, which are what
that hostname does. `example.com` is a host; its DNS zone, its website and its
mail are three services on it. The server's own hostnames are hosts too,
with the system's services on them.

An account holder sees only their own hosts and services, in the vocabulary
of [Domains, zones, and services](docset:account/domains-and-services/introduction).
**Hosts** and **Services**, in the admin app's **Server** menu, show every
host and every service on the server, the system's included.

## Hosts

**Hosts** lists each hostname with its owner (an account, or **System**),
the services on it, and one certificate badge: **OK**, **Self-signed**,
**Expired** or **None**. A **Self-signed** badge carries, as its tooltip,
the reason the last certificate round gave.

A host can also be a name another service needs beside its own: a mail
domain's `mta-sts.<domain>`, where senders fetch its MTA-STS policy, its
`autoconfig.<domain>` and `autodiscover.<domain>`, where mail apps and
Outlook fetch their settings, and the
`www.<domain>` of a website that also serves www. Such a *secondary host* has
its own server block and its own certificate, and no service of its own; in
the **Services** column it shows what it is, e.g. "MTA-STS policy of
example.com", "Mail client configuration of example.com", "Outlook
configuration of example.com" or "www of example.com", linked to the
service that serves it. The panel creates it
with the setting that needs it and removes it with the setting.

Every mail domain has its `autoconfig.<domain>` and its
`autodiscover.<domain>`, wherever its website and its DNS are. In a zone
the panel writes, the Mail service publishes each name's A and AAAA. Where
the account holder keeps the DNS at another provider, they create the
records there
([Mail clients & webmail](docset:account/domain-users/mail-clients-and-webmail#automatic-configuration));
until a name resolves to this server its certificate round is `deferred`
and the host stays **Self-signed**. A website or a dynamic host of the
account at either name keeps it, and the Mail service publishes no address
there. Nor does it while the zone holds the account's own CNAME, A or AAAA
at the name, such as the CNAME to `autodiscover.outlook.com` of a
Microsoft 365 setup: the host and its certificate stay, so a CNAME to the
mail host is still answered here, and the generated addresses return when
the account's record is deleted. `mta-sts.<domain>` and `www.<domain>`
don't give way like this.

An upgrade gives `autodiscover.<domain>` to the mail domains that were
there before, once, in its deploy run.

A host's page adds:

- **Domain**: the DNS zone the host belongs to. A host finds its zone by
  walking up its own name, label by label, until it reaches a host that
  carries a zone belonging to the same owner, and takes the closest one. So
  `shop.example.com` belongs to the zone `example.com`, unless it is a zone
  of its own.
- **Provisioning Strategy**, **Last Provisioning**, **Reason** and **Last
  Attempt**: how the host gets its certificate and how the last round ended.
  [Certificates](../certificates/index.md) explains them.
- The **Services** on the host, each with its **Role**: `web`, `mail`,
  `domain` or `other`.
- **Served as a secondary host**: for a secondary host, what it is and the
  service that serves it.
- The **Certificates** assigned to the host.

```
elpanctl host list
elpanctl host list --account=<username>
elpanctl host view <hostname or UUID>
```

`host list` shows each host's owner, the types of its services
(`mailservice`, `userwebsiteservice`, ...), what a secondary host is
(`servedAs`: `MTA-STS policy of example.com`,
`Mail client configuration of example.com`,
`Outlook configuration of example.com`, `www of example.com`), its
provisioning strategy, whether a certificate it serves is self-signed
(`selfSigned`, `true` or `false`) and how the last provisioning round ended
(`lastProvisioning`: `issued`, `deferred` or `refused`). It takes
`--format=tsv` or `--format=jsonl` for scripts, as every list command does.
`host view` shows the same with the rest of the host's details, its
services, the services that serve it as a secondary host (`servedBy`), its
certificates and the DNS records at the host, one `services[0].type`,
`records[3].data` line each; `--format=json` gives them as lists.

```
$ elpanctl host list --account=tambora
HOSTNAME                     SERVICES                                         SERVED_AS                                 ...
example.com                  dnszoneservice, userwebsiteservice, mailservice                                            ...
autoconfig.example.com                                                        Mail client configuration of example.com  ...
autodiscover.example.com                                                      Outlook configuration of example.com      ...
mta-sts.example.com                                                           MTA-STS policy of example.com             ...
www.example.com                                                               www of example.com                        ...
```

### A host without services

A host is created with its first service and removed, by a worker, once it
carries no service, serves no service as a secondary host, and has no mail
address (a mailbox, a forwarder, a group).
One left behind from before that rule existed is a *dangling* host:

```
elpanctl host list --dangling
elpanctl host remove-dangling
```

`host list --dangling` lists them without removing anything. `host
remove-dangling` asks once before it starts (`--yes` answers, and is needed
without a terminal), then removes them in a worker, following the job to
its end: a line per host, and the counts. It re-checks each host before
removing it: one that gained a service or a mail address in the meantime is
skipped. `--no-wait` returns at once with the task's id, and `elpanctl task
show <id> --follow` picks it up again.

## Services

**Services** lists every service on the server: hostname, type, owner and
creation time. A service's page shows the same, with its **Role**, its
**Description**, a **Note** when its owner wrote one, and the **Generated
DNS Records** the service contributes to its zone.

```
elpanctl service list
elpanctl service list --owner=<username>
elpanctl service list --owner=server
elpanctl service list --type=<type>
```

`service list` shows each service's `id`, its type's name (`typeName`:
**DNS Zone**, **Website**, …), its `host` and its `owner` (`the server` for
the server's own), by hostname. `--type` takes a type token:
`dnszoneservice`, `userwebsiteservice`, `userwebsitealiasservice`,
`mailservice`, `mailaccessservice`, `identityservice`, `dynamicdnsservice`, and the server's
own; `--format=json` adds each one's `type` token, its description, and a
website's `documentRootPath`, `errorLogPath` and `accessLogPath`.

### The service types

An account's services:

| Type | What it is |
| --- | --- |
| **DNS Zone** | Answers DNS for the domain and every domain beneath it. The container the account's other services publish their records into. |
| **Website** | A website on the hostname, with the DNS records that point it at the account's group ([Shared IP Address Groups](shared-ip-address-groups.md)) and automatic HTTPS. |
| **Website Alias** | Another hostname serving an existing website. |
| **Mail** | The domain sends and receives mail: MX, SPF, DKIM, DMARC, TLS-RPT and the autodiscovery records come from it, with the `autoconfig.<domain>` and `autodiscover.<domain>` names where mail apps and Outlook fetch their settings, and, while MTA-STS is on, the `mta-sts.<domain>` name and, once its certificates are in place, the MTA-STS record ([Mail Transport Security](../mail/mail-transport-security.md)). |
| **Mail Server** | The access side of mail, webmail and client connections; each Mail service names the Mail Server its users connect through. |
| **Identity Provider** | An OpenID Connect provider on the hostname, where the account's domain users sign in ([Identity Providers](../accounts/identity-providers.md)). |
| **Dynamic Host** | A name whose A and AAAA records a router or a script keeps up to date ([Dynamic hosts](dynamic-hosts.md)). |

The server's own, owned by **System**, on the server hostname and its
subdomains:

| Type | Default hostname | What it is |
| --- | --- | --- |
| **Server** | `<server hostname>` | The canonical server name and its settings. |
| **DNS Zone** | `<server hostname>` | The server's own zone. |
| **Admin Panel** | `admin.<server hostname>` | [The admin app](../getting-started/the-admin-app.md). |
| **Provider Panel** | `provider.<server hostname>` | Where [hosting providers](../providers/index.md) sign in. |
| **Control Panel** | `control.<server hostname>` | Where account holders sign in. |
| **Identity Provider** | `accounts.<server hostname>` | The server's own OpenID Connect provider. |
| **Incoming Mail Server** | `mail.<server hostname>` | Receives mail from outside and delivers it to mailboxes on this server. |
| **Outgoing Mail Server** | `mail-out.<server hostname>` | Sends the system's mail out. |
| **Bounce Handler** | `bounces.<server hostname>` | Receives delivery failure reports for mail the server forwarded, and every domain's TLS reports at `tlsrpt@` ([Mail Transport Security](../mail/mail-transport-security.md)). |
| **DNS Server** | `dns1.<server hostname>`, `dns2.<server hostname>` | The server's own authoritative name servers. See [How DNS publication works](how-dns-publication-works.md). |
| **phpMyAdmin**, **Adminer** | `phpmyadmin.<…>`, `adminer.<…>` | The database tools. |

Where your own customers sign in need not be `control.<server hostname>`:
the default provider's **Hostnames** put the account panel, its sign-in
pages and the database tools on names you choose ([Your own customers'
brand](../providers/default-provider.md#your-own-customers-brand)), as
another provider's do for its customers.

An activated server on a paid license (or a trial license with preview
enabled) also holds a system-owned preview host at `<slotid36>.elpan.dev`
for AI Site Builder and pre-DNS website previews
([Preview domain and previews](../ai-features/site-builder/preview-domain.md)). Its DNS
records and wildcard certificate are managed and delivered centrally by
Elpan's license server, with no server-side DNS zone for `elpan.dev`.

:::note[System services cannot be removed]
`service remove` refuses a system service: **Server**, **DNS Server**,
**Incoming Mail Server**, **Outgoing Mail Server** and **Bounce Handler**.
The server created them and needs them; it says so and removes nothing.
The server's other services can be removed, and nothing sets one up again
(see below).
:::

### Create a service

The account holder creates services in their panel; you create them with
the `service <type> create` commands, usually right after the account, as
[Create an account](../getting-started/create-an-account.md#the-first-services)
shows.

### Refresh a host or a service

Each service keeps its configuration on disk and its DNS records in the
zone, and regenerates both when something it depends on changes. When they
look out of step with what the panel shows, ask for them again:

```
elpanctl service refresh <service UUID>...
elpanctl service refresh --type=userwebsiteservice [--owner=<username or server>]
elpanctl service refresh --all
elpanctl host refresh <hostname>
```

`service refresh` asks services to regenerate their configuration: the ones
named, or every one of a type or an owner, or with `--all` every service of
the server. It runs in a worker, and the command follows it as a task until
it reports how many it refreshed; `--no-wait` leaves it running. `host refresh` regenerates the DNS records of every
service on the host, comparing them with what the zone already holds, so a
refresh that changes nothing publishes nothing.

### Remove a service

```
elpanctl service remove <service UUID>
```

It asks before removing it (`--yes` answers for a script, and is needed
when there is no terminal to answer it), and answers the service as it
was, with `warning` saying what else went with it and `hostEmptied`
whether its host is left with no service. The service's DNS records and,
for a website, its vhost go with it. A domain's **DNS Zone** is refused:
`service domain remove` removes a domain with what is on it ([Remove a
domain](../accounts/remove-a-domain.md)). The
account panel's rules hold here too: a Mail Server
that other Mail services use, or an Identity Provider with client
applications, is refused with the reason.

The host stays, and a worker removes it once it has no service and no mail
address left; `host remove-dangling` removes one that is left behind.

:::danger[The server's own services]
**Adminer**, **phpMyAdmin**, and the server's **Admin Panel**, **Control
Panel** and **Identity Provider** can be removed, after the confirmation,
and nothing brings one back: the server creates them only when it is set
up. Removing phpMyAdmin or Adminer takes away the database tool's link for
every account. Removing the **Admin Panel** takes down the admin app and
the server API on its host, with the push devices operators registered on
it; removing the server's **Control Panel** or **Identity Provider** takes
down where accounts sign in, and the devices, sessions and passkeys
registered there. `warning` in the reply names what went. An admin user who
signs in with a passkey alone gets back in with `elpanctl server login`
or `server admin-user reset-credentials` (see
[Emergency sign-in on the host](../admin-access/break-glass.md)).
:::

An account's own **Control Panel** or **Identity Provider** takes the same
devices, sessions and passkeys with it.

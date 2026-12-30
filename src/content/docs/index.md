---
title: Elpan for server operators
description: What these docs cover, the three ways to administer an Elpan server, how the sections are organized, and where to start.
sidebar:
  order: 1
---

From an empty machine to an Elpan server that hosts accounts, and everything
you do to keep it running. These docs are for the server's operator. If you
allocate hosting from an Elpan server as a provider, see the
[provider docs](docset:provider/); if you host with an Elpan
provider, the [account docs](docset:account/) are for you. If you run
several servers, the [fleet manager docs](docset:fleet/) cover what they
share. [DNS clusters](docset:fleet/dns-cluster/) and [billing
systems](docset:fleet/billing-systems) are there too, for one server as well.

## Three ways in

| | What it is | Where |
| --- | --- | --- |
| **Admin app** | The web panel for the whole server: accounts, domains, mail, certificates, admin users. | `https://admin.<server hostname>/` by default |
| **`elpanctl`** | The operator CLI: most of what the admin app does, and server tasks it has no screen for, such as restoring a backup. | A root shell on the server. |
| **Server API** | An HTTP API for your own systems, such as a billing system that creates accounts. | `/api/v1` on the admin host or the bare server hostname, with a server API key. |

Every account belongs to a [hosting provider](./providers/index.md): your
own customers' to the server's [default
provider](providers/default-provider.md), the others to the customers of
yours that allocate hosting under their own name. Providers' staff have a
panel of their own, by default at `https://provider.<server hostname>/`.

The bare server hostname is not the admin app. It serves a splash page, and
the server API under `/api/v1`.

:::tip[Only you, and your own sites?]
Skip the hosting providers, plans, billing systems and white label. Your
accounts belong to the default provider without your doing anything, and
one account can hold several domains. Make an account for each site or
person that should be kept apart from the others.
:::

## What runs by itself, and what is yours

| By itself | Yours |
| --- | --- |
| Certificates, issued and renewed | Delegating the server hostname, and reverse DNS at the machine's provider |
| DNS records for every site and mail domain | Choosing [where outgoing mail leaves from](mail/get-mail-delivered.md) |
| Backups on their schedule | Adding a [backup location](backups/locations.md), keeping its password elsewhere, trying a restore, and the [other host that removes old backups](backups/retention-and-pruning.md): the server never deletes one |
| The panel's own migrations after an upgrade | [`dnf upgrade`](operations/updates.md), the reboots, and [checking the server](operations/check-the-server.md) |
| Bans of visitors that flood the web server | [Hardening SSH](operations/firewall.md#harden-ssh) |
| Alarms and abuse reports, mailed to `root` | Saying [who reads that mail](mail/system-mail.md) |

:::note[One server, many accounts]
An account is what an account holder signs in to. You create it, set its
limits, and can act in it, but its holder manages its domains, websites, and
mail. The admin app shows every account at once, so you can see what is
happening across the server.
:::

## How the docs are organized

| Section | For |
| --- | --- |
| [Installation](./installation/index.mdx) | Choosing the machine, from an empty machine to a running server, what to set up after it, and the optional features. |
| [Managing your server](./getting-started/index.mdx) | The admin app, the two command-line tools, and the first account. |
| [Backups](./backups/index.md) | Where backups go, what is backed up and when, removing old ones, restoring. |
| [Accounts](./accounts/index.md) | Accounts, their limits and plans, and the end of an account. |
| [Hosting providers](./providers/index.md) | Customers of yours that sell hosting from the server under their own name. |
| [Admin access](./admin-access/index.mdx) | Who signs in to the admin app, and how. |
| [DNS & addresses](./dns-and-addresses/index.mdx) | The server's addresses, its name servers, and DNS publication. |
| [Certificates](./certificates/index.md) | What gets a certificate, and from which CA. |
| [Mail](./mail/index.mdx) | Getting mail delivered, the outgoing queue, and the mail settings of the server. |
| [Websites](./websites/index.mdx) | Web applications and deployments, git and Matrix servers, the firewall in front of websites, and which scripts websites run. |
| [Database](./database/index.mdx) | The accounts' database servers: engine versions, limits, and what they are running. |
| [AI features](./ai-features/index.mdx) | The AI models and their cost, the assistants, AI Site Builder, and connecting AI apps over MCP. |
| [Integrations](./integrations/index.mdx) | The server API and its keys, and webhooks. |
| [Operations](./operations/index.mdx) | Updates, checks, the firewall, the license, and the rest of running the server. |

Each page says where its screen is and names its commands.

## Getting help

`elpanctl list` lists the commands, and `elpanctl <command> --help` explains
one. When a page here and the panel disagree, the panel is right: the panel
is what runs. When something doesn't work,
[`elpan-check`](operations/check-the-server.md) names the part that is wrong
and often the command that repairs it.

The support that comes with each edition is on
[elpan.io](https://elpan.io/pricing/). Put the server's versions and license
in a support request: **Copy for support** on the admin app's **About**
page, or `elpanctl server about`.

---
title: Optional features
description: "What an Elpan server can have beyond its core, and how to add it at the install or later: virus scanning, database engines, plaintext mail ports for old mail apps, older PHP versions, the AI assistant, mailing lists, HTTP/3, FTP and SFTP, the DNS service, programming languages and Homebrew, SSH hardening, a DNS cluster, and a mail egress node on another machine."
sidebar:
  order: 3
---

Some features are packages of their own, so a server that doesn't need one
doesn't spend memory or open ports on it. You can choose most of them when
you run the installer, and add or remove any of them later, as root:

```
dnf install <package>
dnf remove <package>
```

The panel, the firewall and the web server follow by themselves. Run
[`elpan-check`](../operations/check-the-server.md) afterwards to see that
the new part is well.

## Not installed unless you ask

| Feature | Package | At the install |
| --- | --- | --- |
| [Virus scanning](#virus-scanning) | `elpan-clamav` | `--with-clamav` |
| [MariaDB and PostgreSQL](#database-engines) | `elpan-userdb-mariadb-13`, `elpan-userdb-postgres-19` | `--with-databases=mariadb-13,postgres-19` |
| [Plaintext mail ports](#plaintext-mail-ports) | `elpan-mail-plaintext-ports` | Add it later |
| [Older PHP versions](#older-php-versions) | `elpan-php-legacy` | Add it later |

### Virus scanning

ClamAV scans the attachments of incoming and outgoing mail, and a message
with malware is rejected. It needs a server with 8 GB of RAM, because it
keeps all its signatures in memory; the package refuses a smaller one.
After the install it downloads the signatures, and until it has them, mail
passes unscanned.

[Virus scanning](../mail/virus-scanning.md) covers what a detection does,
its memory and how to check it.

### Database engines

Accounts can create databases only on the engines the server has. Most
servers want MariaDB at least: WordPress and many other web applications
need it.

Valkey, the in-memory store for caches, sessions and queues, is an engine
too: `elpan-userdb-valkey-9`. A default install already brings it. On a tiny
server, add `valkey-9` to `--with-databases`, or install the package later.

A newer version of an engine can be added beside an older one:
[Database engine versions](../database/database-versions.md).

### Plaintext mail ports

Elpan's mail ports accept a password only over modern TLS, which mail apps
on Windows 7 and older can't do. This package opens three more ports for
them, where the password is accepted without TLS: 13143 for IMAP, 13110 for
POP3 and 13587 for sending. In the app, set that port and no encryption; the
address and password stay the same. A firewall at the server's provider has
to let the ports in too.

:::danger[Passwords and mail cross the network in clear]
Anyone on the way between the app and the server can read them. Give these
ports only to people whose app can't do otherwise, and remove the package
once they have moved to a current one.
:::

### Older PHP versions

Every server has the PHP versions that [php.net
supports](https://www.php.net/supported-versions.php), 8.3 to 8.6. This
package adds the ones past their end of life, for applications that can't run
on a current one: 5.6, 7.4, 8.0, 8.1 and 8.2. PHP 5.6 comes with fewer
extensions than the others, and with the Zend Guard Loader.

Account holders choose one [for each
directory](docset:account/development/php#choose-the-version-for-a-site), as
they do any other version. A site that names a version the server doesn't have
shows an error page instead of running, so install the package before you move
in sites that need it.

:::caution[PHP no longer fixes these versions]
php.net publishes no security fixes for them. Keep them for the applications
that need them, and remove the package once those have moved to a current
version: a site that still names an old one then shows an error page.
:::

## Installed unless the server is tiny

A default install brings these. The [tiny
profile](../operations/sizing-profiles.md#what-tiny-leaves-out), for a
server with 3 GB of RAM, leaves them out. You can add one there, if the
memory allows it, or remove one from a larger server.

| Feature | Package |
| --- | --- |
| [AI assistant](../ai-features/ai-assistant.md) for account holders, and [for you and the hosting providers](../ai-features/admin-assistant.md). It needs an [AI model](../ai-features/ai-models.md) before it answers anyone. | `elpan-ai-agent` |
| [Mailing lists](docset:account/email/mailing-lists) on the accounts' domains | `elpan-list` |
| HTTP/3 for websites and the panels | `elpan-haproxy` |
| FTP, FTPS and SFTP access to the accounts' [shares](docset:account/files/shares) | `elpan-ftp` |
| The [DNS service](#the-dns-service) that answers for the server's domains | `elpan-dns` |
| [Valkey databases](#database-engines) for the accounts | `elpan-userdb-valkey-9` |
| More fonts for the [themes](../providers/white-label.md#the-theme-editor) | `elpan-fonts-extra` |

The admin app's home page lists the first five under **Not installed** when
they are absent.

### The DNS service

A server without `elpan-dns` hosts websites and mail as usual, with the
domains' DNS at a DNS provider or in a [DNS cluster](#dns-cluster).
[A server without its own DNS](../dns-and-addresses/server-without-dns.md) has
what that takes and what doesn't work there.

:::danger[Move the zones before you remove `elpan-dns`]
Domains whose DNS is on this server stop resolving when you remove it, and no
one asks you first. [Remove
it](../dns-and-addresses/server-without-dns.md#remove-it) has the order.
:::

## Programming languages and Homebrew

The installer brings Node.js, Python, Ruby, Perl, Go, Rust, Java, .NET,
Composer and WP-CLI, and Homebrew, for the accounts' applications. On a small
disk, `--no-devtools` and `--no-brew` leave them out. To add one later,
install the language's own package (`dnf install golang`), or run
`brew-install` for Homebrew.

## SSH hardening

SSH starts as the distribution sets it up: on port 22, with whatever password
logins that allows. `elpan-ssh-harden` is on every server and does nothing
until you run it. It makes SSH accept keys only and moves it to a random
port, which it opens in Elpan's firewall:

```
elpan-ssh-harden --dry-run
elpan-ssh-harden
```

Install your own key first, and open a second session on the new port before
you close the first. If the server's provider has a firewall too, let the new
port in there.

The best time is before the first account: account holders sign in to the
same SSH, so later they all have to change their port, and those who use a
password need a key.

[Harden SSH](../operations/firewall.md#harden-ssh) has the options, and how
to undo it.

## DNS cluster

A server answers DNS for its domains itself, so when it is down they stop
resolving, together with mail or sites they have elsewhere. A [DNS
cluster](docset:fleet/dns-cluster/) answers from other
machines too. It is worth it when your domains use services outside the
server, when you run several servers, or when a registry, such as `.de`'s,
refuses two name servers at one address.

| Package | On | What it does |
| --- | --- | --- |
| `elpan-dns-cluster-primary` | One machine | Holds the zones of every server in the cluster. It answers no DNS itself. |
| `elpan-dns-cluster-secondary` | Two machines or more | Answers DNS from its own copy of the zones. |

Each can go on an Elpan server or on a machine of its own, and one machine
can have both. The smallest useful cluster is your server with both packages
and one small machine at another provider with the secondary.

Installing the packages changes nothing for your domains yet. The
secondaries have to join the primary, and then you move each server's zones:
[Set one up](docset:fleet/dns-cluster/#set-one-up) has the
order. Account holders see no difference.

## On another machine

An [egress node](../mail/sending-from-another-address.md#an-egress-node) is a
small machine elsewhere that the server's outgoing mail leaves from. It helps
when the provider never opens port 25, or when its whole address range is on
a blocklist. It runs one container and nothing else of Elpan.

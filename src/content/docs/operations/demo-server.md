---
title: Demo server
description: Install and run a self-hosted, locked-down Elpan demo server with shared sign-ins, two delegated zones, self-reliant ACME certificates, hourly resets from a golden copy, and updates.
sidebar:
  order: 16
---

This page is for showing Elpan to customers of your own. To try Elpan
yourself, [install a server](../installation/install-a-server.md) as usual, with a trial
license.

Run a public, self-hosted Elpan demo on one host so visitors can sign in to the admin app, provider panel, account panel, identity portal and webmail with shared credentials. Every change is gated deny-by-default, hosted websites are never served publicly, nothing leaves the server except its own ACME and license renewals, and an hourly reset puts everything back.

:::danger[Dedicated host only]
Install the demo build only on a fresh, dedicated machine. Never install demo packages on a production server or swap a production panel in place.
:::

## Prerequisites

- **A fresh Enterprise Linux 10 host** (Rocky Linux 10, AlmaLinux 10 or RHEL 10) with at least **4 GB RAM** and **2 vCPU** (the `small` profile; see [Sizing profiles](sizing-profiles.md)).
- **Two delegated DNS zones**, pointed at `dns1.<server>` and `dns2.<server>` with `A` (and `AAAA`, if using IPv6) glue records in their parent zones:
  - `<server>` (for example, `server.demo.kerinci-data.test`), the server hostname for the landing page and the admin, provider and account panels;
  - `<demo-domain>` (for example, `tambora.demo.kerinci-data.test`), the seeded account's domain for the identity portal and webmail.
- **An activation key** for an ordinary [license](license.md), as for any other server.
- **Your SSH addresses**: the IPv4 and IPv6 addresses or networks you administer the server from. The demo firewall refuses SSH from everywhere else.

## Install

Installation takes two commands, run as root on the fresh host.

1. Run the installer in demo mode:

```
curl -fsSL https://repo.elpan.io/install.sh | sudo bash -s -- \
  --demo \
  --hostname <server> \
  --ip-group <IPv4 address>,<IPv6 address> \
  --demo-ssh-allow <your addresses> \
  --license <activation key>
```

`--demo` writes the demo guard marker, enables the separate `demo` package repository, and installs the demo panel build and lockdown package in place of the standard panel. The installer needs a reboot: do it when it asks, then run `/var/lib/elpan-install/continue` as root to finish, or add `--reboot` to have it do both.

`--demo-ssh-allow` takes your SSH addresses, separated by commas, for example `203.0.113.7,2001:db8:7::/48`. The demo firewall is up before the reboot, so with a wrong address you can't sign in again to finish: only your provider's console is left. Without the option, the installer admits the address your SSH session comes from. Give the option if that address changes, or if you run the installer from a console. To change the addresses later, edit `SSH_ALLOW` in `/etc/elpan/demo.conf` and run `systemctl restart elpan-demo-firewall`.

2. Seed the server and capture the golden copy:

```
elpan-demo init --domain <demo-domain>
```

`elpan-demo init` writes `/etc/elpan/demo.conf`, generates the landing page and six-host allowlist, seeds the demo provider, account, domain, mailbox and sample history, waits for the two wildcard ACME certificates to be issued and applied, and takes the *golden copy* used by hourly resets. It is idempotent: run it again to finish an interrupted setup.

## What visitors see

Only six hostnames serve panel, portal, webmail or landing pages. Sign-in credentials are printed on the landing page and on each sign-in screen, with a **Use** button that fills in the form:

| Hostname | What it serves | Credentials |
| --- | --- | --- |
| `https://<server>/` | Landing page linking to the five doors below | — |
| `https://admin.<server>/` | Admin app | `admin` / `admin` |
| `https://provider.<server>/` | Provider panel | `provider` / `provider` |
| `https://control.<server>/` | Account panel | `account` / `account` |
| `https://accounts.<demo-domain>/` | Identity portal | `user` / `user` |
| `https://mail.<demo-domain>/` | Webmail | `user` / `user` |

Every other hostname — including `<demo-domain>` itself, websites and subdomains visitors create, phpMyAdmin, Adminer, DAV and autoconfig — returns HTTP `403` with a dedicated **Not available in the demo** page. User-editable content is never served publicly. The server's own requests get the same page, so `curl` on the server does not show a hosted website either.

Every panel page displays a banner noting that changes are limited, nothing leaves the server, and everything resets every hour.

## What is locked down

Each control holds independently if another layer fails:

- **Deny-by-default change gate**: read requests pass; state-changing requests are refused unless explicitly allowlisted across the web UI, REST API and MCP. Visitors can add and edit domains, mailboxes, DNS records, databases, websites and non-seeded accounts or providers. Seeded objects, credentials, second-step settings, server settings, branding, private keys, webhooks, uploads from external URLs, terminals and code execution are refused.
- **Firewall**: inbound traffic is limited to TCP and UDP 443 (HTTPS and HTTP/3), TCP and UDP 53 (authoritative DNS), and TCP 22 from operator addresses. Port 80, mail ports, FTP and all other ports are closed. Outbound traffic is rejected for non-root users and containers except the local resolver's DNS, optional telemetry push, and TCP 443 from the local proxy, which reaches only the ACME CA and the license server.
- **Search indexing and HTTP headers**: every response carries `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet` alongside `Strict-Transport-Security` (without `preload`), `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`, `X-Frame-Options: SAMEORIGIN`, `Permissions-Policy`, and `Cross-Origin-Opener-Policy: same-origin`. Every allowed host also serves a `/robots.txt` disallowing all crawlers.
- **Authoritative DNS and null mail records**: visitors can create mail services and edit DNS records in the panel, while public DNS on port 53 always publishes null mail records (`MX 0 .`, `v=spf1 -all`, `_dmarc` `p=reject;`) and never publishes visitor-added zones, external targets or arbitrary `TXT` records. Mail between demo mailboxes delivers locally; mail to outside recipients bounces immediately.
- **Self-reliant certificates**: the server orders and renews real wildcard certificates over DNS-01 only for `<server>` (`*.<server>`) and `<demo-domain>` (`*.<demo-domain>`), dialing the configured ACME CA through a local allowlisted proxy. Requests for any other domain or IP address are refused locally without contacting the CA, and downloading private keys is refused in every format.
- **Fake AI model**: the AI assistant talks to a local stub on loopback that waits briefly and replies `"In a real installation, I would help you with that."` without contacting an external LLM or charging any budget.
- **No account code execution**: every account user has a demo login shell that prints a refusal and exits, `crond` is masked so visitor cron jobs never run, application servers, containers, git and Matrix servers and deployments from git are not offered, whatever a plan allows, and systemd user slice caps (`CPUQuota=5%`, `MemoryMax=64M` and `TasksMax`) constrain account users without limiting root SSH sessions.
- **SSH**: the accounts can't sign in with a password or forward ports, because their passwords are public. The same holds for every other user except root and the members of `wheel`, so add an administrator who has a user of their own to `wheel`.

## Hourly reset

A systemd timer runs `elpan-demo reset` every hour to undo visitor changes. You can also run it by hand as root:

```
elpan-demo reset
```

During a reset, the server enters maintenance mode, snapshots any renewed certificates for the two demo zones so automatic ACME renewals survive the restore, purges accounts created by visitors, restores the panel and DNS database, flushes Valkey, syncs account home directories, databases and uploads back from the golden copy, rebuilds configuration intent, puts any newer certificates back, runs `elpan-check`, and leaves maintenance mode.

Each reset also compares protected records (admin users, API keys and server settings) against the golden copy. If a reset fails or detects an unexpected change in a protected record, the server stays in maintenance mode with the failure logged rather than returning half-reset.

## Updates

Upgrade packages as on any Elpan server ([Updates](updates.md)), wait for the upgrade to finish, then capture a new golden copy:

```
dnf upgrade
elpan-demo init --regolden
```

:::note[Hourly resets pause after an upgrade until you regolden]
`elpan-demo init` records the installed Elpan package list beside the golden copy. After `dnf upgrade`, `elpan-demo reset` refuses to run until `elpan-demo init --regolden` refreshes the golden copy for the new package versions.
:::

## Check the server

`elpan-check` ([Check the server](check-the-server.md)) includes the demo lockdown checks alongside the standard platform checks. Run it after installation, updates or manual resets:

```
elpan-check
```

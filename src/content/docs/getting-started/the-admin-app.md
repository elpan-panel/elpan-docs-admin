---
title: The admin app
description: "The web panel for the whole server, by default at admin.<server hostname>. Getting in for the first time with elpanctl server login, creating the first admin user and its setup link, the home page, the menu, and what the bare hostname serves."
sidebar:
  order: 2
---

The web panel for the whole server, by default at
`https://admin.<server hostname>/`. It shows every account at once, and it
is where you create admin users, inspect domains, mail, certificates and
services across the server, and connect the server to your own systems.

Only an *admin user* can sign in. A fresh server has none, so the first
visit is a two-step bootstrap: get in with a token from the host, then
create the admin users who sign in normally.

## Getting in the first time

On a server with no admin user, the login page shows only the token form.
As root on the server:

```
elpanctl server login
```

This prints the login page's URL and a token. The token signs in as the
admin user `root`, which the command creates when it is missing; it is
valid for five minutes and signs in once. Paste it into **Server Token** on
the login page and press **Sign In With Token**.

`root` is an ordinary admin user that a bare `server login` creates and
names, and `server login <username>` does the same for any admin user
without their password, second step or allowed addresses:
[Emergency sign-in on the host](../admin-access/break-glass.md). While the panel's
web process is down, `elpan-maint server login` makes the same token.

## The first admin user

Each person who administers the server gets their own admin user. Create
one from the host, or from **Administration** › **Admin Users** once you are signed
in:

```
elpanctl server admin-user create <username>
```

The new admin user has no password. The command prints a *setup link* (by
default `https://admin.<server hostname>/r/<code>`) and an eight-digit PIN;
hand them over on a channel you trust, and the person sets their own
password, passkey and authenticator app. The link is valid for seven days
and used once. The PIN is shown once and can't be shown again: if it is
lost, reset the admin user's credentials for a new link. `--allow-ip` limits
where the admin user may sign in from, and `--with-password` also prints a
generated password for scripts. The setup link, the claim page and the PIN,
resets and deletion are in [Admin Users](../admin-access/admin-users.md).

## The home page

The home page (**Home** in the menu) has a tile for every screen of the
menu, by section, and an overview of the server:

- **Server ID** and the number of **Accounts**.
- **Host profile**: the sizing profile the host runs, from its RAM unless
  `/etc/elpan/sizing.conf` fixes one. See
  [Sizing profiles](../operations/sizing-profiles.md).
- **Not installed**: the optional components that are absent, with their
  package names, so you can see why the panel doesn't offer a feature.

Above them, only while there is something to see: daemons that don't run
the configuration the panel wrote ([Server
configuration](../operations/server-configuration.md)), and **Web
Applications Behind Upstream**, when any WordPress, Drupal or other
installation on the server is behind the newest release; each line links
to the installations it counts.

## The menu

The menu has seven sections. The docs are organized by subject, not by the
menu, so this table says where each screen is covered.

| Section | Screen | Covered in |
| --- | --- | --- |
| **Accounts** | **Accounts** | [Accounts](../accounts/index.md) |
| | **Hosting Providers** | [Hosting providers](../providers/index.md) |
| | **Hosting Plans** | [Hosting plans](../accounts/hosting-plans.md) |
| | **Domains** | [Domains](../accounts/domains.md) |
| | **Domain Claims** | [Domain Claims](../accounts/domain-claims.md) |
| | **AI Site Builder** | [AI Site Builder](../ai-features/site-builder/index.md) |
| | **AI Models** | [AI models](../ai-features/ai-models.md) |
| | **AI Usage** | [AI Usage](../ai-features/ai-usage.md) |
| | **Sign-in Help Requests** | [Sign-in Help Requests](../accounts/sign-in-help-requests.md) |
| **Server** | **Hosts**, **Services** | [Hosts and services](../dns-and-addresses/hosts-and-services.md) |
| | **Database Servers** | [Database limits](../database/database-limits.md) |
| | **Backups** | [Backup locations](../backups/locations.md) |
| | **Shared IP Address Groups** | [Shared IP Address Groups](../dns-and-addresses/shared-ip-address-groups.md) |
| | **Configuration** | [Server configuration](../operations/server-configuration.md) |
| | **Web Application Firewall** | [Web application firewall](../websites/web-application-firewall.md) |
| **Web** | **Web Applications** | [Web Applications](../websites/web-applications.md) |
| | **Upgrade Runs** | [Upgrade Runs](../websites/upgrade-runs.md) |
| | **Browser Verification** | [Browser verification](../websites/browser-verification.md) |
| **DNS** | **DNS Records** | [DNS Records](../dns-and-addresses/dns-records.md) |
| | **DNS Publication Failures** | [DNS Publication Failures](../dns-and-addresses/dns-publication-failures.md) |
| **Mail** | **Outgoing Mail Queue** | [Outgoing Mail Queue](../mail/outgoing-mail-queue.md) |
| | **Outgoing Mail Quarantine** | [Outgoing Mail Quarantine](../mail/outgoing-quarantine.md) |
| | **Email Traffic Log** | [Email Traffic Log](../mail/email-traffic-log.md) |
| | **DKIM Keys** | [DKIM Keys](../mail/dkim-keys.md) |
| | **Mail Transport Security** | [Mail Transport Security](../mail/mail-transport-security.md) |
| | **Mail Policies** | [Mail policies](../mail/mail-policies.md) |
| **Security** | **Certificates** | [Certificates](../certificates/index.md) |
| | **ACME Client Accounts** | [ACME Client Accounts](../certificates/acme-client-accounts.md) |
| | **Auth Log** | [Auth Log](../admin-access/auth-log.md) |
| | **OAuth Clients** | [OAuth clients](../integrations/oauth-clients.md) |
| **Administration** | **Admin Users** | [Admin Users](../admin-access/admin-users.md) |
| | **Appearance** | [Appearance](../operations/appearance.md) |
| | **License** | [License](../operations/license.md) |
| | **Integrations** | [Server API](../integrations/server-api.md), [API Keys](../integrations/api-keys.md), [Webhooks](../integrations/webhooks.md) |

Your own sign-in (password, passkeys, authenticator app, devices) is at
**Password & Security**, under your username in the top bar:
[Second step and passkeys](../admin-access/second-step-and-passkeys.md).
The **About** icon beside it shows the server's versions and license, with
a **Copy for support** block to paste into a support request
(`elpanctl server about` on the command line).

## What the bare hostname serves

`https://<server hostname>/` is not the admin app and doesn't redirect to
it: it serves a static splash page, and the server API under
`/api/v1`, the same API as on the admin host. See
[Server API](../integrations/server-api.md). The splash page, on the bare
hostname and on every bare IP address of the server, shows your name
and logo from [**Appearance**](../operations/appearance.md), or Elpan's, and a
badge with the license's status; the signed statement behind it is
at `/.well-known/elpan/license`
([The public attestation](../operations/license.md#the-public-attestation)).

---
title: Hosting providers
description: "A hosting provider, what other control panels call a reseller, allocates hosting services from your server under its own name, within an allowance you give it; every account belongs to one. The provider panel, by default at provider.<server hostname>, a provider's pages in the admin app and what only you do on them, creating a provider, its staff users and their setup links, signing in as a staff user, its API keys, what it is told about its accounts, and the license."
sidebar:
  order: 0
---


A *hosting provider* (a *provider* for short; what other control panels
call a reseller) is a customer of yours that allocates hosting services
from your server under its own name: to customers of its own, or within
its own organization. It owns accounts,
creates and manages them within the [allowance](./allowance.md) you give
it, and can put its own brand, hostnames and nameservers in front of them
([White label](./white-label.md)). It has no access to the server itself:
the server's settings, other accounts and the server's own services are
never a provider's.

Every account belongs to exactly one provider. Your own customers'
accounts belong to the [default provider](./default-provider.md), which
the server made for them and which works like any other.

There is one level. A provider cannot create providers.

| | Who | Where |
| --- | --- | --- |
| **You** | Create providers, set their allowance and permissions, suspend, terminate and move them. | **Accounts** › **Hosting Providers** in the admin app; `elpanctl provider …` |
| **The provider's staff users** | Manage its accounts, plans, brand and keys. | The provider panel, by default `https://provider.<server hostname>/`, and its API |
| **The provider's customers** | Hold the accounts. | The account panel: the server's, or the provider's own hostname |

The provider's side is in the
[provider docs](docset:provider/), written for its staff;
send them there.

## The provider panel

The provider panel is a panel of its own, by default on
`provider.<server hostname>`. Every server has it, with its DNS records and
certificate, as it has the admin app, by default on
`admin.<server hostname>`; an upgraded server gets it at the upgrade. It is
the **Provider Panel** service of the server ([Hosts and
services](../dns-and-addresses/hosts-and-services.md)), and its sign-in
pages are behind the same [browser
verification](../websites/browser-verification.md#the-panels-sign-in-pages)
as the admin app's.

Staff users sign in there as admin users sign in to the admin app: a
password, passkeys, an authenticator app with backup codes, device
approval. Each staff user chooses their own second step: the server has no
second-step policy for them.

## Create a provider

**Accounts** › **Hosting Providers** › **Create provider** asks for the
provider's name and its first staff user:

```
elpanctl provider create <name> <username> [--accounts=<n>] [--storage=<size>] [--domains=<n>] [--mailboxes=<n>] [--allow-ip=<address or network>]... [--with-password | --password]
```

- **The name** is a lowercase handle: a letter, then up to 31 lowercase
  letters, digits and hyphens, not ending with a hyphen (`palawan`,
  `bromo-hosting`). Its staff and its customers never see it; you, the
  command line and the API address the provider by it. It is never given
  to another provider, even after this one is terminated.
  `provider edit <name> --rename=<new>` renames it. `create` is not a
  provider's name.
- **The first staff user** is a username unique across every provider's
  staff users.
- A new provider has no limits and every permission. Set its allowance
  before you hand it over, on its page or with the options of
  `provider edit` ([Allowance and permissions](./allowance.md)).

In the admin app, creating a provider and everything that gives a staff
user a credential asks you to confirm your identity first, as the admin
users' page does.

```
elpanctl provider list [--all]
elpanctl provider view <name>
```

`provider view` shows the allowance beside what the provider uses, its
permissions, address groups and staff users. `--all` lists the terminated
providers too.

## A provider's pages in the admin app

**Accounts** › **Hosting Providers** lists the default provider first, then
the others. A provider's page, by default
`https://admin.<server hostname>/providers/<name>/`, has the same tabs and
pages its staff see on the provider panel, and you can do on them what its
staff can: create and manage its accounts, plans and staff users, add and
remove its hostnames, nameservers and mail sender, set its brand, answer its
customers' sign-in help requests. You cannot make one of its API keys, which
belong to the staff user who makes them.

What only you do is on the same pages, and its staff see none of it:

- **Overview**: the **Status** section with **Rename**, **Suspend** with a
  reason, **Unsuspend**, **Make default** and **Terminate**; **Edit** on
  the allowance and the per-account ceilings; the **Permissions** and
  **Shared IP Address Groups** sections ([Allowance and
  permissions](./allowance.md)).
- **Accounts**: **Move, suspend or terminate them all** ([Suspend,
  terminate and move](./suspend-terminate-move.md#terminate-a-provider)).
- **Staff Users**: **Sign in as** ([below](#sign-in-as-a-staff-user)).
- **An account**: its page is the one its staff see, with your actions and
  the server's side of it ([Accounts](../accounts/index.md#an-accounts-page)).

The provider's **Webhooks** are on the provider panel only.

## Staff users

The people who sign in to the provider panel for the provider. You manage
them on the provider's **Staff Users** tab, and the provider's staff manage
each other on the provider panel.

```
elpanctl provider user list <name>
elpanctl provider user add <name> <username> [--allow-ip=<address or network>]... [--with-password | --password]
elpanctl provider user set-password <name> <username> --password
elpanctl provider user reset-credentials <name> <username>
elpanctl provider user reset-mfa <name> <username>
elpanctl provider user remove <name> <username>
```

A new staff user gets a *setup link*, as a new admin user does: a single-use
link, by default to `https://provider.<server hostname>/r/<code>`, with a
PIN for a hand-off over the phone, shown once (on the provider's page, or in
the command's output). The staff user opens it and sets their own password,
passkey and authenticator app. `--with-password` makes a password and prints
it instead; `--password` asks you for one.

`--allow-ip` limits where the staff user may sign in from, as
[allowed addresses](../admin-access/allowed-addresses.md) do for an admin
user. It is set when the staff user is made. A provider API key does not
follow its staff user's list, as a server API key does not follow its
admin user's.

`reset-credentials` removes the password, passkeys, authenticator app and
devices, ends the sessions, and gives a new setup link: use it for a staff
user who lost access. `reset-mfa` removes only the authenticator app and
the trusted devices. A provider may be left with no staff user: you then
manage it on its pages in the admin app.

A staff user who cannot sign in finds the same advice on the provider
panel's **Can't sign in?** page: another staff user or you can reset their
credentials.

## Sign in as a staff user

**Sign in as**, on a staff user's row of the **Staff Users** tab, opens the
provider panel in a new window, signed in as that staff user, to see what
the provider sees. On the command line:

```
elpanctl provider user impersonate <name> <username>
```

prints a URL that works once, within two minutes.

Such a session asked for no password, so it cannot confirm "it's you":
it cannot manage staff users or change credentials. It does not count as
the staff user's own sign-in. The staff user's rows in the
[Auth Log](../admin-access/auth-log.md) name the admin user, or the server
API key, that opened it. Neither works while the provider is suspended or
terminated.

## API keys

A provider can make API keys on the provider panel, for its billing system
and scripts, while its **API keys** permission is on. A key, `erpat_…`,
acts as the staff user who made it, on the provider's own accounts only,
and is deleted with that staff user. You see and revoke them on the
provider's **API Keys** tab:

```
elpanctl provider key list <name>
elpanctl provider key revoke <name> <id>
```

A revoked key stops at once. Every key of the provider is refused while the
**API keys** permission is off or the provider is suspended or terminated.
What a key can do is in
[API keys and the provider API](docset:provider/automation/api-keys-and-provider-api)
in the provider docs.

## What the provider is told

The provider is its customers' first line of support. Beside your own
notices, the devices of its staff users with alerts on get a push
notification when one of its accounts asks for
[help signing in](../accounts/sign-in-help-requests.md), when the outgoing
mail of one of its accounts is held in the
[quarantine](../mail/outgoing-quarantine.md) (by you or a rule), and when
one of its webhook endpoints is disabled. It answers sign-in help requests
on its own panel; you still see and can answer every request.

Its own webhook endpoints get the events about its accounts
([Webhooks](../integrations/webhooks.md#a-providers-endpoints)).

## What you see of a provider's work

- **The Auth Log** has the staff users' sign-ins and credential changes,
  under the subject **Provider staff user**, and the account sign-ins a
  provider opened by signing in as an account, naming the staff user or
  key ([Act in an account](../accounts/acting-in-an-account.md#what-is-recorded)).
- **An account's suspensions** say who placed each one
  ([Suspend, terminate and move](./suspend-terminate-move.md#suspension-holds)).
- **The account list** has a **Provider** column and filter;
  `account list --provider=<name>` lists one provider's accounts.

## The license

A provider's accounts are accounts: they count against the server's
[license](../operations/license.md) like any other, domains and mailboxes
included. Providers themselves are not counted, and every edition has
them.

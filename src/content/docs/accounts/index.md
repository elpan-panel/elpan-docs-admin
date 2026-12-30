---
title: Accounts
description: "What a hosting account is on the server, the Accounts screen and an account's page, creating one, its setup link, and the commands that list, inspect and repair accounts."
sidebar:
  order: 0
---


An *account* is one hosting account on the server: the thing an account
holder signs in to, and the owner of everything they host. The server knows
nothing about the holder as a person. It knows the account, its username,
and what the account owns.

## What an account is

On the host, an account is three Unix users and a directory tree:

| On the host | What |
| --- | --- |
| `<username>` | The main user. SSH, cron jobs, the terminal and the files of the account run as it. |
| `<username>-www` | Runs the account's websites and PHP. |
| `<username>-mail` | Owns the mailboxes. |
| The base directory, `/home/<username>` by default | Holds `home/` (the home directory), `mail/` (the mailboxes) and `log/`. |

In the panel, the account owns its services (DNS zones, websites, mail), its
domain users (the mailboxes), its databases, its API keys and its
webhooks. Deleting the account deletes all of it; see
[Suspend, terminate and delete an account](./suspend-terminate-delete.md).

Every account belongs to one of the server's
[Shared IP Address Groups](../dns-and-addresses/shared-ip-address-groups.md),
whose addresses are the account's public addresses. It also has a private IP
address of its own, used by its own services on the host.

The username is the system user name: a lowercase letter followed by up to
15 lowercase letters or digits, 16 characters at most, and it cannot be
changed. The username of a deleted account can never be used again, by
anyone.

Every account belongs to exactly one [hosting
provider](../providers/index.md): your own customers' to the server's
[default provider](../providers/default-provider.md), the others to the
provider that sells them hosting. You manage every account; the
provider's staff manage its own, within its allowance. The holder signs
in at the provider's panel, under the provider's brand, when the provider
has one ([White label](../providers/white-label.md)).

## The Accounts screen

**Accounts** › **Accounts** lists every account with its status, its
domains, its **Provider** and when it was created, and filters by
**Username**, by **Domain** or by provider. **Create Account** creates one
for the default provider; **Deletions** opens the history and settings of account
deletions; **Held** lists the accounts held still for a move ([Account
moves and holds](./account-moves-and-holds.md)).

An account's status is one of:

| Status | Meaning |
| --- | --- |
| **Active** | The account signs in and all of its services run. |
| **Suspended** | Disabled at every level, nothing deleted. Reversible. |
| **Pending deletion** | Terminated: disabled, frozen, and waiting for its deletion. |
| **Being deleted** | A deletion is running. One-way. |

## An account's page

Select a username to open the account (by default at
`https://admin.<server hostname>/accounts/<id>`), under its provider in the
breadcrumb. Its **General** tab is the account's page that the provider's
staff see, with your actions and the server's side of the account beside
theirs; they see none of yours. The page has these tabs:

- **General**: the **Status** with its actions (**Suspend**,
  **Unsuspend**, **Terminate**, **Restore**, and your **Delete now**) and
  each suspension with who placed it and why; the **Provider**, with
  **Move** ([Suspend, terminate and
  move](../providers/suspend-terminate-move.md#move-an-account));
  **Signing In**, with **Sign in as**, **Set password** and **Setup
  link**; the [Limits](./limits.md), with **Edit**, and the hosting plan
  the account follows; and the server's side: the account on the server,
  its public and private IP addresses, its deletion.
- **Domains**: the account's DNS zones, and **Add Domain**; the domains its
  holder asked to add, and its domain removals. See
  [Domains](./domains.md) and [Domain Claims](./domain-claims.md).
- **AI Usage**: what the account's AI cost each month. See [AI
  Usage](../ai-features/ai-usage.md).
- **ACME**: the account holder's own ACME client accounts, for a commercial
  CA that gives them External Account Binding credentials. The server still
  issues the account's certificates through its own ACME account; see
  [ACME Client Accounts](../certificates/acme-client-accounts.md).
- **Outgoing Queue**: the account's mail that the server has not delivered
  yet. See [Outgoing Mail Queue](../mail/outgoing-mail-queue.md).
- **AI Site Builder**: the account's [allowance and
  credits](../ai-features/site-builder/allowance-and-credits.md), and grants.

An open request for help signing in shows as a banner on every tab; see
[Sign-in Help Requests](./sign-in-help-requests.md).

The same information on the command line:

```
elpanctl account list [--username=<part>] [--domain=<part>] [--plan=<name>] [--status=<status>] [--provider=<name>]
elpanctl account view <username>
```

`account list` gives the ID, username, status, provider, hosting plan and
domains of every account, or of those the options select: `--username` and
`--domain` take a part of the name, `--status` is `active`, `suspended`,
`pendingdelete` or `purging`, and `--provider=<name>` lists one provider's
(`--provider=server` your own customers'). `--plan` names a plan of that
provider, or of your own without `--provider`. `--format=json` adds each
account's storage, its limit and its use when it was last measured. The
command reads the accounts from the panel a page at a time, and `--limit`
and `--offset` ask for one page only.
`account view` shows one account in full: its status and domains, every
limit (`limits`), its IP address group and addresses, its private address,
its directories and Unix users, whether it is passwordless, its locale and
time zone, the current resource usage (`usage`, sizes in bytes) and how
much of the AI budget is left (`aiBudget`, in tokens).

## Create an account

**Accounts** › **Create Account** creates an account of the default
provider; **Create Account** on another provider's **Accounts** tab
creates one of that provider. The form asks for the username, optionally
a domain, and the account's limits, filled in with the defaults or taken
from a [hosting plan](./hosting-plans.md). `account create` takes the
username and, optionally, the provider (the default without it), the ID
of the shared IP address group and any limit `account edit` takes:

```
elpanctl account create <username> [--domain=<domain>] [--ip-address-group=<group ID>] [--provider=<name>] [--plan=<plan> | --<limit>=<value>...]
```

The account is held to its provider's allowance unless you go beyond it
(**Beyond the allowance**, `--exceed-allowance`); the default provider has
no limits unless you set some. Without a group named, it goes on the
provider's default address group, or the server's first one when the
provider has none ([Allowance and
permissions](../providers/allowance.md)). The memory
limit comes from the host's sizing profile; every other limit is the panel's
default ([Limits](./limits.md)). A domain (**Domain**, `--domain`) is
created with the account, with its website, mail and sign-in, and counts
against the provider's domains. Without one,
add one next, from the account's **Domains** tab or with `service domain
create`.
[Create an account](../getting-started/create-an-account.md) walks through
the whole sequence.

### The setup link

A new account has no password. The panel issues a single-use *setup link*
instead, and shows it once: in the admin app, on the new account's page;
after `account create`, in the command's output (`setupLink`;
`--format=json` for a script). The link opens a page where the account holder sets
their own password or passkey, so nobody but them ever knows a credential of
theirs.

The link comes in two forms, both shown together: a one-click URL, and a
claim page with the username and an eight-digit PIN, for a hand-off over the
phone. A link is valid for seven days, and issuing a new one invalidates the
previous one.

What the account holder does with the link is in the account docs:
[Your setup link](docset:account/getting-started/your-setup-link).

:::note[No password is stored]
The panel stores no password. Whether an account has one is read from the
host's shadow file, which is why `account view` can say whether the
account is passwordless but never show a password.
:::

## Reset an account's credentials

When an account holder cannot sign in, give them a new setup link.
**Setup link** in the account's **Signing In** section and `account
reset` do the same thing:

```
elpanctl account reset <username>... [--yes] [--format=table|tsv|jsonl|json]
```

The current password stops at once, every session and remember-me cookie
ends, and the account stays passwordless until the holder completes the
setup page. `account reset` takes several usernames and resets none of them
if one is unknown or not active. It asks before it resets (off a terminal,
`--yes` answers), and prints a row per account: the username, the setup
link, the PIN and when the link expires (`--format=json` adds the claim
page's URL).

`account reset-password` is the recovery path:

```
elpanctl account reset-password <username> [--yes]
```

It asks, sets a generated password and prints it once. Prefer `account
reset`, which hands the holder a link rather than a password in clear
text.

Both commands and **Setup link** are refused while the account is
suspended or terminated; see
[Suspend, terminate and delete an account](./suspend-terminate-delete.md#what-a-disabled-account-loses).
How the request from the holder's side reaches you, and how to confirm it
came from them, is in [Sign-in Help Requests](./sign-in-help-requests.md).

## Repair an account

```
elpanctl account refresh <username or UUID>
```

re-applies the account's configuration on the host: its Unix users and
directories, its limits, and, from its current status, its websites, mail
gates, DNS zones and database logins. Run it when the host has drifted from
what the panel holds. It changes nothing in the panel's own records. The refresh commands are described in
[elpanctl](../getting-started/elpanctl.md).

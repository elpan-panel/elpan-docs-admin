---
title: Hosting Plans
description: "Named sets of account limits. Every plan is a provider's, yours the default provider's; creating an account on a plan, which plans an account may follow, what changing a plan does to its accounts, what an edit of one account does, offering a plan to other providers, a provider's plans switched off, deleting a plan, and the plan commands and --plan."
sidebar:
  order: 2.5
---

A *hosting plan* is a named set of account [limits](./limits.md), such as
"Basic" or "Business 20". An account on a plan takes every limit of the
plan, and follows it: change the plan, and its accounts change with it.
Plans are optional; an account can always have limits of its own.

Every plan belongs to a provider, as every account does. Yours are the
[default provider](../providers/default-provider.md)'s: **Accounts** ›
**Hosting Plans** opens its **Plans** tab. Another provider's are on the
**Plans** tab of its page, where you and its staff make and change them.
A plan's name is unique per provider, so the default provider and another
can both have a "Basic".

```
elpanctl plan list [--provider=<name>]
elpanctl plan view <name> [--provider=<name>]
elpanctl plan create <name> [--provider=<name>] [--offered-to-providers] [--<limit>=<value>]...
elpanctl plan edit <name> [--provider=<name>] [--rename=<new>] [--offered-to-providers[=off]] [--unset=<limit>]... [--<limit>=<value>]...
elpanctl plan apply <name> [--provider=<name>]
elpanctl plan delete <name> [--provider=<name>]
```

Without `--provider` a command acts on the default provider's plans. The limits are the
options of `account edit` (`--storage-limit=20Gi`, `--memory-limit=2Gi`, …).
A form in the admin app sets every limit, starting from the server's
defaults for a new account; on the command line a limit left out of a plan,
or taken out with `--unset=<limit>` (`--unset=memoryLimit`), gives the
server's default for a new account when the plan is applied.

A plan can also say [how often its accounts are backed
up](../backups/schedule.md#for-the-accounts-of-a-hosting-plan) and how many
snapshots are kept. That is no limit: an account off the plan follows the
server's default again.

## Put an account on a plan

**Hosting plan** on the **Create Account** form and on the account's
**Edit** page, or `--plan` on the command line:

```
elpanctl account create <username> --plan=<plan> [--domain=<domain>]
elpanctl account edit <username> --plan=<plan>
elpanctl account edit <username> --plan=
```

The account takes the plan's limits; a plan and limits of its own in the
same command are refused. `--plan=` takes the account off its plan and
leaves its limits as they are. The name is the account's provider's own
plan first, then one offered to other providers. `account view` shows the
plan the account follows.

An account follows a plan of its own provider or one offered to other
providers, never another provider's plan that is not offered: that holds
for your own customers' accounts too, which follow the default provider's
plans. The form lists only the plans the account may follow. A provider's
staff choose among the same plans, as far as its
[permissions](#when-a-providers-plans-are-switched-off) allow.

## Change a plan

**Edit** in the plan's **Limits** section, or `plan edit`. When the limits
change, the panel gives them to every account on the plan in the
background, a page of accounts at a time; the plan's **Applied to its
accounts** section shows the run and its result. Terminated accounts are
skipped: they are frozen.

A provider's accounts are checked against its
[allowance](../providers/allowance.md) first, per provider: when all of
that provider's accounts on the plan fit, they all change; when one does
not, none of them change, and the result names the provider and an account
that did not fit. There is no going beyond the allowance here. Make room
(a larger allowance, or a smaller plan), then **Apply again** or `plan
apply`, which gives every account on the plan its limits again.

Limits that the plan's own provider's accounts on it would not fit are
refused when you save, with what is missing, and the plan stays as it was.

:::caution[An offered plan reaches the providers' accounts]
Raising an offered plan that other providers use raises their accounts
too, within each provider's allowance. A provider whose allowance does not take
the new limits keeps the old ones on all its accounts on that plan, while
the others change.
:::

## Change one account

An edit that changes one of an account's limits takes the account off its
plan: it keeps the limits it then has, and the plan's later changes no
longer reach it. Its backups follow the server's default schedule. Putting it back on the plan, or on another, gives it that
plan's limits again. The same happens through the server API and a
billing system: a WHMCS product on a plan sends only the plan's name, and
a limit sent beside it takes the account off
([Billing systems](docset:fleet/billing-systems#whmcs)).

A move to another provider takes an account off a plan that the new one
may not follow ([Suspend, terminate and
move](../providers/suspend-terminate-move.md#move-an-account)).

## Offer a plan to other providers

**Offered to other providers** (`--offered-to-providers`) lets the other
providers put their accounts on a plan, if their **Use plans other
providers offer** permission is on. Any provider's plan can be offered,
the default provider's included, and only you decide it. The other
providers' staff see the plan's limits and how many of their own accounts
are on it, and cannot change it.

## When a provider's plans are switched off

A provider's **Its own hosting plans** and **Use plans other providers
offer** [permissions](../providers/allowance.md#the-permissions) decide
which plans its staff may use. Turning one off changes no account: its
accounts on such a plan keep the plan and its limits. From then on the
provider cannot make, change, apply or choose its own plans (the first
permission), or choose the offered ones (the second), on the provider
panel or in its API, and is told that you turned them off. You still can: `plan apply --provider=<name>`, and
putting its accounts on its plans, work as before. Turning the permission
back on gives the provider its plans back as they were.

## Delete a plan

**Delete** on the plan's page, or `plan delete`. Its accounts keep the
limits they have and follow no plan. Terminating a provider deletes its
plans the same way.

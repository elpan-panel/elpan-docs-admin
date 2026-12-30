---
title: Allowance and permissions
description: "What a provider may give its accounts. The pools (accounts, storage, bandwidth, domains, mailboxes) and overselling, the per-account ceilings, the shared IP address groups, the five permissions and what turning one off does, where the allowance is checked, going beyond it, and what happens at the limit; the default provider's allowance included."
sidebar:
  order: 2
---

The *allowance* is what you give a provider: pools that all its accounts
share, and the most it may give any one account. The *permissions* switch
off parts of the provider panel. Both are on the provider's **Overview**
tab, each section with **Edit**, and in `provider edit`:

```
elpanctl provider edit <name> [--accounts=<n>] [--storage=<size>] [--bandwidth=<rate>] [--overselling[=off]] [--max-storage=<size>] [--max-memory=<size>] … [--api-keys=off] …
```

Every value is optional, and empty means no limit (`--max-memory=`), except
for [the staff's AI Assistant](#the-staffs-ai-assistant), where it is off. A new
provider has no limits and every permission. `elpanctl help provider edit`
lists every option.

## The pools

| Pool | Counts | Option |
| --- | --- | --- |
| **Accounts** | The accounts it owns, whatever their status: active, suspended or pending deletion. | `--accounts` |
| **Storage** | The sum of its accounts' storage limits; with **Overselling**, what they use. | `--storage`, `--overselling` |
| **Bandwidth** | The sum of its accounts' [bandwidth limits](../operations/bandwidth.md#limit-an-accounts-bandwidth); with **Overselling**, what they transfer. | `--bandwidth`, `--overselling` |
| **Domains** | The domains on all its accounts. | `--domains` |
| **Mailboxes** | The mailboxes on all its accounts. | `--mailboxes` |

The storage pool is a [size](../accounts/limits.md#sizes), such as `500Gi`.
Accounts, domains and mailboxes are counted live. The accounts pool is a
hard cap, overselling or not.

**Storage without overselling** counts what the provider has promised: the
storage limits of its accounts, added up. Every account of such a
provider needs a storage limit, and one without is refused. An account
that you left without a limit (by going beyond the allowance, or by moving
it in) fills the pool, and the provider's page counts it under **Accounts
without a storage limit**.

**Storage with overselling** counts what its accounts use, as last
measured. The provider may then give an account any storage limit up to
the per-account ceiling, and new accounts are refused once the use reaches
the pool.

**Bandwidth** is one period, such as `fixed:1T/P1M`, 1 TB each calendar
month. Without overselling, limits with other periods are converted by what
they let through in the long run, and an account without a bandwidth limit
fills the pool. With overselling, the pool fills with what the accounts
transfer in its period. Used up, it refuses new accounts and stops none; you
get an email at the server's `root` address.

:::note[No pooled CPU or memory]
Memory, CPU, processes and IO weight have no pool: the kernel limits each
account on its own, so they are bounded by the per-account ceilings.
:::

## The per-account ceilings

The most the provider may give one account: **Storage per account**,
**Bandwidth per account**, **Memory per account**, **CPU quota per account**, **Processes per
account**, **IO weight per account**, **Mailing lists per account**,
**Webhook endpoints per account**, **Domain limit per account**,
**Mailboxes per account**, the
script-mail and webhook delivery rates, the AI cost budget, **AI Site
Builder allowance per account**, **AI Site Builder starting credits per
account (tokens)**, **Deployments per account**, **Deploy run time limit
per account (minutes)** and **Deployment previews per account**
(`--max-deployments`, `--max-deploy-run-minutes`, `--max-deploy-previews`),
**Application servers per account** and **Application server idle time per
account (minutes)** (`--max-app-servers`, `--max-app-idle-minutes`);
and whether its accounts may have **Persistent services** and
**AI** at all. Without **AI**, its accounts have no AI Site Builder either
([Allowance and
credits](../ai-features/site-builder/allowance-and-credits.md#hosting-providers)).
Each limit is the account's limit of the same name
([Limits](../accounts/limits.md)).

Where a ceiling is set, an account of the provider must have that limit:
"no limit" is more than any ceiling. Rates are compared by how much they
let through in the long run, so a ceiling of `100/PT1H` admits
`50/PT1H/300`, burst included, and refuses `200/PT1H`. The bandwidth limit and the AI Site
Builder allowance are also compared by the most one spend can take, a
window's amount or a bucket's burst
([Allowance and credits](../ai-features/site-builder/allowance-and-credits.md#hosting-providers)).

**Domain limit per account** caps how many domains an account's holder may
hold to add one more themselves ([Domain
Claims](../accounts/domain-claims.md)). A provider whose customers should
add their own domains needs it above 0, and your server needs domain
self-service on.

## The staff's AI Assistant

**AI budget for its staff** (`--staff-ai-rate`) gives the provider's staff
the AI Assistant in the provider panel, and is the most they may spend on
it, all together. `fixed:5000000/P30D` is 5 MTOK ($5) every 30 days, in the
notation of an [account's AI cost
budget](../ai-features/ai-assistant.md#the-budget). Your server pays for it;
[AI Usage](../ai-features/ai-usage.md) shows what it cost.
Empty, the staff have no assistant, and there is no unlimited budget.

It also needs **AI Assistant for administrators and hosting providers** to
be on, on the [AI models](../ai-features/ai-models.md) page. It is apart from
**AI** and the AI cost budget among the ceilings above, which are about the
provider's accounts: a provider can have either without the other.

The assistant reads only what the provider's staff can see in their panel,
and a change it proposes is applied by the staff member, within the
allowance and the permissions.

## Shared IP address groups

The **Shared IP Address Groups** section names the groups the provider's
accounts may be on, and its default (`--ip-address-group`, repeated, and
`--default-ip-address-group`). With none named, any of the server's. A new
account of the provider goes on its default unless the provider's API
names another allowed group. To give a provider addresses of its own, make
a group of them and allow only that one ([Shared IP Address
Groups](../dns-and-addresses/shared-ip-address-groups.md)).

## The permissions

| Permission | Option | Off |
| --- | --- | --- |
| **Its own hosting plans** | `--own-plans` | It cannot make, change, apply or choose plans of its own, and is told why ([Hosting Plans](../accounts/hosting-plans.md#when-a-providers-plans-are-switched-off)). |
| **Use plans other providers offer** | `--offered-plans` | It cannot put accounts on the plans offered to other providers, and is told why. |
| **Sign in as its accounts** | `--sign-in-as-accounts` | It cannot sign in to its customers' panel as them. |
| **Its own hostnames** | `--own-hostnames` | It cannot add hostnames or nameservers, and those it has are not used. |
| **API keys** | `--api-keys` | Its API Keys page is gone and every key it has is refused. |

All five are on for a new provider. A permission that is off hides the
action on the provider panel and refuses it in its API.

The **Permissions** section also holds **Its customers see the product**
(`--customers-see-product`), which is not about the provider panel but
about what the provider's customers see ([White
label](./white-label.md#its-customers-see-the-product)). Turning a plans
permission off changes no account: those on such a plan keep it and its
limits, and you can still apply it.

:::caution[Turning off its own hostnames moves its customers]
With **Its own hostnames** off, the provider's customers go back to the
server's account panel (by default `control.<server hostname>`), where they
still see the provider's brand once signed in, and their zones are delegated back to the server's nameservers.
Customers who were signing in at the provider's hostname must now sign in at
the server's, their passkeys made there don't work at the server's, and
their domains' delegation check reports the change; turning it back on moves
them again. While the provider has a control panel hostname, its
**Permissions** form says how many of its accounts have passkeys. See [White
label](./white-label.md).
:::

## Where it is checked

The allowance is checked whenever an account of the provider would grow,
whatever the path:

- **The provider's own paths**: the provider panel and its API, so also its
  own WHMCS. It can never go beyond its allowance.
- **The holder's own paths**: a domain claimed or moved in, and a mailbox
  made in the account panel, its API or its MCP tools. They are refused in
  the holder's words, without the provider's numbers: "Your hosting
  provider's plan has no room for another domain."
- **Your paths**: creating or editing an account of the provider, and
  moving an account in. They are refused with what the allowance does not
  take and what is left, unless you go beyond it. This holds for the
  [default provider](./default-provider.md) too: once you give it an
  allowance, your own account creations are checked against it.
- **A plan re-applied to its accounts**, whoever changed the plan: all of
  the provider's accounts on it change, or none
  ([Hosting Plans](../accounts/hosting-plans.md#change-a-plan)).

Only creating and raising are refused. A limit lowered, or left as it was,
passes even if the account is over a ceiling, and an account over a pool
keeps running. Lowering the allowance below what the provider uses refuses
only what would add to it.

:::note[Nothing is suspended at the limit]
A provider over its allowance, by overselling or because you went beyond
it, keeps every account running. New accounts and higher limits are
refused until it is back under. Suspending a provider's customers for a
quota would take them down for a matter between you and the provider.
:::

The provider's staff are told on their devices when its accounts, storage,
domains or mailboxes pass 80 % and 95 % of the allowance, each once until it
falls back. You are not told: the provider's page shows the use.

### Go beyond the allowance

You are not bound by a provider's allowance. On the account forms and the
**Move** page, **Beyond the allowance** saves what the allowance refuses;
on the command line and in the API it is `--exceed-allowance`
(`exceedAllowance`):

```
elpanctl account create <username> --provider=<name> --exceed-allowance [--<limit>=<value>]...
elpanctl account edit <username> --storage-limit=50Gi --exceed-allowance
```

The provider's page then shows the overrun. Adding a domain to an account
of the provider from its **Domains** tab is not checked at all: the domain
counts against the pool from then on.

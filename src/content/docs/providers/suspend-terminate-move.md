---
title: Suspend, terminate and move
description: "Suspending a provider and how its suspension combines with an account's own, the suspension holds and who can lift each, terminating a provider (never the default one) and the bulk actions on its accounts, and moving an account between providers."
sidebar:
  order: 3
---

A provider's accounts can be suspended for three reasons at once: you
suspended the account, the provider suspended it, or the provider itself is
suspended. Each reason is kept apart, so lifting one never lifts another.
Terminating a provider is refused while it owns accounts: you decide
first what becomes of them. The [default
provider](./default-provider.md) is never terminated while it is the
default.

## Suspension holds

An account's suspension is a set of *holds*. The account is suspended
while any hold remains, and each records who placed it, when, and why:

| Hold | Placed by | Lifted by |
| --- | --- | --- |
| **Suspended by the server administrator** (`operator`) | You: the admin app, the server API, your WHMCS | You |
| **Suspended by the provider** (`provider`) | The provider: its panel, its API, its own WHMCS (your WHMCS too, when it uses a key of the default provider) | The provider, or you |
| **The provider is suspended** (`provider-suspended`) | Suspending the provider, on each of its accounts | Unsuspending the provider |

The account's page lists them in its **Status** section, and `account
view` in `suspensionHolds`. What a suspended account loses is the same
whatever the hold ([Suspend, terminate and delete an
account](../accounts/suspend-terminate-delete.md)).

- **Your unsuspend** lifts your hold and the provider's, and leaves
  the provider's suspension: the account stays suspended until its
  provider is unsuspended.
- **The provider sees your hold**, and that of its own suspension, as the
  server administrator's, without who placed it or why, and cannot lift
  either.
- **A terminated account keeps its holds**, so a restore brings it back
  suspended, with the holds that still apply. When none still applies, it
  comes back with your hold.

Give a reason when you suspend: it is kept with the hold.

```
elpanctl account suspend <username> --reason="Abuse report 2026-0412"
```

## Suspend a provider

**Suspend** in the **Status** section of the provider's **Overview** tab,
with a reason:

```
elpanctl provider suspend <name> [--reason=<text>]
elpanctl provider unsuspend <name>
```

A suspension of the provider:

- refuses its staff users' sign-ins, and ends their open sessions at their
  next request;
- refuses its API keys, so its own billing system stops too;
- places `provider-suspended` on every account it owns, in a background
  job: a provider with many accounts takes a while.

**Unsuspend** removes `provider-suspended` only. An account that you or the
provider suspended stays suspended.

:::tip[Its hostnames keep working]
The provider's own hostnames, brand and nameservers stay in place while it
is suspended, so its customers' zones keep their delegation and come back
as they were.
:::

## Terminate a provider

**Terminate** is refused while the provider owns accounts, and an account
pending deletion is still its own until it is deleted. For the default
provider it is not offered at all: make another provider the default
first ([The default provider](./default-provider.md)). Decide first what
becomes of them: on the provider's **Accounts** tab, **Move, suspend or
terminate them all**:

| Action | What it does |
| --- | --- |
| **Move them** | To another provider, the default one offered first. Only the owner changes. Those the receiving allowance does not take stay, unless you choose **Move every account**. |
| **Suspend them** | Your own hold on each, with the reason. They stay suspended until you unsuspend them, whatever becomes of the provider. |
| **Terminate them** | Each starts its deletion, with the server's [grace period](../accounts/suspend-terminate-delete.md#the-grace-period-and-automatic-deletion). |

```
elpanctl provider accounts move <name> --to=<provider> [--exceed-allowance]
elpanctl provider accounts suspend <name> [--reason=<text>]
elpanctl provider accounts terminate <name>
```

`--to` names the provider they move to, `server` for your own. The
action runs in a background task, one at a
time per provider. The **Accounts** tab shows it running and then what it
did: how many accounts were done, left and refused. `elpanctl` follows the
task to its end ([Long jobs](../getting-started/elpanctl.md#long-jobs)).

:::caution[Terminated accounts hold the provider until they are deleted]
After **Terminate them**, the provider still owns its accounts until their
deletion runs, at the end of the grace period or when you delete them
yourself. Only then can the provider be terminated. To end the provider
sooner, move the accounts instead.
:::

Once the provider owns nothing:

```
elpanctl provider terminate <name>
```

:::danger[Terminating a provider is final]
This is not like terminating an account, which can be undone. Terminating a
provider removes the provider's staff users, API keys, plans, hostnames,
nameservers, mail sender and webhook endpoints, with their certificates.
A terminated provider cannot be brought back, and its name is never given
again.
:::

## Move an account

The **Provider** section of an account's page has **Move**, to another
provider; to make an account one of your own, move it to the default
provider:

```
elpanctl account edit <username> --provider=<name> [--exceed-allowance]
```

A move changes the account's owner and nothing in it: its domains,
services, data, limits and sign-in stay. A move to a provider is checked
against the receiving allowance, which you may go beyond
([Allowance and permissions](./allowance.md#go-beyond-the-allowance)); the
default provider's has no limits unless you set some. What follows the new owner:

- **Its staff.** The receiving provider manages the account from then on,
  and it counts against that provider's allowance.
- **Its suspension.** Moved to a suspended provider, the account is
  suspended with it; moved away from one, that hold is lifted. Your holds
  and the provider's own stay.
- **Its plan.** An account leaves a plan that the new provider is not
  allowed to use: one of the old provider's own that is not offered to other
  providers. Its limits stay ([Hosting
  Plans](../accounts/hosting-plans.md)).
- **Its panel and brand.** The holder signs in at the new owner's panel,
  under its brand ([White label](./white-label.md)).
- **Its nameservers.** When the old and new owner's nameservers differ,
  the account's zones are delegated to the new ones.

:::caution[A move can change where the holder signs in, and its delegation]
When the account's panel or nameservers change, tell the holder before
you move it: they sign in at the new panel from then on, a passkey made at
the old one does not work there, and their domains' delegation check
reports a mismatch until they change the nameservers at their registrar.
The **Move** page warns about the nameservers, and, when the account has
passkeys, about the owners whose panel is elsewhere; `account edit
--provider` and the server API do not.
:::

---
title: The default provider
description: "Every account belongs to a hosting provider, your own customers' to the server's default provider, server. What it is, what sets it apart (it cannot be terminated), making another the default, support staff for your own customers, a least-privilege key for your own WHMCS, and your own customers' brand."
sidebar:
  order: 1.5
---

Every account belongs to exactly one hosting provider. Your own
customers' accounts belong to the server's *default provider*, made with
the server and named `server`. An account created without naming a
provider goes to it: from **Accounts** › **Create Account** in the admin
app, `elpanctl account create` without `--provider`, your WHMCS with a
server API key, and an import. A hosting plan made without naming a
provider is its plan too.

If you host only your own sites, there is nothing to do here.

It is a provider like any other: it has an allowance and permissions,
staff users, API keys, plans, hostnames, a brand, nameservers and a mail
sender, and can be suspended and renamed. A new one has no limits and
every permission, so nothing it does is refused until you set some. It is
first on **Accounts** › **Hosting Providers**, with a **Default provider**
badge, and `elpanctl provider list` marks it `default`.

The one thing that sets it apart: it cannot be terminated while it is the
default. To end it, make another provider the default first, with **Make
default** in the **Status** section of that provider's **Overview** tab,
or:

```
elpanctl provider edit <name> --default
```

Only an active provider can be made the default. The accounts of the one
before stay where they are; only the accounts created from then on
without a provider go to the new one.

:::caution[It is held to what you set on it]
Everything you set on the default provider applies to your own
customers' accounts. Suspending it suspends every one of them; an
allowance refuses your own account creations and raised limits too,
unless you go beyond it ([Allowance and
permissions](./allowance.md#go-beyond-the-allowance)), and your WHMCS
never goes beyond it.
:::

## Support staff for your own customers

The default provider's staff users manage your own customers' accounts on
the provider panel, by default `https://provider.<server hostname>/`,
without the admin app: create, change, suspend and terminate accounts, hand
over setup links, sign in as an account, answer sign-in help requests. They
see nothing else of the server. Add them on its **Staff Users** tab or with
`elpanctl provider user add server <username>` ([Staff
users](./index.md#staff-users)).

They are told what any provider's staff are told about its accounts: a
push to their devices with alerts on for a sign-in help request, mail
held in the quarantine and a disabled webhook endpoint
([What the provider is told](./index.md#what-the-provider-is-told)).
You still get your own notices. What they cannot do is yours: moving an
account, adding a domain to an existing account, deleting one before its
grace period ends, going beyond the allowance, and everything about the
server. Send them to the
[provider docs](docset:provider/), which are written for
them; the "server administrator" there is you.

## A key for your own WHMCS

Your WHMCS can sell your own customers' accounts with a key of the
default provider instead of a server API key with `all:readwrite`. Such a
key reaches your own customers' accounts and nothing else: not another
provider's accounts, not the server. It stops while the default
provider's **API keys** permission is off or the provider is suspended. To make one, give the billing system a staff
user of its own, since a key belongs to the staff user who made it and is
deleted with it:

```
elpanctl provider user add server whmcs
```

Open the setup link it prints, set a password, and on the provider panel,
signed in as that staff user, make the key under **Settings** › **API Keys**
with **Read and manage your accounts**. In WHMCS, the server's **Hostname**
is then the provider panel's (by default `provider.<server hostname>`) and
its **Access Hash** the key, `erpat_…` ([Billing
systems](docset:fleet/billing-systems#a-key-of-the-default-provider)).

| The key can | The key cannot |
| --- | --- |
| List and view your own customers' accounts; create one with its first domain | Add a domain to an existing account |
| Change an account's limits or plan, within the default provider's allowance | Go beyond the allowance |
| Suspend and unsuspend, as the provider: the hold is **Suspended by the provider**, which its staff and you can lift | Place or lift your own hold |
| Terminate and restore; the account is deleted at the end of the grace period | Delete an account at once |
| Issue a setup link, set a password, sign in as the account | Make the account's own API keys |
| Make, change, apply and delete the default provider's plans | Grant AI Site Builder credits or top-ups; create providers |

A Reseller product, which creates providers, AI Site Builder top-ups and
a domain added to an existing service still need a server key.

## Your own customers' brand

What your customers see is the default provider's white label, as for any
provider's customers ([White label](./white-label.md)). Its **Its customers
see the product** is on, so without a brand of its own they see the server's
name and logo from [**Appearance**](../operations/appearance.md), or the
product's if you set none.

If your customers may see the product's version and license on their About
page, setting the server's brand is enough. To hide those, turn **Its
customers see the product** off and set the brand on the default provider
too, since the server's no longer reaches them then.

Hostnames, nameservers and a mail sender of your own are on the default
provider's tabs; you can set them up in the admin app, or its staff in the
provider panel.

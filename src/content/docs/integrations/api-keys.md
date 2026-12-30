---
title: API Keys
description: Server API keys, the espat_ bearer tokens that act as an admin user. Creating one with server api-key create or on the API Keys page, the elpanctl profile, the two scopes, expiry, revocation, and why a key is not held to an IP allowlist.
sidebar:
  order: 2
---

A *server API key* is the credential of the [Server API](./server-api.md).
It is a bearer token, `espat_<id>_<secret>`, that acts as the admin user who
owns it: what that admin user may do, the key may do, within its scope. It is
the only credential the API accepts, and it is not held to its admin user's
allowed IP addresses; [Allowed addresses](../admin-access/allowed-addresses.md)
says why.
An AI client uses the same keys on the server's MCP server
([Connect an AI client](../ai-features/connect-an-ai-client.md)).

Keys are on **Integrations › API Keys** in the admin app, and in `elpanctl`
as the `server api-key` commands. The page lists every key of the server, whoever made
it; a key created on the page belongs to the admin user who created it, and
one created on the command line belongs to the admin user you name.

## Create a key

```bash
elpanctl server api-key create <admin-user> <name> [--scope=<scope>]... [--expires-at=<time>] [--profile-out=<file>]
```

- `<admin-user>` is the admin user the key acts as, by username or id. It
  must exist ([Admin Users](../admin-access/admin-users.md)).
- `<name>` is for you, so the list says which system holds the key.
- `--scope` is `all:readonly` or `all:readwrite`, and defaults to
  `all:readonly`.
- `--expires-at` takes a date and time, e.g. `2027-12-31T23:59:59Z`, or a
  relative one such as `+90 days`. A time in the past is refused. Without
  it the key never expires.
- `--profile-out` also writes an [elpanctl profile](../getting-started/elpanctl.md#from-another-machine)
  with the token, for elpanctl on another machine.

It runs only in a root shell on the server: a key cannot make another key,
so the command is not offered to elpanctl with a profile. It prints the
key's id, its owner, its scopes, its expiry and the token;
`--format=json` prints the same as one JSON object, for a script that
saves the token. On the page, **Create API Key** asks for the same name,
scopes and expiry, and shows the token once, on the list, after the key is
made, with **Download Profile** for the same elpanctl profile.

:::danger[The token is shown once]
Put it in the system that will use it right away. Afterwards the list shows
only the start of the secret. A token you lost is a new key; a token that
leaked is a revocation, below.
:::

## Scopes

Admin authority is flat: there are two scopes and no per-family ones.

| Scope | Label on the page | Allows |
| --- | --- | --- |
| `all:readonly` | **All (read-only)** | Every `GET` of the server API. |
| `all:readwrite` | **All (read and write)** | Everything. |

:::tip[A narrower key for a billing system]
A key of a hosting provider reaches only that provider's accounts. For your
own customers' accounts, that is the default provider's: [A key for your
own WHMCS](../providers/default-provider.md#a-key-for-your-own-whmcs).
:::

Write access includes read access. Every operation that changes something,
from suspending an account to starting a backup, needs `all:readwrite`; a
read-only key gets `403` from it.

:::caution[The default is read-only]
`server api-key create` grants `all:readonly` unless you pass `--scope`. A
key for a system that creates accounts
([Billing systems](docset:fleet/billing-systems)) is created with
`--scope=all:readwrite`, or it fails at its first write.
:::

## Status, expiry and last use

A key is **Active**, **Expired** or **Revoked**. An expired or revoked key is
refused like a wrong one, with `401`. An expired key stays in the list; a
revoked one stays for a week, then
[Housekeeping](../operations/housekeeping.md) removes it.

The list shows each key's last use. The server records it at most once every
ten minutes, so the time is the start of a key's recent activity, not its
latest request.

```bash
elpanctl server api-key list [--format=tsv|jsonl|json] [--no-header]
```

lists every key, newest first, with its id, name, admin user, scopes,
status, expiry and last use; `--format=json` adds the start of its secret
and its creation. `--format=tsv`, `jsonl` and `json` are for scripts; the
default is a table.

Give every key an expiry, and revoke one that nobody has used for months. A
key with `all:readwrite` and no expiry is as powerful as its owner's sign-in,
and is asked no second step.

## Revoke a key

```bash
elpanctl server api-key revoke <id> [--yes]
```

or **Revoke** on the key's row. Revocation is immediate and permanent: the
next request with that token is refused, and the key is listed as revoked
for a week. `--yes` answers the confirmation, and a script needs it. The id
is in `server api-key list`.

A key is also gone when its admin user is deleted: `server admin-user delete`
and the **Delete** on the Admin Users page take the user's keys with them.

:::tip[A system's key on an admin user of its own]
Create the keys of a billing system or a script for an admin user made for
it, not for a person's. When that person leaves and their admin user is
deleted, their keys go too, and so does every system that used one.
:::

Creating and revoking a server key is an `apikey.created` or
`apikey.revoked` event on the server's [Webhooks](./webhooks.md).

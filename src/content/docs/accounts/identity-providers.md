---
title: Identity Providers
description: The OpenID Connect providers on the server, the applications that sign in through them, who is signed in, and the keys they sign with, from elpanctl.
sidebar:
  order: 5.6
---

An identity provider is an OpenID Connect provider on a hostname: the
sign-in portal of an account's domain users, and the server's own. A new
domain gets one at `accounts.<domain>` by default, and the account holder
can create one on another hostname; the server's own is by default at
`accounts.<server hostname>`. Websites, Webmail and the account holder's own
applications send their users there to sign in.

The account holder manages the applications on their own providers in the
account panel. `elpanctl oidc …` reaches every provider on the server, for
when you are the one asked to look, or to act.

```
elpanctl oidc server list
elpanctl oidc server view accounts.example.com
```

`oidc server view` takes a provider's id or its hostname, and shows its
URLs, its applications, the mail servers that sign in through it, and the
server's signing keys.

## Applications

Every provider has applications of these kinds:

| Kind | What it is |
| --- | --- |
| `userdefined` | Registered by hand, by the account holder or with `oidc client create`. |
| `website`, `mailaccess`, `externalmail` | Made by the panel for a website, for Webmail, and for email applications. They follow their service, and go when it is removed. |
| `dynamic` | Registered itself through the provider's registration endpoint, as an email application does. |
| `cimd` | Identified by a Client ID Metadata Document URL (such as an MCP client), created on first consent and outside the 100-client dynamic registration cap. |

The account holder's **Applications** tab of a provider lists the
registered applications; **Show all applications** adds the `dynamic` and
`cimd` ones, such as the AI apps connected to a mailbox through the
[mailbox MCP server](../ai-features/mailbox-mcp-server.md).

```
elpanctl oidc client list --server=accounts.example.com
elpanctl oidc client list --dynamic
elpanctl oidc client view <id>
```

`oidc client list` shows the applications the panel manages, and with
`--dynamic` the self-registered ones instead. `oidc client view` shows
everything about one: its redirect URIs, its logout channels, its signing
and encryption settings, its policy for each scope, and how many sessions
it holds.

**An application's secret is shown once**, in the reply of the command
that made it, and never again: `oidc client view` says only whether it
has one (`hasSecret`).

```
elpanctl oidc client create accounts.example.com Wiki https://wiki.example.com \
    https://wiki.example.com/callback --generate-secret
elpanctl oidc client edit <id> --generate-secret
```

- `oidc client create <provider> <name> <origin> <redirect-uris>...`
  registers one. The name and the origin are what users see when they
  are asked to consent. `--generate-secret`, or a secret method in
  `--token-endpoint-auth-method`, gives it a secret; `--jwks <file>`
  gives it its public keys, for `private_key_jwt`.
- `oidc client edit <id>` changes one registered by hand. The URI options
  (`--redirect-uri`, `--post-logout-redirect-uri`, `--web-origin`) are
  given once per URI and replace the whole list. `--scope-policy
  email:optional` sets one scope's policy: `mandatory`, `default`,
  `optional` or `prohibited`. `--generate-secret` replaces the secret, and
  whatever used the old one stops working at once.
- `oidc client delete <id>` deletes one registered by hand or a
  self-registered one, with its sessions: everyone signed in through it is
  signed out. It asks first; `--yes` answers.

The panel's own applications are neither edited nor deleted here.

Self-registered applications that were never used, or are no longer, go
by themselves: every night the server deletes those over a week old that
hold no live session and no consent. `elpanctl oidc dcr purge` does the
same now (DCR: dynamic client registration, how an application registers
itself).

## Sessions

A session is a user signed in to an application through a provider. The
application's refresh tokens belong to the session.

```
elpanctl oidc session list --server=accounts.example.com
elpanctl oidc session list --client=<id>
elpanctl oidc session view <id>
```

No command shows a token.

`oidc session logout <ids>...` ends the sessions named. `--all` ends every
session on the server, except the sessions that an operator or an account
holder started by acting as the user. Add `--with-impersonation` to end
those too. The user has to sign in again, an application with back-channel
logout (a logout message from the server to the application) is told, and each
ending is in the user's sign-in log. It asks first, and runs as a
[task](../getting-started/elpanctl.md#long-jobs).

Sessions whose refresh token has expired are deleted every night;
`elpanctl oidc session purge` does it now.

## The signing keys

The server has one active signing key of each family, RSA and EC. Every
identity provider on the server signs its tokens with them, and so does
the panel's own OAuth server, which issues the tokens of the applications
account holders connect to the account API.

The EC key is on P-384 and signs ES384.

The server rotates them by itself on the first of each month. The keys
they replace keep verifying what they signed for a day, and are then
removed.

```
elpanctl oidc server rotate-key
elpanctl oidc server rotate-key --immediate
```

`oidc server rotate-key` rotates them now; `--retire-after=PT12H` sets
how long the old ones stay (a day by default). `--immediate` removes the
old ones at once: **every token they signed stops working**, so every
user of every application on the server has to sign in again. That is
the answer to a key you believe stolen, and only to that.

`rotate-key` works only as root on the server, never with an API key
from elsewhere. `elpanctl oidc server sweep-keys` removes the old keys
whose day has passed, as the server does every night.

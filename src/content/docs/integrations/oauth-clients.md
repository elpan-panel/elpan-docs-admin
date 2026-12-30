---
title: OAuth clients and dynamic registration
description: Monitor active OAuth and MCP clients by registration method (CIMD, manual, DCR), and turn off deprecated dynamic client registration on the account panel.
sidebar:
  order: 6
---

Elpan runs two OAuth 2.1 / OpenID Connect authorization surfaces:

- **Account panel OAuth** (`/oauth` on the account panel's host, by default
  `control.<server hostname>`), which authenticates account holders to the
  panel's MCP server (`/mcp`) and Account API (`/api/v1`).
- **Domain identity providers** (`/identity` on each one's host, by default
  `accounts.<domain>`), which authenticate domain users to websites,
  webmail, mail apps, and account-hosted MCP servers.

Both support **Client ID Metadata Documents (CIMD)**, where a client identifies
itself by an HTTPS URL hosting its metadata JSON, as well as manually
registered clients and RFC 7591 dynamic client registration (DCR).

## Checking what clients use

Open **Security → OAuth Clients** (also linked under **Integrations**) in the
admin app. For both authorization servers, the page shows how many distinct
clients had an active session in the last 30 days, broken down by registration
method:

- `cimd` — Client ID Metadata Document
- `manual` — registered by hand by an account holder (or operator)
- `dcr` — RFC 7591 dynamic client registration
- `bootstrap` — built-in panel client (account panel only)

The same counts are exported in server telemetry as
`elpan_oauth_active_clients{server,method}` so you can track DCR adoption
across a fleet.

## Turning off dynamic client registration on the account panel

Dynamic client registration on the account panel is **deprecated** in favour of
CIMD (and manual client registration for tools without CIMD). While enabled,
`/oauth/register` and the RFC 7592 endpoints answer with RFC 9745
`Deprecation` and `Link` headers.

The setting **MCP and API clients may register themselves (deprecated)** is
**on** by default so older clients keep working. Once the 30-day counts show no
active DCR clients you need to support, turn it off either in the admin app
(**Security → OAuth Clients → Edit**) or with `elpanctl`:

```bash
elpanctl server edit --panel-oauth-dcr=off
```

To turn it back on:

```bash
elpanctl server edit --panel-oauth-dcr=on
```

When turned off:

- `registration_endpoint` is omitted from
  `/.well-known/oauth-authorization-server`.
- `POST /oauth/register` returns `404`.
- Clients using CIMD, manually registered clients, and DCR clients that
  registered earlier continue to work (including token refresh) until their
  sessions expire or the nightly sweep retires idle clients.

:::note[Domain identity providers keep dynamic registration]
This switch applies only to the account panel's `/oauth` server. Domain
identity providers (by default `accounts.<domain>`) keep RFC 7591 dynamic
client registration enabled for mail clients such as Thunderbird and
ordinary OIDC applications.
:::

## The mailbox MCP server

**Mailbox MCP server**, on the same page, turns off the MCP server domain
users connect their mailboxes through: see
[Mailbox MCP server](../ai-features/mailbox-mcp-server.md).

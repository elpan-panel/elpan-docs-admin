---
title: Webhooks
description: "The server's outgoing webhooks. Signed Standard Webhooks requests about the server and every account, to a billing system, a SIEM or an on-call relay. The endpoints, the event types, delivery and redelivery, an account's endpoints, the webhook commands and the API."
sidebar:
  order: 4
---

A *webhook* is an HTTPS request the server sends to a URL of yours when
something happens: an account is created or suspended, a backup fails, a
certificate is refused, an admin user signs in. The server's endpoints get
the events about the server itself and the events about every account, so
one receiver sees the whole box. Typical receivers are a billing system, a
SIEM, and an on-call pager or a chat channel behind a relay.

The server's endpoints are on **Integrations › Webhooks** in the admin app,
and in `elpanctl` as the `webhook endpoint` commands. Account holders
set up their own in the account panel, and you can manage theirs from the
command line too ([An account's endpoints](#an-accounts-endpoints)); the account docs'
[Webhooks](docset:account/integrations/webhooks)
page describes those, and what is the same for both: the request format, the
retry schedule, the filters, and rotation.

Every request is a [Standard Webhooks](https://www.standardwebhooks.com/)
POST signed with the endpoint's secret, and nothing else: a system that wants
another format gets it from a relay you run.
[Receive a webhook](docset:account/integrations/webhook-receivers)
shows the request, the code that verifies it, and relays to chat tools; it
applies to the server's endpoints word for word. The server receives no
webhooks; a system that wants to tell it something calls the
[Server API](./server-api.md).

## Add an endpoint

```bash
elpanctl webhook endpoint create <name> <url> [--event=<type>]... [--secret-header-name=<Name> --secret-header-value] [--allow-private-network]
```

or **Create Endpoint** on the Webhooks page, which asks for the same:

| Setting | What it does |
| --- | --- |
| **Name** | Tells you which receiver this is. |
| **URL** | The address that gets the requests. |
| **Event types** | The filter: types (`backup.failed`), families (`backup.*`) or `*`. `--event` defaults to `*`; `elpanctl webhook event-type list` lists the types. |
| **Secret header** | Optional. One header with a secret value sent on every request, e.g. `Authorization: Bearer …`, for a receiver that checks a token rather than the signature. `--secret-header-value` given bare asks for the value without echo, so it stays out of your shell history. |
| **Allow a private network address** | Lets the endpoint post to an internal system, such as an `http://10.x` chat bridge. Off by default. |

The command prints the endpoint's signing secret, `whsec_…`; the page shows
it once after the endpoint is made. Give it to the receiver.

The server's endpoints differ from an account's in two ways, because they
are your own:

- The URL may be plain `http`, and with **Allow a private network address**
  it may point into a private network. An account's must be `https` and
  public. The server's own addresses are refused either way: the panel does
  not post to itself.
- There is no rate budget and no backlog cap. The server's deliveries are
  claimed before any account's, so a flood from one account does not delay
  your `account.suspended`. The one limit is 50 endpoints.

Even with **Allow a private network address**, an endpoint never reaches the
server itself. Refused when the endpoint is saved and at every delivery:

- every address configured on the server's network interfaces, the shared
  IP addresses and the server's primary address among them;
- the server's internal network, `10.91.3.0/24`, where its own containers
  (the databases, Valkey, the resolver) answer;
- the [accounts' private addresses](../dns-and-addresses/shared-ip-address-groups.md#the-accounts-private-addresses);
- loopback (`127.0.0.0/8`, `::1`) and link-local (`169.254.0.0/16`, where a
  cloud's metadata service answers).

The rest of the network the server is on stays reachable: that is what the
option is for.

:::caution[The URL is a secret]
Many receivers put a credential in the URL, so the server stores and shows
it like one: masked after saving, as `https://hooks.example.net/…`, and kept
out of the logs. To change it, type the whole new one. The server allows one
endpoint per URL.
:::

Reading a secret again on the page asks you to confirm your identity and writes a
row to the [Auth Log](../admin-access/auth-log.md). The API and the CLI show
a secret when they create or rotate it, never again.

## Event types

The Webhooks page lists the types the server's endpoints can get, as does
`GET /api/v1/event-types`, each with its family and a description. The
server's endpoints get these:

| Event types | When |
| --- | --- |
| `account.created`, `account.updated`, `account.suspended`, `account.unsuspended`, `account.terminated`, `account.restored`, `account.removed` | An account's life cycle. `account.updated` is a change to its system-level settings (its limits, locale, time zone, IP). |
| `account.purge.succeeded`, `account.purge.failed` | A deletion finished, or stopped at a step. One per attempt. |
| `apikey.created`, `apikey.revoked` | A server API key, or an account's key, was created or revoked. |
| `domain.created`, `domain.removed` | A hostname was added to or removed from an account. |
| `certificate.issued`, `certificate.refused`, `certificate.expiring` | A CA-signed certificate was put in use; the server can't get one for a hostname until something changes; a certificate in use has 30 days left, then 7, and nothing renews it. |
| `dns.publication_failed` | A name server refused part of a zone, so the internet sees different records from the panel. |
| `quota.threshold_crossed` | An account's storage reached 80 %, 95 % or 100 % of its quota, or its bandwidth of its limit. |
| `bandwidth.limit_lifted` | An account that had used up its bandwidth limit has room again; its websites are back. |
| `email.quarantine_started`, `email.quarantine_ended` | The outgoing mail of an address was put on hold, or the hold ended ([Outgoing Mail Quarantine](../mail/outgoing-quarantine.md)). `origin` says who started it: a rule, you or the account holder. |
| `backup.succeeded`, `backup.failed`, `restore.succeeded`, `restore.failed` | A backup or a restore finished, failed, or was refused before it started. |
| `webapp.action.succeeded`, `webapp.action.failed` | A job on an installed web application finished or failed: an install, an upgrade, a repair. |
| `webapp.upgrade_run.finished` | A mass upgrade started with `webapp upgrade` finished ([Upgrade Runs](../websites/upgrade-runs.md)). |
| `webapp.vulnerable` | A security advisory affects an installed web application. |
| `security.signed_in`, `security.sign_in_denied`, `security.password_changed`, `security.password_breached`, `security.totp_enabled`, `security.totp_disabled`, `security.passkey_added`, `security.passkey_removed`, `security.device_added` | An **admin user's** sign-in and credential changes. |
| `sign_in_help.requested`, `sign_in_help.resolved` | An account asked you for help to sign in, or the request was answered ([Sign-in Help Requests](../accounts/sign-in-help-requests.md)). |
| `webhook.test` | The test event. No filter matches it. |

:::note[What goes where]
An event about an account goes to that account's endpoints and to the
server's. An event about the server or an admin user goes to the server's
only. The exceptions: an account's own `security.*` events go to the account
only (you have the auth log and syslog), and a domain user's request for
sign-in help goes to the account that owns the mailbox. `toolchain.task.*`
and `dns.dynamic_host.updated` (a [dynamic
host](../dns-and-addresses/dynamic-hosts.md)'s new address) are the
account's only.
:::

A server endpoint's copy of an event links to the admin app and the server
API, and its `data.summary` (a title, a sentence or two, a severity, a link
to the admin app's page) is written in the server's default locale, so a
relay that posts to a chat channel needs nothing else.

## Delivery

The receiver must answer within 10 seconds. A `2xx` is delivered; a `410
Gone` fails the delivery and disables the endpoint at once; `429`, `502`,
`503` and `504` are tried again, obeying `Retry-After` up to one hour; a
redirect is a failure, because redirects are not followed; anything else is
tried again. The retries come after 1 minute, 5 minutes, 30 minutes, 2
hours, 5 hours, 10 hours and 10 hours: eight attempts in about 28 hours,
then the delivery fails.

:::caution[An endpoint that fails for five days is disabled]
With no success for five days and ten failed deliveries, the endpoint is
disabled, and one message goes to the server's `root` mailbox
([System mail](../mail/system-mail.md)). Once the receiver is fixed, enable
the endpoint again; the form offers to redeliver what failed while it was
disabled.
:::

The `webhook-id` header is the same on every attempt and redelivery. Events
can arrive twice and out of order, so a receiver uses it to ignore a second
copy.

### Pause, resume, enable, change, delete

```bash
elpanctl webhook endpoint list [--format=tsv|jsonl|json]
elpanctl webhook endpoint view <id>
elpanctl webhook endpoint <pause|resume|enable> <id>
elpanctl webhook endpoint edit <id> [--name=…] [--url=…] [--event=…]... [--secret-header-name=…] [--secret-header-value] [--remove-secret-header] [--allow-private-network=on|off]
elpanctl webhook endpoint delete <id> [--yes]
```

| Action | Effect |
| --- | --- |
| `pause` | Nothing is queued for the endpoint while it is paused. |
| `resume` | Deliver to a paused endpoint again. A disabled one is refused: enable it. |
| `enable` | Enable a disabled (or paused) endpoint again, with a clean health record. |
| `edit` | Change what you give and keep the rest; `--event` replaces the whole filter, a new URL is checked as when the endpoint was made. |
| `delete` | Asks first. What was still waiting for it is dropped; what was delivered stays in the log for 30 days. |

`webhook endpoint list` gives the ids. No command shows the signing secret
or the secret header's value again.

### Test, redeliver, rotate

```bash
elpanctl webhook endpoint test <id> [--queue [--count=<n>]]
elpanctl webhook endpoint rotate <id>
elpanctl webhook endpoint redeliver <id> --since="<time>" [--yes]
elpanctl webhook delivery list <id>
elpanctl webhook delivery view <delivery id>
elpanctl webhook delivery redeliver <delivery id>
```

- **Test** sends a `webhook.test` event at once and shows the attempt, so
  you see the receiver's answer: `succeeded` says whether it accepted the
  event, the attempt its status, the headers that are safe to keep and up to
  1 KiB of what it said. With `--queue` it goes through the delivery engine
  instead, like a real event, and `--count` sends several (up to 1000); the
  reply names each event and its delivery. At most 5 tests a minute per
  endpoint, and a paused or disabled endpoint is not tested.
- **Rotate** gives the endpoint a new signing secret and shows it this once;
  the old one keeps signing beside it for 24 hours, so the receiver can
  switch without a gap.
- **Redeliver** with `--since` queues, after asking, every failed or
  abandoned delivery whose event occurred since a time (`"2026-10-29
  10:00"`, `"-6 hours"`): abandoned means dropped while the endpoint was
  disabled. The delivery engine sends them within a minute with their
  original `webhook-id`. Allowed once per 10 minutes per endpoint.
  `webhook delivery redeliver` sends one delivery again now and shows the
  attempt, at most 5 a minute per endpoint.
- **The delivery log**, `webhook delivery list`, shows the newest 50
  deliveries (`--before=<nextBefore>` for older ones), and `webhook delivery
  view` one delivery with its attempts. It is kept for 30 days.

The endpoint's page has the same actions and the same log.

## An account's endpoints

The same commands manage an account's own endpoints. `--account` picks the
account when you list or make one; every other command takes the endpoint's
or the delivery's id, whoever owns it.

```bash
elpanctl webhook endpoint list --account=<username>
elpanctl webhook endpoint create <name> <url> --account=<username> [--event=<type>]...
```

An endpoint you make for an account is the account's as if its holder had
made it: the URL must be `https` and public (there is no
`--allow-private-network` for it), it counts against the account's limit of
webhook endpoints ([Limits](../accounts/limits.md)), the account gets only
its own events, and the account panel shows it. The holder is not told that
you made, changed or rotated it, so tell them, and give them the signing
secret if the receiver is theirs.

## A provider's endpoints

A [provider](../providers/index.md) makes endpoints of its own on the
provider panel's **Webhooks** page. They get the event types your
endpoints get, for the provider's accounts only, with links to the
provider panel instead of the admin app. The URL must be `https` and
public, and a provider has at most 10. Nothing is delivered to them while
the provider is suspended, and terminating it deletes them. When one is
disabled, the provider's staff are told on their devices. They have no
`elpanctl` commands and no API yet: the provider manages them on its
panel. Your own endpoints still get the events of every account, and the
[default provider](../providers/default-provider.md)'s, if its staff make
any, those of your own customers' accounts.

## API

The [Server API](./server-api.md) has every command of this page, under
the same paths as the account API but in plain JSON; each `elpanctl
webhook` command is one of these requests. Reading needs `all:readonly`,
changing `all:readwrite`.

| Method and path | What |
| --- | --- |
| `GET`, `POST /api/v1/webhook-endpoints` | List the endpoints, oldest first; create one. `account` (a query parameter of the `GET`, a member of the `POST`) is an account's instead of the server's. The signing secret is in the `POST` response only. |
| `GET`, `PATCH`, `DELETE /api/v1/webhook-endpoints/{id}` | One endpoint, the server's or an account's. `PATCH` changes the fields it carries: `name`, `url`, `eventTypes`, `secretHeaderName`, `secretHeaderValue`, `removeSecretHeader`, and `allowPrivateNetwork` for a server endpoint. |
| `POST /api/v1/webhook-endpoints/{id}/pause`, `…/resume`, `…/enable` | Pause, resume or enable again. |
| `POST /api/v1/webhook-endpoints/{id}/tests` | Send a test event, or with `queue` (and `count`) publish test events through the delivery engine. |
| `POST /api/v1/webhook-endpoints/{id}/secret-rotations` | Rotate the signing secret. |
| `GET /api/v1/webhook-endpoints/{id}/deliveries` | The delivery log, newest first, 50 at a time: pass `nextBefore` back as `before`. |
| `POST /api/v1/webhook-endpoints/{id}/retries` | Redeliver the failed deliveries since a time. |
| `GET /api/v1/webhook-deliveries/{id}`, `POST …/{id}/retries` | One delivery with its attempts; send it again. |
| `GET /api/v1/event-types` | The catalogue, with each type's family and audiences. |

---
title: Server API
description: The admin HTTP API at /api/v1 on the admin host and on the bare hostname, its live documentation at /api/docs, the plain JSON it speaks, and the operations it covers.
sidebar:
  order: 1
---

The *server API* is the way into the server for a program: a billing system
that creates accounts, a script that suspends one, a CI job that starts a
backup. It covers what an admin user does across accounts, not what an
account holder does inside one; that is the
[account API](docset:account/integrations/api),
which each account reaches with its own keys.

A call authenticates with a server API key ([API Keys](./api-keys.md)), an
`espat_…` bearer token that acts as the admin user who owns it.

## Where it is

The API lives on the admin host, under the admin app. By default that is:

```
https://admin.<server hostname>/api/v1/
```

The same API, with the same keys, also answers at
`https://<server hostname>/api/v1/`: Apache proxies `/api/v1` on the bare
hostname to the admin app. A URL in a response always names the admin host.
Nothing else of the admin app is on the bare hostname; it serves a splash
page at `/` with its images, the license attestation at
`/.well-known/elpan/license`, and a 404 for everything else.

The reference is on the admin host only, at `/api/docs` (**Integrations ›
API Documentation** in the admin app). It is generated from the server
itself, so it matches the version you run, and it has the fields of every
request and response. The page offers the OpenAPI document as **OpenAPI
JSON** (`/api/docs.json`) and **OpenAPI YAML** (`/api/docs.yaml`), and lists
every webhook event type in a **Webhooks** group, with its headers, body and
a sample request.

## Authentication

Send the key as a bearer token:

```bash
curl -H "Authorization: Bearer espat_..." \
  https://admin.<server hostname>/api/v1/ping
```

`GET /api/v1/ping` answers with the server's id and the admin user the key
acts as:

```json
{
  "message": "pong",
  "server": { "id": "0192b7c4-…" },
  "admin_user": { "id": "0192b7c4-…", "username": "admin" }
}
```

A request without a valid key answers `401` with an
`application/problem+json` document and a `WWW-Authenticate: Bearer` header.
A read-only key on a write operation answers `403`.

:::note[Only a server API key]
The API firewall accepts nothing else: not an admin session, and not the
token that `server login` makes, which is a web sign-in token for the login
page ([Emergency sign-in on the host](../admin-access/break-glass.md)).
:::

A key is not held to its admin user's allowed IP addresses
([Allowed addresses](../admin-access/allowed-addresses.md)).

## What the API looks like

The server API speaks plain JSON: a request body is a JSON object with the
fields the reference names, and a response is a JSON object. A list is an
object that holds the array and, where the list is paged, where the next
page starts (`next` for accounts, `nextBefore` for webhook deliveries). It
does not use the JSON:API envelope of the account API.

| Status | Meaning |
| --- | --- |
| `200`, `201`, `204` | Done. A creation that shows a secret once, such as a setup link or a webhook signing secret, shows it in this response only. |
| `401` | No valid key. |
| `403` | The key is read-only and the operation writes. |
| `404` | No such account, admin user, endpoint or task. |
| `409` | A rule of the domain refuses it: a username that exists, an account pending deletion, a purge whose grace period has not elapsed. The body says why. |
| `422` | A missing or invalid field. |

Most paths name an account by its username, an admin user by its username,
and a domain user by its address; webhook endpoints, backups and purges go
by id.

## What it covers

The operations, by what they act on. Every `GET` needs the `all:readonly`
scope; the rest need `all:readwrite` ([API Keys](./api-keys.md) has the two
scopes and the read-only default).

### The server

| Method and path | What |
| --- | --- |
| `GET /api/v1/ping` | Who you are, as above. |
| `GET`, `PATCH /api/v1/server` | The server and its settings: where its panels, database tools, name servers and SSH daemon are; the admin second-step policy, what the account "Can't sign in?" page offers, the account purge grace period, whether purges run automatically, whether account holders add and remove their own domains (`domainSelfServiceEnabled`, [Domain Claims](../accounts/domain-claims.md)), where the server's own mail is forwarded (`adminEmails`, a list that a PATCH replaces whole, [System mail](../mail/system-mail.md)). |
| `GET /api/v1/server/theme` | The server's [theme](../operations/appearance.md), or what is wrong with its file. The file is changed on the server, not here. |

### Accounts

| Method and path | What |
| --- | --- |
| `GET`, `POST /api/v1/accounts` | List the accounts; create one, with its limits and, optionally, its shared IP address group (`ipAddressGroup`), its language (`locale`), its provider's records of the customer (`customerName`, `contactName`, `contactEmail`, `note`, which the holder never sees and the list's `search` finds) and a first domain (`domain`), which gets everything an added domain gets. A new account has no password; the response carries its single-use setup link and PIN, shown once. |
| `GET`, `PATCH /api/v1/accounts/{username}` | An account with its status, domains, limits, addresses, directories, Unix users, usage and what is left of its AI budget; change its limits, reset its AI budget (`resetAiBudget`) or set a password. A size or count of `""` is no limit, and the domain limit is `dnsZoneLimit`: `0` for none, `""` for no limit ([Limits](../accounts/limits.md#domains)). The rate limits (`aiRateLimit`, `scriptMailRateLimit`, `outboundRateLimit`) take `"default"` for the panel's default; `""` bars the account from AI, or means no outgoing-delivery limit. |
| `POST /api/v1/accounts/{username}/domains` | Attach a hostname and provision its services: domain, identity, mail, website and the `www` alias. `409` when a [name rule](../accounts/domains.md#which-names-are-refused) refuses it; the domain limit doesn't. |
| `DELETE /api/v1/accounts/{username}/domains/{domain}` | Remove the domain and everything on its hostnames; `dryRun=true` says what that would do ([Remove a domain](../accounts/remove-a-domain.md)). |
| `POST /api/v1/domain-removals`, `GET /api/v1/dns-zones/{domain}/removal-preview` | Remove a domain by its name, whoever holds it, as a task; what that would do. |
| `GET /api/v1/domain-removals`, `GET /api/v1/domain-removals/{id}`, `POST /api/v1/domain-removals/{id}/retries` | The domain removals; one, by id or domain, with its log; a retry, as a task. |
| `GET /api/v1/domain-claims` | The domains account holders asked to add ([Domain Claims](../accounts/domain-claims.md)). |
| `POST /api/v1/accounts/{username}/setup-links` | A new setup link. It invalidates the current password and ends every session. |
| `POST /api/v1/accounts/{username}/impersonations` | A short-lived URL that signs its holder in as the account ([Act in an account](../accounts/acting-in-an-account.md)). |
| `POST`, `DELETE /api/v1/accounts/{username}/suspension` | Suspend; unsuspend. |
| `POST`, `DELETE /api/v1/accounts/{username}/termination` | Terminate, which starts the deletion flow; restore a terminated account, which comes back suspended. |
| `DELETE /api/v1/accounts/{username}` | One step towards gone: an active or suspended account is terminated, a terminated one is purged. `immediate`, `finalBackup` and `forgetBackups` are query parameters. |
| `GET /api/v1/account-purges`, `GET /api/v1/account-purges/{id}`, `POST /api/v1/account-purges/{id}/retries` | The deletions, where each has got to, and a retry of a failed one. |
| `GET`, `POST /api/v1/accounts/{username}/api-keys`, `DELETE …/api-keys/{id}` | The account's own API keys (`epat_…`): list, create one for it, revoke. |

[Suspend, terminate and delete an account](../accounts/suspend-terminate-delete.md)
explains the states and the grace period.

What an account's AI cost in a month is `GET
/api/v1/accounts/{username}/ai-usage`, and the whole server's `GET
/api/v1/server/ai/usage` ([AI Usage](../ai-features/ai-usage.md)).

### Hosting providers and plans

| Method and path | What |
| --- | --- |
| `/api/v1/providers`, `…/{name}` | The [hosting providers](../providers/index.md) and their allowances: list, create, view, change. Below one, its `suspension`, `termination`, staff `users`, `api-keys`, `mail-policy` and `theme`. |
| `/api/v1/plans`, `…/{name}` | The [hosting plans](../accounts/hosting-plans.md), and `POST …/{name}/applications` to put accounts on one. |

### Hosts and mail addresses

A host is named by its hostname or UUID, a mail address (`{address}`) as
`user@hostname` or by its UUID. The route of one kind answers 404 for an
address of another kind, and says what it is.

| Method and path | What |
| --- | --- |
| `GET /api/v1/hosts`, `GET /api/v1/hosts/{host}` | The hostnames and their services and certificates (`account`, `dangling`, `limit`, `offset`); one host with its DNS records. |
| `POST /api/v1/hosts/{host}/refreshes`, `POST /api/v1/host-dangling-removals` | Rewrite a host's configuration; remove the hosts with no service and no address left, as a task. |
| `GET /api/v1/addresses`, `GET`, `DELETE /api/v1/addresses/{address}` | Every address of any kind, filtered; one; delete one. |
| `POST /api/v1/domain-users`, `GET`, `PATCH /api/v1/domain-users/{address}` | Create a mailbox (with `password`, or one generated and answered once); view; change its settings and groups. |
| `PUT /api/v1/domain-users/{address}/password` | Set, or generate, the password of a mailbox. A password you send is never in the response. |
| `POST /api/v1/domain-users/setup-links`, `POST /api/v1/domain-users/lockdowns` | Reset the credentials of mailboxes, or lock them down; the setup links are in the response only. |
| `POST /api/v1/domain-users/{address}/impersonations`, `…/backups` | A short-lived sign-in URL for the mailbox's identity provider; a backup of the mailbox, as a task. |
| `GET`, `POST /api/v1/domain-users/{address}/app-passwords`, `DELETE …/app-passwords/{id}` | App passwords: list (never the password), create (the password once), remove. `/api/v1/send-only-addresses/{address}/app-passwords` for a send-only address. |
| `GET`, `POST`, `DELETE /api/v1/domain-users/{address}/sessions` | Sign-in sessions: list, create one with its tokens (answered once), end some or all. |
| `GET`, `POST /api/v1/domain-users/{address}/shares`, `DELETE …/shares/{id}` | Shares of the account's directories. |
| `POST /api/v1/forwarders`, `GET /api/v1/forwarders/{address}`, `PUT …/{address}/destinations` | Forwarders. |
| `POST /api/v1/groups`, `GET`, `PATCH /api/v1/groups/{address}`, `POST /api/v1/host-group-bounce-notifications` | Groups, and the report of their delivery failures to their members, as a task. |
| `POST /api/v1/rejectors`, `/api/v1/relayers`, `/api/v1/send-only-addresses`, and `GET`, `PATCH …/{address}` | Rejectors, relay-only addresses and send-only addresses. |

### Services and mail domains

A service is named by its UUID; a mail domain (`{domain}`) by its hostname
or its mail service's UUID ([Hosts and services](../dns-and-addresses/hosts-and-services.md)).

| Method and path | What |
| --- | --- |
| `GET /api/v1/services` | Every service, by hostname (`owner`: a username or `server`; `type`; `limit`, `offset`). |
| `POST /api/v1/service-refreshes` | Rewrite the configuration of services by UUID, or of every one matching `type` and `owner`, or `all`, as a task. |
| `DELETE /api/v1/services/{service}` | Remove a service of an account; a domain, the server's own and one others depend on are refused. |
| `POST /api/v1/accounts/{username}/dns-zone-services`, `…/identity-services`, `…/mail-access-services`, `…/mail-services`, `…/website-services` | Create one service at `hostname` ([Create an account](../getting-started/create-an-account.md#the-first-services)). |
| `POST /api/v1/dynamic-host-imports` | Import a dynamic host from another provider, with the password its device uses and its last addresses (`account`, `hostname`, `password`, `addresses`); again for the same name, set both again ([Dynamic hosts](../dns-and-addresses/dynamic-hosts.md#move-hosts-from-another-provider)). |
| `PATCH /api/v1/mail-services/{domain}` | A mail domain's settings: rate limit, trusted ARC signers, the trusted-device and device-approval defaults. |
| `GET /api/v1/mail-services/{domain}/mta-sts`, `PUT …/mta-sts/mode`, `POST /api/v1/mta-sts-sweeps` | MTA-STS: the state, the setting (`enforce` or `off`), and the schedule's sweep, as a task ([Mail Transport Security](../mail/mail-transport-security.md)). |
| `GET`, `PATCH /api/v1/mail-services/{domain}/relay`, `POST …/relay/flushes`, `GET …/relay/messages`, `GET …/relay/deliveries` | The relay to the holder's own server: its state, its settings, send now (a task), the spool and the log ([Relay to an account holder's own server](../mail/relay-to-own-server.md)); the resync is root's on the server only. |
| `GET`, `POST …/relay/credentials`, `DELETE …/relay/credentials/{id}` | Collection credentials: list (never the password), create (the password once), revoke. |

### Admin users

| Method and path | What |
| --- | --- |
| `GET`, `POST /api/v1/admin-users` | List; create one, which answers its setup link. |
| `GET`, `PATCH`, `DELETE /api/v1/admin-users/{username}` | One admin user; set its password or replace its allowed IPs; delete it. Deleting an admin user deletes its API keys. |
| `POST /api/v1/admin-users/{username}/setup-links` | Reset the credentials and answer a new setup link. |
| `POST /api/v1/admin-users/{username}/login-tokens` | Mint a sign-in token, as `server login` does. |

### Identity providers

The OpenID Connect providers on the server ([Identity Providers](../accounts/identity-providers.md)).

| Method and path | What |
| --- | --- |
| `GET /api/v1/identity-providers`, `GET …/{server}` | The providers; one, by id or hostname, with its applications and the server's signing keys (never the keys themselves). |
| `GET /api/v1/identity-clients`, `GET`, `PATCH`, `DELETE …/{id}` | The applications (`server`, `dynamic`, `limit`, `offset`); one; change one registered by hand; delete one. |
| `POST /api/v1/identity-providers/{server}/clients` | Register an application; a secret it is given is in this response only. |
| `GET /api/v1/identity-sessions`, `GET …/{id}` | Who is signed in to what (`server`, `client`, `limit`, `offset`); one session. Never a token. |
| `POST /api/v1/identity-session-logouts`, `/api/v1/identity-session-purges`, `/api/v1/identity-client-purges` | End sessions; delete the expired sessions; delete the abandoned self-registered applications. Each as a task. |
| `POST /api/v1/server/signing-keys/sweeps` | Remove the old signing keys whose rollover has ended. Rotating the keys is root's on the server only. |

### Web applications

The applications in the accounts' home directories, the release feeds and
the advisory sources ([Web Applications](../websites/web-applications.md),
[Upgrade Runs](../websites/upgrade-runs.md)).

| Method and path | What |
| --- | --- |
| `GET /api/v1/web-applications` | The installations (`type`, `versionBelow`, `account`, `served`, `withAssets`, `limit`, `offset`). |
| `POST /api/v1/accounts/{account}/web-applications` | Install one; the administrator login the panel makes is in this response only, and `job` is a task. |
| `POST /api/v1/web-application-scans`, `/api/v1/web-application-audits`, `/api/v1/web-application-permission-checks` | Scan an account or every one; audit the dependencies; check (or with `apply` set) the file permissions. Each as a task. |
| `POST /api/v1/web-application-upgrades`, `/api/v1/web-application-remediations`, `/api/v1/web-application-auto-upgrades`, `/api/v1/web-application-auto-remediations` | Mass upgrades and remediations, the operator's and the nightly ones by hand. Each as a task whose result is the plan; a dry run unless `dryRun` is `false`. |
| `GET /api/v1/web-application-releases`, `POST /api/v1/web-application-release-refreshes` | The release feeds; fetch them, as a task. |
| `GET /api/v1/web-application-advisory-sources`, `GET /api/v1/web-application-advisories?component=…`, `POST /api/v1/web-application-advisory-refreshes`, `POST /api/v1/web-application-advisory-sweeps` | The advisory sources; what they hold about one component; poll them, and the advisory sweep, each as a task. |

### Backups

| Method and path | What |
| --- | --- |
| `GET`, `POST /api/v1/backup-locations`, `GET`, `PATCH`, `DELETE …/{id}`, `POST …/{id}/checks`, `POST …/attachments`, `POST …/maintenance-checks` | The backup locations, and checks or attachments of them. |
| `GET /api/v1/backup-assets`, `GET …/{id}`, `GET …/{id}/snapshots` | What the server backs up, and the snapshots of one asset. |
| `GET …/{id}/snapshots/{snapshot}/files`, `GET …/{id}/snapshots/{snapshot}/restore-preview` | What is in a snapshot, and what restoring parts of it would do. |
| `POST /api/v1/backup-assets/{id}/backups`, `POST …/{id}/restores` | Back one asset up now; restore a snapshot of it, or [parts of one](../backups/restore.md#restore-parts-of-a-snapshot). |
| `POST /api/v1/accounts/{username}/backups` | Back every asset of an account up now. |
| `GET /api/v1/backup-tasks/{id}` | A backup or a restore, to poll. |

[Backups](../backups/index.md) explains backup locations, assets and
retention.

### Webhooks

The webhook endpoints of the server and of every account
([Webhooks](./webhooks.md)): `/api/v1/webhook-endpoints` (`?account=` for an
account's), `…/{id}/pause`, `…/{id}/resume`, `…/{id}/enable`,
`…/{id}/tests`, `…/{id}/secret-rotations`, `…/{id}/deliveries`,
`…/{id}/retries`, `/api/v1/webhook-deliveries/{id}` and
`/api/v1/event-types`.

### Everything else

Certificates and ACME accounts, databases and their servers, DNS zones,
shared IP address groups, app servers, the license, the AI models, the
firewall for web applications and the long jobs (`/api/v1/tasks`) have
endpoints too. `/api/docs` on your server lists every one.

:::note[Why the two APIs are separate]
The account API acts as one account and reaches everything inside it. The
server API acts as an admin user and reaches every account from the outside:
it creates, limits, suspends and deletes them, and hands out the credentials
their holders start with. A system that needs to act *inside* an account
creates an account key for it with
`POST /api/v1/accounts/{username}/api-keys` and uses the account API with
that.
:::

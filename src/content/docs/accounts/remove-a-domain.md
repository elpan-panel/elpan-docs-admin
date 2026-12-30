---
title: Remove a domain
description: Removing one domain from an account, with everything on its hostnames, while the account stays. Who can, what goes and what stays, what refuses a removal, the registrar warnings, and the commands and API.
sidebar:
  order: 5.5
---

Takes one domain away from an account, with everything on it, and leaves the
account and its other domains as they are. Afterwards nothing on the server
is keyed by the domain's name, so the name can be added to any account again
as a new domain.

A removal is a job that runs in the background through fixed steps, like an
[account deletion](./suspend-terminate-delete.md#what-a-deletion-does): it
checks first and refuses before it touches anything, records each step, and
when a step fails it stops there until you retry it.

The account holder can start the same removal from their own panel or API
while the server lets holders [add and remove their own
domains](./domain-claims.md), which it does by default, and their account's
[domain limit](./limits.md#domains) is not 0. At 0 only you remove the
account's domains. They confirm their
identity, read the same dry run and type the domain's name; an API key
needs the `dns:readwrite` scope. Their removal page follows the steps but
has no **Retry**: when a step fails, it tells them to contact you. The AI
assistant and MCP tools can't remove a domain; they give the holder the
link to its **Remove** page, or, when the holder can't remove it, say that
you do. What the holder reads is in the account docs:
[Remove a domain](docset:account/domains-and-services/remove-a-domain).

## What goes and what stays

What goes is what lives on the domain's hostnames, i.e. the hosts whose DNS
zone is the domain:

- The domain addresses: mailboxes with their mail, send-only addresses,
  forwarders, groups, rejectors, relayers and mailing lists. Each goes as it
  does when the account holder deletes it.
- The outgoing mail of those mailboxes that is still in the queue.
- The web mounts of its websites, and the panel's records of the web
  applications installed on them.
- The identity applications defined on its identity provider.
- Its services: website aliases, websites, mail, webmail, identity
  provider, and any other.
- The DNS zone, at the server's name servers, and then the hostnames.

What stays belongs to the account rather than to the domain:

| Stays | Why |
| --- | --- |
| Every file in the account's home directory, document roots included, except the repositories of a [git server](../websites/git-servers.md) and the conversations of a [Matrix server](../websites/matrix-servers.md) on the domain | The files are the account's, even the ones a website of the domain served. Those two are deleted with their data, and the preview names each one. |
| Databases, application servers, containers and stacks, API keys | Account-wide. |
| Certificates | They are the account's. Those for the domain's names expire. |
| Backups | The snapshots of the removed mailboxes stay restorable, as for a mailbox the holder deletes. |
| The account's other domains | Including a hosted zone below this one, e.g. `shop.example.com`. |
| A zone at the holder's Cloudflare or deSEC account | The panel removes its own copy and never touches the provider's. |
| The removal record and the `auth` syslog lines | The record is never pruned. |

:::danger[Mail and web stop at once]
From the moment the removal starts, the domain's mailboxes are being
deleted with their mail, its queued mail is discarded and its websites stop.
Nothing undoes a removal. The files of the websites stay in the account's
home directory; mail does not, except in backups.
:::

## What refuses a removal

A removal refuses to start, and touches nothing, when something outside the
domain would go with it or be left pointing at nothing. The refusal lists
each one:

- A website alias in another domain of a website in this one.
- A mail domain elsewhere whose webmail is this domain's.
- A website or webmail elsewhere that signs in through this domain's
  identity provider.
- A hostname, a domain address or a service in the domain that belongs to
  somebody else.

"Elsewhere" includes the same account's other domains: move or remove the
alias, the mail domain or the identity setting first, then remove the
domain. A removal is also refused for a zone of the server's own, for an
account that is terminated or being deleted (its deletion removes its
domains), while another removal of the same domain is open, and while a
deletion of the account is open. Conversely, an account deletion refuses to
start while a removal of one of its domains is open, failed ones included:
retry the removal until it succeeds first.

## Warnings for the registrar

The panel cannot change what the parent zone says about the domain. Before
you confirm, the dry run warns about it, from what the parent zone said
when the panel last checked the domain's delegation:

- **The parent still delegates the domain to this server.** Once the zone is
  removed, the domain does not resolve until the holder points it at other
  name servers at the registrar. Until then, any account on the server can
  claim it by the name server proof; see
  [The risk of the name server proof](./domain-claims.md#the-risk-of-the-name-server-proof).
- **The parent still carries a DS record.** Served elsewhere with other
  keys, the domain fails DNSSEC validation, and so does not resolve for
  validating resolvers, until the DS is removed at the registrar.
- **A zone at a provider of the holder's own stays there**, and goes on
  answering with the records it had.
- **A hosted zone below this one stays**, without the delegation to it,
  which was in this zone.

The warnings never refuse a removal: the holder may be moving away right
now. They are written to the removal's log too, so that you can pass them
on.

## Remove a domain

The **Domains** tab of an account's page has **Remove** beside each domain,
and so does the domain's own page under **Accounts** › **Domains**.
**Remove** shows the dry run: how many hostnames, domain addresses, mailboxes,
services, web applications, web mounts and identity applications go, and
any refusals and warnings. To go ahead, type the domain's name and choose
**Remove domain**; a refused removal has no form.

On the command line, `service domain removal preview` shows the same and
removes nothing (`refused` and `refusals` say whether it may go ahead):

```
elpanctl service domain removal preview example.com
elpanctl service domain remove example.com
```

`service domain remove` asks before it removes anything (`--yes` answers
for a script), and refuses with the reasons, touching nothing, when the
preview says it is refused. The removal runs in a worker; the command
follows it as a task, step by step with its log, until it settles.
Ctrl-C or `--no-wait` leaves it running, and `elpanctl task show <id>
--follow` or `service domain removal status` picks it up again. A domain
whose removal is already open answers that removal.

## While a domain is being removed

The domain is frozen from the moment its removal starts: nothing can be
added to it or changed in it, from the account holder's panel, API and
assistant or from the admin app. The holder sees it marked **Being
removed**, and can still look at it.

The removal's page shows its state (**Pending**, **Running**, **Waiting**,
**Succeeded**, **Failed**), its steps, why it stopped, when it last made
progress, and its log. The **Domains** tab lists the account's removals,
removed domains included. A removal waits, for at most 10 minutes, until the
zone is gone from the server's name servers before it counts as succeeded.

A step that fails stops the removal there; nothing retries it on its own.
When the cause is fixed, **Retry** or `service domain removal retry` resumes
it from that step, and a refusal found at the first step is retried the
same way once it is cleared. A removal whose worker died is retried the same
way once nothing has been heard from it for 15 minutes.

```
elpanctl service domain removal list [--state=<state>] [--username=<username>] [--domain=<domain>] [--limit=<n>]
elpanctl service domain removal status <removal-id-or-domain>
elpanctl service domain removal retry <removal-id>
```

`status` shows the removal (`state`, `currentStep`, `completedSteps`,
`lastError`, `attempts`, who asked and when) and its log. `retry` resumes a
failed or stalled removal, nudges one still in progress, and follows it as
a task; a removal that has succeeded has nothing to resume.

Every removal is logged on the server's `auth` syslog channel: when it
starts (`Domain removal started`, with `requestedBy`: `account:<username>`
or `api:<username>` for the holder's own), and when it ends
(`Domain removed`, with the warnings, or `Domain removal failed`).

## In the server API

| Method and path | What |
| --- | --- |
| `DELETE /api/v1/accounts/{username}/domains/{domain}` | Remove the domain: `202` with the removal to poll, or `409` with the refusals and nothing touched. With `dryRun=true`, what the removal would do, its refusals and its warnings. A removal already open is returned as it is. |
| `POST /api/v1/domain-removals` | Remove the domain named in `domain`, whoever owns it, as a task (`202`, kind `domain-removal`); `409` with the refusals and nothing touched. `service domain remove`. |
| `GET /api/v1/dns-zones/{domain}/removal-preview` | What the removal would do, its refusals and its warnings. `service domain removal preview`. |
| `GET /api/v1/domain-removals`, `GET /api/v1/domain-removals/{id}`, `POST /api/v1/domain-removals/{id}/retries` | The removals; one, by id or by domain, with its log; a retry, which answers the removal as a task. |

See [Server API](../integrations/server-api.md).

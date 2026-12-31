---
title: Limits
description: "Every limit an account has, its default and what happens at it. Storage, bandwidth, processes, memory, CPU, IO weight, persistent services, the AI budget, AI Site Builder's allowance and starting credits, the script-mail limit, mailing lists, webhooks, domains, deployments from git, app servers and their idle time, git servers and Matrix servers."
sidebar:
  order: 2
---

Each account is capped on what it can use of the server. The caps are set
per account, when it is created and at any time after, in the **Limits**
section of the account's page (**Edit**) or with `account edit`:

```
elpanctl account edit <username> --<limit>=<value> [--<limit>=<value>]...
```

Each option sets one limit and leaves the others alone. An empty value
(`--storage-limit=`) means no limit for most of them, and `default` the
panel's default for a rate limit. Two are different, as the table says: an
empty **AI cost budget** turns the AI features off, and the outgoing
script-mail limit can't be empty. The same fields, with the same defaults, are on the
**Create Account** form and on `account create`. A terminated
account is frozen: **Edit** is hidden and `account edit` is refused until
the account is restored or deleted.

A [hosting plan](./hosting-plans.md) sets them all at once, and changing
one on the account takes it off its plan. A provider's accounts are also
held to the provider's [allowance](../providers/allowance.md).

## The limits and their defaults

| Limit (admin app) | `account edit` option | Default | Notes |
| --- | --- | --- | --- |
| **Storage limit** | `--storage-limit` | none | A [size](#sizes), such as `500Mi` or `10G`; empty for none. |
| **Bandwidth limit** | `--bandwidth-limit` | none | In bytes, such as `fixed:100G/P1M`; empty for none. [Limit an account's bandwidth](../operations/bandwidth.md#limit-an-accounts-bandwidth). |
| **When the bandwidth is used up** | `--bandwidth-action` | `websites` | `websites` stops the account's websites until there is more; `notify` stops nothing. |
| **Process limit** | `--process-limit` | 64 | How many processes the account can run at once. |
| **Memory limit** | `--memory-limit` | the host's sizing profile; 2 GiB on the standard profile | A [size](#sizes), such as `512Mi` or `2Gi`; empty in the form for none. |
| **CPU quota (%)** | `--cpu-quota` | 100 | 100 is one core, 200 two cores. |
| **IO weight** | `--io-weight` | 100 | 10 to 1000. A relative weight against the other accounts, not an absolute rate. |
| **Persistent services** | `--persistent-services`, `--persistent-services=off` | off | Whether the account's containers and other user services run without a session. |
| **AI cost budget** | `--ai-rate-limit` | off | In tokens. Empty turns the AI features off for the account; `default` gives the panel's default budget. |
| **AI Site Builder allowance** | `--builder-allowance` | none | In tokens: fixed windows, sliding windows or token buckets, such as `fixed:4000000/P30D`; empty for none. |
| **AI Site Builder starting credits (tokens)** | `--builder-starting-credit-tokens` | 0 | Given once. |
| **Outgoing script-mail limit** | `--script-mail-rate-limit` | `100/PT1H/300` | Always on. `default` uses the panel's default. |
| **Mailing lists** | `--mailing-list-limit` | 100 | Empty for no limit. |
| **Members per mailing list** | `--mailing-list-member-limit` | 10,000 | Members whatever their status. Empty for no limit. |
| **Mailing list addresses at a time** | `--mailing-list-bulk-add-limit` | 1,000 | 1 to 1000: one **Add Members** or one API request. |
| **Mailing list message size** | `--mailing-list-message-size` | 10 MiB | A [size](#sizes), such as `10Mi`; empty for none, which leaves the mail server's own limit. |
| **Webhook endpoints** | `--webhook-endpoint-limit` | 10 | `0` turns webhooks off for the account; empty for no limit. |
| **Webhook delivery limit** | `--outbound-rate-limit` | `60/PT1M,2000/PT1H` | Deliveries over it wait; none is dropped. `default`, or empty for no limit. |
| **Domains** | `--domain-limit` | 0 | Domains the holder may hold to add one more. `0`: the holder adds none; empty for no limit. Not binding on you. |
| **Deployments** | `--deployment-limit` | 5 | Deployments from git. `0` turns them off for the account; empty for no limit. |
| **Deploy run time limit (minutes)** | `--deploy-run-minutes` | 15 | 1 to 1440. A whole run, the build included. |
| **Deployment previews** | `--deploy-preview-limit` | 5 | Pull-request previews at once; empty for no limit. |
| **Mailboxes** | `--mailbox-limit` | none | Mailboxes on all its domains; `0` for none, empty for no limit. Not binding on you. |
| **Application servers** | `--app-server-limit` | 0 | `0`: the account can have none; empty for no limit. Git and Matrix servers are counted apart. |
| **Application server idle time (minutes)** | `--app-idle-minutes` | 10 | 1 to 1440. Git and Matrix servers too. |
| **Git servers** | `--git-service-limit` | 0 | `0`: the account can have none; empty for no limit. |
| **Matrix servers** | `--matrix-service-limit` | 0 | `0`: the account can have none; empty for no limit. |

### Sizes

A size is a number and a suffix. `K`, `M`, `G` and `T` are powers of 1000,
and `Ki`, `Mi`, `Gi` and `Ti` powers of 1024:

| | Bytes | Shown as |
| --- | --- | --- |
| `10G` | 10,000,000,000 | 10 GB |
| `10Gi` | 10,737,418,240, which is 7% more | 10 GiB |

Every size in the panel, its APIs and `elpanctl` is written this way:
the limits here, a provider's [allowance](../providers/allowance.md) and
the mailbox quota of a [mail policy](../mail/mail-policies.md). Upper or
lower case makes no difference, a fraction such as `1.5Gi` is fine, and a
number alone is in bytes. The use of a limit set in powers of 1000 is shown
in GB as well, so the two figures compare.

:::note[Limits set before `Gi` was understood]
The panel used to take `G` as 1024 × 1024 × 1024 bytes. The update that
changed it rewrote every size already set, `10G` to `10Gi`, so no account,
plan, provider or mailbox got more or less than it had. Scripts of yours
that send `10G` do set less than before: write `10Gi` in them to keep the
size.
:::

A boolean option such as `--persistent-services` takes `on`, `off`,
`true`, `false`, `yes`, `no`, `1` or `0` after `=`; on its own it is `on`.
`elpanctl help account edit` lists every option, and the server API takes
the same fields by their API names (`storageLimit`, `dnsZoneLimit`,
`mailingListMessageSizeLimit`...).

What the account holder sees of these is in the account docs:
[Quotas and limits](docset:account/getting-started/quotas-and-limits).
A database's connections and statement time are limits of the database,
not of the account: [Database limits](../database/database-limits.md).

## Resources

**Storage** counts everything in the account's home directory, its mail,
its databases and its mailing list archives. The account's page and
`account view` show the usage against the limit, with the home directory,
the databases and the archives apart.

### When usage looks too low

The storage limit rests on the filesystem's quotas. Files copied into an
account by hand as root, or changed by a program that sets its own quota
attributes, may not be counted. Two commands on the server find that and put
it right:

```
elpanctl account quota audit --files
elpanctl account quota repair --force
```

- `audit` alone checks the base directory of each account's storage, which
  takes moments. With `--files` it reads every file of every account, up to
  ten minutes for each, and lists what isn't counted. It changes nothing.
- `repair` counts storage that was never counted as a whole. With `--force`
  it also reads every file and counts the ones `audit --files` lists. On
  btrfs, a subvolume inside an account's storage is only reported.

:::caution
Counting starts at once. An account that turns out to be over its storage
limit can't write any more, and its mailboxes accept no mail, until it
deletes files or you raise the limit. Run the audit first, and look at the
accounts it lists.
:::

**Memory limit**, **CPU quota**, **IO weight** and **Process limit** become
the account's systemd slice (`MemoryMax`, `CPUQuota`, `IOWeight` and
`TasksMax`), so they cap all of the account's processes together: app
servers, containers, cron jobs, PHP and terminal sessions. At the memory or
process cap a process fails to start or is stopped. A limit left empty is
rendered as a finite value that amounts to the whole machine, because the
web server refuses to run an account's PHP under a slice without limits.

### The memory default and the sizing profile

The memory limit is the one default that depends on the server. Before the
[Sizing profiles](../operations/sizing-profiles.md), every account got
2 GiB; now a new account gets the profile's default, and 2 GiB is the
standard and large profiles' value. The admin app's **Create Account**
form comes with the memory field filled in with that default, and the
field's help names it; clear the field to create the account with no memory
limit, as on every other limit row. Existing accounts keep their limit when
the profile changes. To move them:

```
elpanctl account apply-memory-default [--dry-run] [--from=<size>] [--all]
```

Without options it changes only the accounts still at 2 GiB, the old
default, on the assumption that nobody set those by hand; `--from` names
another value to move from; `--all` changes every account whose limit
differs from the profile's default, uncapped accounts included. Accounts
being deleted are left alone. It runs in the panel's background workers,
and the command follows it to the end (`--no-wait` returns at once; see
[Long jobs](../getting-started/elpanctl.md#long-jobs)); `--dry-run` changes nothing,
and the job's result lists each account it changed, or would change, with
its old and new limit (`--format=json` prints it as it is).

### Persistent services

An account's containers, and the services and timers its holder makes with
`systemctl --user`, run under the account's own systemd user manager. With
**Persistent services** off, that manager runs only while the account has a
session or an open code editor, and what runs in it stops when they end.
With it on, containers and enabled user services start at boot and keep
running without anyone signed in.

App servers, git servers, Matrix servers and the code editor don't need it:
the first request starts them.

A user manager holds about 5 MB, so the server keeps one up only while it
has something to run. Every hour `elpan-user-managers.timer` turns systemd's
*linger* off for the accounts with persistent services that have no
container, no unit of their own and no session, and moves the memory of the
managers that stay to the swap space, where the server has any. An account's
own programs never go to swap. To see what it finds for each account:

```
/usr/lib/elpan/systemd/bin/elpan-user-managers --status
```

## The AI cost budget

The account AI assistant spends money per request, so an account may use
it only within a budget: the rate-limiter notation with amounts in tokens,
the unit AI Site Builder counts in too (1 MTOK is $1 of model cost). A new
account has none, and none means the assistant is off for the account. `account view` shows the budget, how much of it is left and when
the window resets. The budget's notation and default and
`--reset-ai-budget` are in [AI assistant](../ai-features/ai-assistant.md),
the models it calls and turning AI off server-wide in
[AI models](../ai-features/ai-models.md). What an account's AI cost in a
month, whatever its limits, is on [AI Usage](../ai-features/ai-usage.md).

## AI Site Builder

[AI Site Builder](../ai-features/site-builder/index.md) has a limit of its own,
apart from the AI cost budget: an allowance in the rate-limiter notation,
credits, or both, in tokens. An account with neither has no AI Site Builder. What a change
of the allowance keeps, the grants and their order, and a reset are in
[Allowance and credits](../ai-features/site-builder/allowance-and-credits.md).

## Mail sent by scripts

The **Outgoing script-mail limit** caps the mail an account's programs hand
to `sendmail`: PHP's `mail()`, a contact form, a cron job. Such mail has no
mailbox sign-in, so the account's scripts and domains share one bucket. The
default, `100/PT1H/300`, is 100 messages an hour sustained with a burst of
300: generous for application mail, and a cap on a runaway script. Mail
over the limit is refused, not queued; the account holder sees it under
[Sendmail Failures](docset:account/email/sendmail-failures).

This limit is always on. An empty field in the admin app, or `default`
on the command line, means the panel's default, never unlimited. Mail sent
from a mailbox is not under it: each mailbox and send-only address has a
per-sender submission limit of its own,
`1/PT1M/60` by default (one a minute, burst 60), which the account holder
sets per address and `service mail edit --rate-limit` sets domain-wide
(`--enforce-rate-limit` makes the domain's value binding, `--enforce-rate-limit=off` releases it).

## Mailboxes

The **Mailboxes** limit counts the mailboxes on all the account's domains,
as the **Mailboxes** pool of a provider's
[allowance](../providers/allowance.md#the-pools) does. Forwarders and
send-only addresses don't count. The holder's next mailbox past the limit is
refused, in the account panel, its API and its MCP tools; one you add for
the account isn't. Lowering the limit removes nothing.

## Mailing lists

The four mailing list limits bound what one account's lists can do to the
server's outgoing mail: how many lists, how many members in each, how many
addresses one **Add Members** (or one API request) can hold, and the
largest post a list accepts. A list sends one copy of a post to each member,
so a 10 MB post to 1,000 members is 10 GB of mail; that is why a post has
its own size limit, under the mail server's. The panel refuses what crosses
a limit and tells the holder which one. See
[Mailing Lists](docset:account/email/mailing-lists) in the
account docs.

## Webhooks

The account's webhooks notify the holder's own systems of events in the
account. **Webhook endpoints** caps how many endpoints the account can
register; `0` turns the feature off for the account. The **Webhook delivery
limit** paces the deliveries to all of them, in rate-limiter notation: over
it, deliveries wait their turn and none is dropped. See
[Webhooks](docset:account/integrations/webhooks)
in the account docs. The server's own outgoing webhooks are a different
thing: [Webhooks](../integrations/webhooks.md).

## Domains

The **Domains** limit caps the domains an account holder can reach by
[adding domains themselves](./domain-claims.md): the holder can add one
while the account holds fewer than the limit. Every domain the account
holds counts, the ones you added included, and so does a domain below
another of its own (`shop.example.com` beside `example.com`) and an
inactive copy left or made by a [domain move](./domain-moves.md). Claims
still waiting for proof don't.

| Value | Admin app | `account edit` | Server API `dnsZoneLimit` | The holder |
| --- | --- | --- | --- | --- |
| None | `0` | `--domain-limit=0` | `0` | Adds no domain and removes none: you do both. |
| A number | `3` | `--domain-limit=3` | `3` | Adds up to that many, and removes its own. |
| No limit | empty | `--domain-limit=` | `""` | Adds any number, and removes its own. |

The default is 0, for new accounts and for every account that existed
before the limit did, and 0 always means none, never "no limit": the
feature is off for an account until you give it a number.

The limit doesn't bind you. **Add Domain** on the account's **Domains** tab
says how many the account holds against it, and warns when the account is
at or over it, but adds the domain all the same. Lowering the limit below
what the account holds removes nothing; it only stops the holder adding
more. Lowering it to 0 also stops the holder removing domains, but not a
removal already started. The **Domains** tab shows the count and the limit, and
`account view` the limit (`limits.dnsZoneLimit`).

## Deployments from git

An account's [deployments from git](../websites/deployments.md) build the
holder's code as the account, inside its memory, CPU and process limits,
and keep their releases in its home, under its storage limit; the three
limits here bound the rest. **Deployments** counts the account's
deployments: lowering it, to 0 included, refuses new ones and leaves the
existing ones deploying. **Deploy run time limit (minutes)** covers a run
from the fetch to the end of the build: a build still going is stopped
with every process it started, the run fails, and the live release keeps
serving. A longer limit holds a [deploy worker](../websites/deployments.md#the-deploy-workers)
longer, so a few long builds can make other accounts' runs wait. There is
no monthly budget of build minutes.

## Application servers

**Application servers** is how many
[app servers](docset:account/web-hosting/app-servers) the holder can make.
The default is 0. Accounts that had **Persistent services** when the limit
arrived have no limit, as before. Lowering the limit below what the account
has removes and stops nothing.

An app server that gets no request for the **idle time** stops, and the next
request starts it again; a stopped one costs about 0.25 MB. The idle time also
holds for the account's git and Matrix servers. A longer one saves visitors
the wait for a slow start, and keeps the program's memory in use for longer.
A new value takes effect when each program next starts.

`elpanctl appserver create --idle-time=<seconds>` gives one app server an
idle time of its own. Without persistent services it can only be shorter
than the account's; with them, it can be longer, and `0` never stops the
program.

## Git servers

An account holder can host a [git server](../websites/git-servers.md) for
the domain users of the account. The default is 0, for new accounts and
for every account that existed before the limit did, so the feature is off
until you give an account, or its hosting plan, a number. Lowering the limit
below what the account has removes nothing. A git server runs inside the
account's memory, CPU and process limits, and its repositories count
against the storage limit; it has no share of its own.

## Matrix servers

An account holder can host a [Matrix server](../websites/matrix-servers.md)
for each mail domain of the account. The limit works as that of git servers
does: 0 by default, and nothing is removed when it is lowered. A server
with people connected keeps running, so give the account memory for it: about 50 MB to begin with, more for busy rooms.

## The rate-limiter notation

In the admin app, the bandwidth limit, the AI budget, AI Site Builder's
allowance and the script-mail limit are an amount and a period, such as 4
MTOK every 30 days;
the period **Custom** takes the notation below instead. On the command
line, in the server API and for the webhook delivery limit you always write
the notation.

The bandwidth limit, the AI budget, the script-mail limit, the webhook
delivery limit, AI Site Builder's allowance and its free questions share it,
with the duration in ISO 8601 (`PT1M` one minute, `PT1H` one hour, `P7D`
seven days, `P1M` one month). An amount takes the suffixes of a
[size](#sizes): `100G`, `4M`.

| Form | Policy | Example |
| --- | --- | --- |
| `<limit>/<duration>` | Sliding window: at most this many in any such period. | `60/PT1M` |
| `<limit>/<duration>/<burst>` | Token bucket: this many per period sustained, up to the burst at once. | `100/PT1H/300` |
| `fixed:<limit>/<duration>` | Fixed window: the allowance refills when the period ends. | `fixed:10000/PT24H` |
| several, separated by commas | All of them apply together. | `60/PT1M,2000/PT1H` |

A fixed window of the bandwidth limit follows the calendar: `fixed:100G/P1M`
starts again on the 1st, `fixed:20G/P1D` at midnight, in UTC. For the others a
fixed window starts with the first use in it.

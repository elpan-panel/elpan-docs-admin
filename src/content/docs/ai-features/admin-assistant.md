---
title: The administrators' assistant
description: The AI Assistant in the admin app. What it reads, how its changes are applied, its sandbox, who pays, and the administrators' budget.
sidebar:
  order: 3
---

The admin app has an AI Assistant of its own, in a side panel like the
account holders' ([AI assistant](ai-assistant.md)): you ask about the
server in your own words, it reads what it needs, and when something should
change it proposes the change for you to apply. It is off until you turn on
**AI Assistant for administrators and hosting providers** in the **AI
Assistant** section of [AI models](ai-models.md), and it needs the same
agent, models and licence as the account holders' assistant. The two
switches are apart: you can give the administrators an assistant and not the
accounts, or the reverse.

The same switch lets hosting providers' staff have one in the provider
panel, but turning it on gives it to no provider: each also needs an AI
budget for its staff, which you set in [its
allowance](../providers/allowance.md#the-staffs-ai-assistant).

## What it reads

It reads through the admin app's MCP server, with a token of yours that is
read-only, lasts minutes and serves one conversation. It sees what you see
in the admin app: accounts, hosting providers, plans, mail queues and logs,
DNS, certificates, tasks, backups, the firewall, the licence. An answer that
needs a long list, such as every account on a server of 2,000, is written to
a file the assistant searches rather than read whole.

It cannot read an account holder's files or mailboxes, nor run anything on
the server. For what only a root shell can do, it tells you which
`elpanctl` or `elpan-maint` command to run.

## It proposes, you apply

A change is an `elpanctl` command with its arguments, such as
`account suspend tambora`. The assistant cannot run it. The chat shows the
command's form filled in as it proposed, and you apply it, change it first,
or decline. Applying runs the command as you, in your session, with your
own access:

- an administrator whose access is read-only (`all:readonly`) can ask the
  assistant anything and apply nothing;
- a command that asks first, such as deleting a plan, asks you in the form;
- the record of the change names you, with a mark that the assistant
  proposed it.

Commands that hand out a credential, such as a server API key, are never
proposed.

## Its sandbox

For the files it works on (a long list, a draft, a report) the assistant has
a scratch directory per conversation, `/var/lib/elpan/scratchpad/<conversation>`,
and a shell and an editor that reach nothing else. They run as a system user
of their own, `elpan-ai-scratch`, with no network, and the server's own
directories (`/home`, `/var/lib/elpan`, `/etc/elpan`, `/root`) are empty
there. So nothing an account holder put in a page the assistant read can
make it send the server's data out, or change the server. All the scratch
directories together are capped, at 4 GiB by default.

## Who pays

The server pays for its administrators' assistant, at the
[models' prices](ai-models.md#what-a-call-costs), whatever the accounts'
budgets. It has no limit unless you set one: **Administrators' AI budget**,
in the notation of an account's AI cost budget ([The budget](ai-assistant.md#the-budget)),
one budget shared by every administrator. `fixed:5000000/P30D` is 5 MTOK
($5) every 30 days. When it is spent, a conversation stops until the window
refills.

[AI Usage](ai-usage.md) shows what each administrator's assistant cost in a
month.

## Conversations

A conversation belongs to the administrator who started it: another
administrator neither sees it in the list nor opens it. Removing an
administrator removes their conversations.

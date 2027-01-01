---
title: AI assistant
description: The account AI assistant from your side. The agent, where its models come from, the per-account budget, turning it off, and inspecting conversations.
sidebar:
  order: 2
---

The **AI Assistant** in an account's panel is an agent that works inside
that account, with shell and file access as the account's own user and the
panel's operations through its MCP server, and asks the account holder
before it changes anything.
[AI Assistant](docset:account/ai/ai-assistant) in the
account docs describes what the account holder sees; here is who pays,
how to turn it off, and what the server keeps.

The agent, `elpan-ai-agent`, runs as its own system user; every command and
file edit it makes runs as the account's user, in a sandbox, so it can do
nothing the account holder could not. It is one of the components a server
can be without, and without it no account sees the assistant:
[Sizing profiles](../operations/sizing-profiles.md) says which profile leaves it out. On the tiny and small profiles it starts on demand and exits
after 15 minutes idle; the first answer then takes a few seconds.

Its models, and those of AI Site Builder, are set on
[AI models](ai-models.md): a provider and your key, or a LiteLLM proxy for
a fleet. Off there hides the assistant from every account, and so does
turning off **AI Assistant for account owners** in its **AI Assistant**
section, which leaves the models to AI Site Builder and to
[the administrators' and hosting providers' assistants](admin-assistant.md).

## The budget

Each account has an *AI cost budget*: how much the assistant may spend
for it, in the [rate limit notation](../accounts/rate-limit-notation.md) with amounts in tokens, the unit AI
Site Builder counts in too. A token is a millionth of a US dollar of model
cost, and the admin app shows 500,000 of them as `500 kTOK`:
`fixed:500000/PT3H,fixed:5000000/P7D` is 500 kTOK ($0.50) every 3 hours
and 5 MTOK ($5) every 7 days. The panel debits the account at
[the models' prices](ai-models.md#what-a-call-costs) and pauses the
conversation when the budget is spent, until the window refills. What the
assistant cost each month is on [AI Usage](ai-usage.md).

An account has no budget until you give it one, and no budget means the
assistant is off for that account.

```
elpanctl account edit <username> --ai-rate-limit="fixed:500000/PT3H,fixed:5000000/P7D"
elpanctl account edit <username> --ai-rate-limit=default
elpanctl account edit <username> --ai-rate-limit=
elpanctl account edit <username> --reset-ai-budget
```

`default` is `fixed:10000/PT24H`, 10 kTOK (one cent) a day. An empty
value bars the account from the AI features. `--reset-ai-budget` starts a
fresh window now, without waiting for the current one to end; it is
refused for an account without a budget, and given with `--ai-rate-limit`
it starts the new budget's window. `account view` shows what is left of
the budget (`aiBudget`: `remainingTokens` of `limitTokens`) and, once
nothing is, when the window frees up (`resetsAt`). In the admin app the
same budget is the **AI cost budget** field of the account form; an empty
field bars the account. See [Limits](../accounts/limits.md).

:::note[A second limit, on the agent]
Independently of the budget, the agent stops any single run that costs
more than 3 MTOK ($3); the account holder can continue the conversation.
:::

:::note[AI Site Builder is apart]
[AI Site Builder](site-builder/index.md) runs on the same agent
and the same settings, with two purposes of its own and its own limit. It
never spends the assistant's budget, nor the assistant its. By default the
assistant hands a request to build a site to AI Site Builder; a server
setting lets it build sites itself ([The assistant and AI Site Builder](site-builder/index.md#the-assistant-and-ai-site-builder)).
:::

## Conversations

The panel keeps every conversation's message log; the agent keeps its own
event history under `/var/lib/elpan/ai-agent/persist/`, readable by the
daemon only. Both are pruned: the panel deletes conversations with no
activity for two months, nightly, and a daily timer of the agent removes
its history older than 60 days.

```
elpanctl assistant conversation list --account <username> --since "-7 days"
elpanctl assistant conversation view <conversation-id>
elpanctl assistant conversation view <conversation-id> --payload
elpanctl assistant conversation message view <message-id>
```

`list` filters by account (its username or ID), time window (`--since`,
`--until`, a date or a time relative to now) and `--limit` (100 by default,
1000 at most), the most recently active first; `view` shows a conversation,
its latest outcome with the account holder's verdict, and a one-line
summary of each event, or the full event payloads with `--payload`;
`message view` shows one message with its payload, and for a model's
answer the model, the tokens and the cost.

These commands run in a root shell on the server only. A conversation is
what the account holder told the assistant and what it read in their
files on the way, so an API key, whatever its scope, cannot read them
([From another machine](../getting-started/elpanctl.md#from-another-machine)),
and the admin app does not show them.

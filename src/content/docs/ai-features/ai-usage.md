---
title: AI Usage
description: "What the server's AI cost each month, for whom, for what and on which model: what is counted and what is not, at which price, a model with no price and how to fix it, refunded runs, comparing with the model provider's bill or with a LiteLLM proxy, how long the figures are kept, and elpanctl server ai usage and account ai usage."
sidebar:
  order: 1.5
---

What the server's calls to AI models cost, by month, for whom, for what and
on which model: **AI Usage**, in the admin app's **Accounts** section, or
`elpanctl server ai usage`. A hosting provider and an account each have an
**AI Usage** tab with their own figures. A provider also sees its figures
in the provider panel, without the models' names, and an account holder
sees [theirs](docset:account/insights/ai-usage/) in tokens alone.

A token here is the unit of the [budgets](ai-assistant.md#the-budget) and
of [AI Site Builder's credits](site-builder/allowance-and-credits.md), a
measure of cost: 1 MTOK is $1.

## What is counted

Every call that the server's AI agent makes to a model:

- the accounts' [AI Assistant](ai-assistant.md), with the small jobs around
  a conversation: checking that a message is about hosting, naming the
  conversation, summing up a long one;
- [AI Site Builder](site-builder/index.md), whatever paid for it, the free
  questions included;
- the assistants of the [administrators](admin-assistant.md) and of the
  [hosting providers' staff](../providers/allowance.md#the-staffs-ai-assistant);
- the [**Test**](ai-models.md#test) on **AI Models**.

What runs on somebody else's model is not here, and not on your bill:

- the AI apps that people connect over MCP, to
  [the server](connect-an-ai-client.md), to
  [an account](docset:account/ai/mcp-server/) or to
  [a mailbox](mailbox-mcp-server.md);
- an account's own scripts and applications that call a model provider with
  a key of their own.

:::note[Who paid is on another page]
**AI Site Builder** › **Usage** says how much of each account's building was
paid by its allowance, its credits, or you
([The usage report](site-builder/allowance-and-credits.md#the-usage-report)).
It leaves refunded runs out; **AI Usage** has them, so for the same days its
figure for AI Site Builder is higher by what was refunded.
:::

## The price is the one at the time of the call

A call's cost is worked out when it is made: at the prices saved on
[AI models](ai-models.md) in Direct mode, at the proxy's in proxy mode. It
is never worked out again. A price you change counts from then on, and the
months before it stay as they are.

So the figures are as right as your prices. When a provider raises a price,
they are too low until you apply the current preset or edit the price.

### A model with no price

The cost of its calls is missing from every figure; only its model tokens
are there. It is also missing from the budgets: the assistant and AI Site
Builder run for free on such a model, and your provider bills you all the
same.

Direct mode does not save a model without a price, so the place to look is
the LiteLLM proxy. Give the alias its input, output and cache prices in the
proxy's `config.yaml`, then:

```
./llmctl restart
./llmctl check --live
```

and restart `elpan-ai-agent.service` on each server to have the prices at
once. The calls already made stay without a cost, so the warning stays on
the page of that month; what they cost is on the provider's bill.

:::note[A free model behind a proxy looks the same]
A proxy answers $0 both for a model that is free and for one it has no price
for, so a model on your own hardware behind a proxy is reported as having no
price. Nothing needs fixing then. In Direct mode a price of 0 is a price,
and there is no warning.
:::

## Refunded runs stay in the cost

When an AI Site Builder run fails on the server's side, the account gets
its tokens back, but the provider bills you for the calls. The cost
therefore includes them, and **Refunded** says how much of it they are. What
an account used and kept is the cost less the refunds, which is the figure
its holder sees and the one to charge for.

## Compare with the provider's bill

Compare one whole month, by model:

```
elpanctl server ai usage --group-by=model --month=2026-11
```

Look at the model tokens first (`modelInputTokens`, `modelOutputTokens`),
then at `usd`. If the tokens agree and the dollars do not, the prices on
**AI Models** are not the ones the provider charges. `modelInputTokens`
includes the input read from and written to the model's cache; some
providers list those on lines of their own, so add them up first.

A small difference is normal:

- **The period.** Months and days here are UTC; the provider's may not be,
  and an invoice may not follow the calendar month.
- **What a price per token does not say**: tax, a gateway's fee, a discount,
  a higher rate for very long prompts.
- **Calls that never reported back.** A call cut off halfway, for example by
  a restart of the server, can be on the bill and not here. So is the
  check of a new AI Site Builder request that is turned away, a fraction of
  a cent.

A large one usually means that something else uses the same key. Give each
server a key of its own, and nothing but the server.

A model called `elpan/…` in the list is a purpose, not a model: the proxy
does not say which model is behind that alias, or the calls are older than
this count.

### Behind a LiteLLM proxy

The proxy's prices are the ones used here, so its own figures should be
close to these, and it is the proxy you compare with the provider. On
elpan-llm-proxy:

```
./llmctl key list
./llmctl customer tambora
```

The first gives the spend of each server's key, the second that of one
account. Both are running totals, not a month's; the proxy's admin page has
the spend by date. The proxy knows an account by its username, the
staff of a provider together as `provider:<name>`, and an administrator as
`admin:<username>`. Accounts with the same username on two servers are one
customer to it.

## How long the figures are kept

| Figures | Kept |
| --- | --- |
| Days | 400 days. An older month has its total and no chart. |
| Months of an account or a hosting provider | As long as it exists. |
| Months of the whole server, its administrators and tests included | 25 months. |

Deleting an account deletes its figures. The server's months keep what it
cost, without its name, so the accounts listed for a past month can add up
to less than the month's total. A provider's figures are those of the
accounts it has now: an account that moves takes its past months along.

On a server that ran the assistants before it counted them, the page says
from which day they are in the figures. Before that day it has AI Site
Builder, and the administrators' cost without its model tokens.

## From the command line

```
elpanctl server ai usage
elpanctl server ai usage --group-by=account --month=2026-11 --limit=20
elpanctl server ai usage --group-by=month --since=2026-01-01
elpanctl server ai usage --group-by=person --provider=bromo-hosting
elpanctl account ai usage tambora --by=day --month=2026-11
elpanctl account ai usage tambora --by=month
```

- Without a period, both give this month so far. `--by=month` gives the past
  12 months.
- `tokens` and `usd` include the refunds; `refundedTokens` is their part. To
  charge for an account's use, take `tokens` less `refundedTokens`.
- `unpricedReports` above 0 means that part of the cost is missing.
- `--group-by=purpose` is on the command line only. It says how much goes to
  the conversations themselves (`elpan/assistant`) and how much to the small
  jobs around them.
- `--group-by=provider` adds up a provider's accounts and its staff;
  `--group-by=person` has the staff users and the administrators.

The [server API](../integrations/server-api.md) has the same reports, and
an `all:readonly` key can read them. `account view` has the account's
current month as `usage.ai`.

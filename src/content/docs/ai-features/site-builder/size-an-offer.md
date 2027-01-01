---
title: Size an offer
description: "Turning AI Site Builder into something you sell: what a site costs you on the model, five offers that work (a site with every plan, a monthly subscription, a session window for agencies, a subscription that saves up, top-ups) with their worst case, the two rules for sizing an allowance and the worst month of a fixed window, a sliding window and a token bucket, and the account holders who bring their own AI."
sidebar:
  order: 4
---

The panel meters and limits; your billing system sells. What you offer is
an [allowance, credits, or both](allowance-and-credits.md), and what it
costs you is what your model provider charges for the tokens holders
spend, plus the free questions and the overage, which nobody pays you
for. You set the retail price and keep the whole margin.

## What a site costs you

Measured in December 2026 on small business sites, at list prices, with
the same model behind both purposes. Your own figures are in the
[usage report](allowance-and-credits.md#the-usage-report), by model alias
with `--group-by=alias`:

| Model | The plan | A landing page | Five pages | One change, on average |
| --- | --- | --- | --- | --- |
| Claude Sonnet 5.5 | $0.08 to $0.16 | $0.24 | $0.45 to $0.63 | $0.10 |
| Claude Opus 5.5 | $0.30 to $0.41 | $0.85 | $1.22 | $0.20 (calculated) |
| GPT-6.2 Sol | $0.28 to $0.33 | $0.59 | $0.93 | $0.25 |
| Gemini 4 Neon | $0.21 to $0.28 | $0.42 | $0.76 | $0.25 |
| Qwen4 Max | $0.07 | $0.27 | $0.50 | $0.07 |
| MiniMax M4 | $0.10 to $0.15 | $0.12 | $0.56 | $0.07 |
| GLM 5.4 | $0.06 | $0.18 | $0.64 | |

An empty cell was not measured. *Calculated* is Claude Sonnet 5.5's token
counts at Claude Opus 5.5's prices. On the rest of this page, a
Sonnet-class model costs what Claude Sonnet 5.5 does, a frontier model
what Claude Opus 5.5 does, and the open models are MiniMax M4 and GLM 5.4.

The model behind `elpan/builder` sets the price of a first version, and
the one behind `elpan/builder-edit` the price of the plan before it and of
everything after it ([AI Site Builder](./index.md#the-models)). A token is
a millionth of a dollar of that cost, so a five-page first version on
Claude Sonnet 5.5 is about 0.6 MTOK.

A model's price per token is a poor guide. GPT-6.2 Sol has Claude Sonnet
5.5's prices and cost up to two and a half times as much, because less of
what it read came from the cache. An open model takes more steps to do the
same work: it saves at best half on a landing page, nothing on five pages,
and about a third on a change. It can also take several times as long:
five pages took one of them 19 minutes, and the other models three to
seven.

### The free questions are your cost

The plan is not in the holder's bill: a question, and the plan before a
build, are free to the holder up to the
[Free questions](allowance-and-credits.md#the-free-questions) setting, and
you pay for them. A question costs about as much as a change. At the
default, 20 in any 30 days, one account that uses them all costs you $2 to
$3 in 30 days. Think of that before you raise it: `20/P1D` can cost about
$2 a day, more than most subscriptions bring in.

## Five offers

With a Sonnet-class model behind both purposes. The worst case is what the
allowance or the credits let through; the free questions come on top:

| Offer | Setting | What the holder gets | Worst case for you |
| --- | --- | --- | --- |
| **A site with every plan** | No allowance; starting credits of 3 MTOK (`3000000`). | One five-page site and about twenty changes; more by top-up. | $3, once, and only from accounts that use it. |
| **A subscription**, about $5 a month | `fixed:4000000/P30D`: 4 MTOK in 30 days. | A new five-page site and about thirty changes, each month. | $4 in 30 days. |
| **A subscription with a session window**, for agencies | `fixed:1500000/PT5H,fixed:6000000/P7D`: 1.5 MTOK in five hours, 6 MTOK in seven days. | A site and its changes in one sitting, several sites a week. | About $26 a month. |
| **A subscription that saves up** | `100000/P1D/2000000`: up to 2 MTOK at once, 100 kTOK more each day. | A first version and its first changes at once, then about a change a day; a quiet week saves up for a bigger one. | $5 in 30 days. |
| **Top-ups**: 3 MTOK for about $5 | A grant of 3 MTOK (`3000000`), `top_up`, valid three months. | About thirty changes, or what the allowance did not cover. | $3 a top-up. |

The settings go on a [hosting plan](../../accounts/hosting-plans.md), on the
account, or on your billing system's product
([Billing systems](docset:fleet/billing-systems#ai-site-builder)).

## Two rules for an allowance

- **The slowest part is the monthly cost.** The worst case in a month is
  the least of what each part lets through in 30 days. A
  shorter part beside the slowest spreads the use over the days; it
  does not lower the bill.
- **A part smaller than a first version builds nothing.** A first
  version takes 200 to 700 kTOK on a Sonnet-class model, and up to about
  1.2 MTOK on a frontier model, and the allowance alone pays no more
  than a window's amount or a bucket's burst at a time. A small part
  needs starting credits beside it, or the first site cannot be made at
  all.

What a part lets through in 30 days:

| Part | Worst month | Example |
| --- | --- | --- |
| Fixed window | Its amount × 30 days ÷ its length. | `fixed:6000000/P7D`: 6 × 30 ÷ 7, about 25.7 MTOK, about $26. |
| Anchored window | The same, or its amount for `P1M`. | `anchored:4000000/P1M`: 4 MTOK, $4. |
| Sliding window | About the same: its amount × 30 days ÷ its length. | `6000000/P7D`: about 25.7 MTOK. |
| Token bucket | Its burst, plus its refill over 30 days. | `100000/P1D/2000000`: 2 + 0.1 × 30 = 5 MTOK, $5. |

## What the numbers say

- A change costs the holder about $0.17 on top-up credits priced as
  above.
- A first version on a frontier model costs two to four times what it
  does on a Sonnet-class one, and an open model saves money only on small
  sites. To compete on price, include the first site with the plan and
  earn on changes.
- With no billing work at all, give starting credits and stop there: a
  site with every plan, and nothing more to sell or to track.

:::tip[Holders with their own AI]
An account holder who already pays for an AI assistant of their own,
such as Claude or ChatGPT, can build on their own plan through the
account's [MCP server](docset:account/ai/mcp-server). That
costs you nothing and uses none of your models. AI Site Builder is
for the holder who has no such plan and wants a button.
:::

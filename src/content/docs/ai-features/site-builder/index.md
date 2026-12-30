---
title: AI Site Builder
description: "AI Site Builder from the operator's side: what it is, the four things that turn it on for an account (the AI agent, models for its two purposes, elpan/builder and elpan/builder-edit, the server's automatic preview domain, an allowance or credits), and how the AI assistant and AI Site Builder stay apart: the server setting that refers site building to AI Site Builder or lets the assistant build sites itself."
sidebar:
  order: 0
---


**AI Site Builder**, in an account's panel, builds a static site (HTML and
CSS) from what the account holder describes. An agent writes it into a working copy in the
account's home, the holder looks at it on a preview address of its own,
asks for changes, and publishes it to one of the account's websites. The
live site is files in the account, like any other, and keeps working
whatever happens to the holder's credits.

It runs on the same agent as the [AI assistant](../ai-assistant.md),
as a second product with its own models, its own limit and its own rules.
It has no shell and no panel tools: it reads and writes only the files of
the site it builds.

AI Site Builder is a standard feature of every license; no add-on turns it
on. Its cost is what your model provider charges, and you decide what
account holders get and what you charge them.

## What turns it on

An account has AI Site Builder when the server has the first three and the
account has the fourth:

1. **The agent**, `elpan-ai-agent`, installed and given its models, as for
   the assistant ([AI models](../ai-models.md)). A
   [sizing profile](../../operations/sizing-profiles.md) without it has
   neither.
2. **Models for its two purposes**, [below](#the-models).
3. **The server's preview domain** is ready: an automatic
   `<slotid36>.elpan.dev` domain provided by the server's active paid
   license (or a trial license with preview enabled), under which every
   account's previews are served
   ([Preview domain and previews](preview-domain.md)). Its DNS records and
   wildcard certificate are managed centrally by Elpan; accounts need no
   domain or DNS of their own.
4. **An allowance, credits, or both** for the account
   ([Allowance and credits](allowance-and-credits.md)). An account with
   neither has no AI Site Builder.

The assistant's [AI cost budget](../../accounts/limits.md#the-ai-cost-budget)
plays no part: AI Site Builder has its own limit, and an account can have
one without the other. A provider's accounts are the exception: they get
AI Site Builder only if the provider may give its accounts AI
([Allowance and credits](allowance-and-credits.md#hosting-providers)).

## The models

AI Site Builder has two purposes of its own, beside the four of the
assistant:

| Purpose | For | What it needs |
| --- | --- | --- |
| `elpan/builder` | The first version of a site, a redesign. | Design quality; long, correct HTML and CSS. |
| `elpan/builder-edit` | Questions, the plan before a build, small changes, fixes after a failed check. | Speed and a low price for cached input. |

They come as a pair: without a model for both, no account is offered AI
Site Builder, and it never falls back to `elpan/assistant`: the assistant's
model has the assistant's price, and a fall-back would spend money at a
rate you never set for building.

In Direct mode the provider's preset gives both a model and its prices,
and **Advanced** on [AI models](../ai-models.md) changes them;
leaving both empty there turns AI Site Builder off on the server. The same
model behind both is the safe choice. An open model behind
`elpan/builder-edit` makes a change about a third cheaper; behind both, it
saves little on a site of several pages and can take several times as long
([Size an offer](size-an-offer.md)).

Behind a LiteLLM proxy, the proxy must serve both as aliases.
[elpan-llm-proxy](https://github.com/elpan-panel/elpan-llm-proxy)'s
`config.example.yaml` has them with their prices; add them to
`config.yaml`, then:

```
./llmctl restart
./llmctl check        # says whether AI Site Builder can run
./llmctl key sync     # lets the servers' existing keys call the new aliases
```

and restart `elpan-ai-agent.service` on each server to have them at once
([LiteLLM proxy](../ai-models.md#litellm-proxy)).

:::caution[An unpriced alias builds for free]
Behind a proxy, what a run costs is the price the proxy reports for the
alias. An alias without a price is billed $0.00: the holder's allowance
and credits never move, and your provider bills you all the same ([AI
Usage](../ai-usage.md#a-model-with-no-price) names such a model). State
the input, output and cache prices of both aliases in `config.yaml`, and
run `./llmctl check --live` after every change of model.
:::

## The assistant and AI Site Builder

The assistant fixes and configures; building a site is AI Site Builder's job.
When an account holder asks the assistant for a new site or a redesign,
it answers with a card that opens AI Site Builder with the request, instead
of building the site out of the assistant's budget. AI Site Builder does the
same the other way: a question about mail or DNS gets a card that opens
the assistant. Both refuse a page that imitates another organization's
sign-in or payment page, since the complaint about a phishing page comes
to you.

Whether the assistant refers site building to AI Site Builder is a choice
for the server, **The AI Assistant and site building**, under **AI Site
Builder** › **Settings** › **Edit**, or:

```
elpanctl server edit --assistant-site-building=allow
elpanctl server edit --assistant-site-building=refer
elpanctl server view        # assistantSiteBuilding
```

| Choice | Option | The assistant |
| --- | --- | --- |
| **Refer to AI Site Builder** (the default) | `refer` | Answers a request to build or redesign a site with the card, and hands a conversation over with the same card when it turns into building one. What it writes itself in one conversation, file contents and the text of commands, is capped at 64 KiB; past that the write is refused, the run pauses and the card is shown. |
| **Build sites itself** | `allow` | Builds a site when asked, with no card and no cap, as any other work: each write waits for the holder's approval, and it is paid from the account's [AI cost budget](../../accounts/limits.md#the-ai-cost-budget) at `elpan/assistant`'s price. |

The cap counts only what the model writes. What a tool produces from it,
an application installer, `composer install`, an archive unpacked, does
not count, and a fix never comes near it. To change it, set
`ELPAN_AGENT_AUTHORED_CAP_BYTES` (bytes, 65536 by default) in
`/etc/elpan/ai-agent/env` and restart the agent.

Choose **Build sites itself** where nobody needs keeping apart: a server
whose accounts have no AI Site Builder (no allowance and no credits), or a
server with one account, such as a Personal license's. Under it, the
assistant's budget, sized for help, pays for building, and a site costs
many times what a fix does. A page that imitates another organization's
sign-in or payment page is refused under either choice.

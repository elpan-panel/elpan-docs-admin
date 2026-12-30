---
title: AI models
description: "The models behind the AI assistant and AI Site Builder: the AI models page and elpanctl server ai, the three modes (Off, Direct to a provider with your key, a LiteLLM proxy for a fleet), the presets and when to take them again, the settings as YAML for many servers, the env file read before the first save, Test and its errors, spend limits at the provider, and free local models."
sidebar:
  order: 1
---

Which model answers the [AI assistant](ai-assistant.md) and
[AI Site Builder](site-builder/index.md), with which key, at
what price. The agent behind both never names a model: each call asks for
a *purpose*, `elpan/assistant` for the assistant's conversations,
`elpan/summarizer`, `elpan/classifier` and `elpan/condenser` for the small
jobs around them, and [two for AI Site Builder](site-builder/index.md#the-models).
Set the model of each on **AI Models**, in the admin app's **Accounts**
section, or with `elpanctl server ai`, in one of three modes:

| Mode | Who calls the model | For |
| --- | --- | --- |
| **Off** | Nobody. Accounts see neither the assistant nor AI Site Builder. | A server without AI. |
| **Direct** | This server, with your key at the provider. | One server or a few: nothing else to run. |
| **LiteLLM proxy** | A LiteLLM proxy you run, with this server's key on it. | A fleet: the provider keys in one place, a budget per server, a model changed for every server at once. |

Saved, the settings reach the agent within seconds, and it restarts with
them. Accounts see the assistant only while the settings serve it, and AI
Site Builder only while its two purposes have a model as well.

:::note[What leaves the server]
What the account holder writes, and what the assistant reads in their
files to answer, goes to the provider that serves the purpose, under that
provider's terms for API data. In proxy mode it goes through your proxy
first. A model on your own hardware keeps it in your network.
:::

## Direct

Choose a **Provider** and give its **API key**: every purpose takes the
model and the prices of that provider's preset. The presets cover
Anthropic, OpenAI, Google AI Studio (Gemini), Alibaba Cloud Model Studio
(Qwen) and OpenRouter, and come with the server's updates as providers
change models and prices. Until you apply the current preset again, the
accounts are billed at the prices you saved, even where the provider's
have gone up since: after an update, look at the page, or at `server ai
view`, and apply it with **Apply current preset** or `--preset`.

```
elpanctl server ai edit --mode=direct --provider=anthropic --api-key
elpanctl server ai edit --preset
elpanctl server ai edit --model-assistant=anthropic/claude-sonnet-5-5
elpanctl server ai view
```

`--api-key` with no value asks for the key without echo, or reads it from
standard input when that is not a terminal, so it never shows in the
process list or the shell's history. `--provider` takes `anthropic`,
`openai`, `gemini`, `dashscope`, `openrouter` or `openai_compatible`; a
model is a LiteLLM model string, `<provider>/<model>`. `--price-<purpose>`
gives prices in USD per million tokens, `input,output` or
`input,output,cache-read,cache-write`, and a model a preset knows takes the
preset's when none are given.

**Advanced**, on the page, sets each purpose's model and prices, and adds
**Another connection** for the purposes that name it: a second provider,
or a local model for the small purposes.

- **Alibaba Cloud Model Studio**: a key works only in the region of its
  account, and is refused with a 401 in another. On the command line the
  default is the international (Singapore) endpoint; a China (Beijing) key
  needs `--api-base=https://dashscope.aliyuncs.com/compatible-mode/v1`.
- **OpenAI-compatible server (Ollama, vLLM…)**: no preset. Its URL goes in
  **Endpoint** (`http://<host>:11434/v1` for Ollama; plain `http://` is
  allowed for this provider only), each purpose's model is
  `openai/<model name>`, and you give the prices. The key may be empty. A
  gateway of your own that speaks the OpenAI API fits here too.

The keys are kept in the panel's database and never shown again: the page,
`server ai view` and the YAML show `********` and the last four
characters. The account's user can read neither the key nor the agent's
memory.

A saved key is only sent to the address it was saved for. When you change a
connection's provider or endpoint, or the proxy's URL, give the key again,
even if it's the same one.

:::caution[Set a spend limit at the provider]
In Direct mode nothing stands above the provider key: each account's
budget caps that account, but no cap covers the whole server. Give each
server a key of its own, and set a monthly spend limit and an alert on it
at the provider.
:::

## LiteLLM proxy

[elpan-llm-proxy](https://github.com/elpan-panel/elpan-llm-proxy) is a
reference deployment, not part of the platform: one LiteLLM behind Caddy
on a small VPS, with Postgres for its keys and spend. Any LiteLLM proxy
that serves the six purposes as aliases, with their prices, works in its
place. Installing and running it is in the
[fleet manager docs](docset:fleet/ai-models). On it, `./llmctl key create <server>` mints a server's key, with a
spend limit of its own if you give `--budget`; `key list` shows each
server's spend, `key revoke` cuts one off, and `config.yaml` maps each
alias to a real model and its price. On the server:

```
elpanctl server ai edit --mode=proxy --proxy-url=https://llm.kerinci-data.test --proxy-key
```

`--proxy-key` reads the key as `--api-key` does. One key per server, never
the proxy's master key, so each can be budgeted and revoked on its own. If
the proxy is down, the AI features are down on every server it serves, and
nothing else is.

The proxy decides which model answers each alias and what it costs. The
agent reads the proxy's aliases and prices when it starts and again within
the hour; to have a change at once on a server:

```
systemctl restart elpan-ai-agent.service
```

## Many servers: YAML

`elpanctl server ai export` writes the whole configuration as YAML, in the
form of a LiteLLM proxy's `config.yaml`, and `server ai import` replaces it
with one; **YAML** on the page does both. The same file gives every server
the same settings:

```yaml
elpan_settings:
  mode: direct
model_list:
  - model_name: elpan/assistant
    litellm_params:
      model: anthropic/claude-opus-5-5
      api_key: &anthropic sk-ant-REPLACE-WITH-THE-KEY
  - model_name: elpan/summarizer
    litellm_params: &small
      model: anthropic/claude-haiku-5-5
      api_key: *anthropic
  - model_name: elpan/classifier
    litellm_params: *small
  - model_name: elpan/condenser
    litellm_params: *small
  - model_name: elpan/builder
    litellm_params: &builder
      model: anthropic/claude-sonnet-5-5
      api_key: *anthropic
  - model_name: elpan/builder-edit
    litellm_params: *builder
```

```
elpanctl server ai import ai-models.yaml --dry-run
elpanctl server ai import ai-models.yaml
```

For proxy mode the file is the `elpan_settings` block alone, with
`proxy:` holding `api_base` (the proxy's URL) and `api_key`.

- **The whole configuration is replaced**, or nothing is: every error is
  listed with its line before anything is saved. `--dry-run`, and
  **Review** on the page, show what would change.
- **Prices are per token**, as LiteLLM writes them, in `model_info`
  (`input_cost_per_token`, `output_cost_per_token`, and the cache prices),
  where the page and `--price-<purpose>` take them per million tokens. A
  model a preset knows may leave them out, as above, and takes the
  preset's.
- **A masked key keeps the key saved** with those last four characters for
  the same address (the provider and its `api_base`), so an export imported
  back keeps its keys. Where you changed the address, and on another
  server, give the key itself.
- **A proxy's own `config.yaml` can be imported.** Its anchors and `<<:`
  merges are read; entries that are not `elpan/…` and its other settings
  are skipped and listed. Two entries for one alias are refused (the panel
  takes one model per purpose), and so is `os.environ/NAME`: the panel has
  no such environment, so give the value itself.

A file with real keys in it is a secret: keep it as your configuration
management keeps the others, and have it pipe the file in, `-` standing
for standard input.

`server ai edit` and `server ai import` run in a root shell on the server
only, since a key passes through them; `view`, `export` and `test` also
work with a [server API key](../getting-started/elpanctl.md#from-another-machine).

## Before the first save

Until these settings are saved for the first time, the agent takes a LiteLLM
proxy from two lines of `/etc/elpan/ai-agent/env`, and the page says so:

```
LLM_BASE_URL=https://<proxy>
LLM_API_KEY=<this server's key>
```

A fleet set up by configuration management can keep writing them, then
`systemctl restart elpan-ai-agent.service`. Once a mode is saved, Off
included, the panel's settings decide and these two lines are ignored; the
file's other settings still apply.

## Test

**Test**, beside the agent's status on the page, or `elpanctl server ai
test`, makes one tiny call to the model of each purpose. Its cost, a
fraction of a cent, is on your provider's bill and no account's; [AI
Usage](ai-usage.md) counts it as the server's. An error
is the provider's own, shortened, with the key cut out. The usual causes:

- **401 or 403**: the key is wrong or revoked, or a Model Studio key is
  from another region. Behind a proxy, the server's key may not call that
  alias: `./llmctl key sync` there.
- **404, or a model not found**: the provider retired or renamed the
  model. Choose another, or take the current preset again.
- **429**: the provider's rate limit, or the credit or spend limit of the
  key or account at the provider.
- **A timeout or a connection error**: the server cannot reach the host the
  status lists under **Calls**.

## What a call costs

Every call made for an account, its conversation and the small jobs around
it, is priced at its model's prices: those saved here in Direct mode, the
proxy's in proxy mode. The assistant's spend comes out of the account's
[AI cost budget](ai-assistant.md#the-budget), and AI Site Builder's out of
its [allowance and credits](site-builder/allowance-and-credits.md). What all
the calls cost, by month, account and model, is on [AI Usage](ai-usage.md),
with how to compare it with your provider's bill.

:::caution[A free model has no limit]
A model priced 0 for input and output (`--price-<purpose>=free`, or 0 and
0) is allowed, for a model on your own hardware. Every call to it costs
nothing, so the accounts' budgets, allowances and credits never bind on
it: only the capacity of the machine that runs it limits use.
:::

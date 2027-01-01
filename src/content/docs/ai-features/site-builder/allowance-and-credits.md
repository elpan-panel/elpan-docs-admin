---
title: Allowance and credits
description: "What an account may spend on AI Site Builder, in tokens (1 MTOK is $1 of model cost): the allowance in fixed windows, sliding windows or token buckets, starting credits, grants and top-ups, the order they are spent in, a reset, what a change of the allowance keeps, the usage report, the server's three settings (the free questions among them), and AI Site Builder on hosting plans and for hosting providers."
sidebar:
  order: 3
---

What AI Site Builder spends is metered in *tokens*. A token is a
millionth of a US dollar of model cost, at the prices of the two builder
models ([AI Site Builder](./index.md#the-models)): 1 MTOK is $1. Every
amount is a whole number of tokens: the allowance, credits, estimates, the
run ceiling and the usage report. The pages show them as `500 TOK`,
`1.5 kTOK`, `2.6 MTOK`; `elpanctl` and the API take and give the whole
number (`1500000`). Account holders see only tokens; you see the dollars
too.

:::note[Not the model's tokens]
The model's own counts of what it read and wrote are *model tokens*:
`modelInputTokens`, `modelOutputTokens` and the cache counts in the usage
report's JSON. They are not amounts, and a model token is not a token of
cost.
:::

An account gets AI Site Builder from two sources, in any mix:

- **The allowance**, the subscription: an amount per period of time,
  which comes back as time passes.
- **Credits**, a prepaid balance of tokens: spent when the allowance is
  used up, or when there is none.

With neither, the account has no AI Site Builder.

## The allowance

One or more parts in the
[rate limit notation](../../accounts/rate-limit-notation.md),
with amounts in tokens. Each part is a window (fixed, anchored or sliding) or a
token bucket, and they differ in how the room comes back:

| Part | Example | How the room comes back |
| --- | --- | --- |
| Fixed window | `fixed:4000000/P30D`: 4 MTOK in 30 days. | The window opens at the account's first use and, once it has ended, opens again at the next use with the whole amount. |
| Anchored window | `anchored:4000000/P1M`: 4 MTOK each calendar month. | The whole amount is back when the next window starts, whether the account used any or not. |
| Sliding window | `4000000/P30D`: 4 MTOK in any 30 days. | Each spend counts for 30 days after it was made, so room comes back as the oldest spends leave. Never more than the amount in any 30 days. |
| Token bucket | `250000/PT1H/1500000`: up to 1.5 MTOK at once, 250 kTOK more each hour. | The bucket starts full and refills continuously at the rate, a little at a time, up to the burst. |

Several parts join with commas, of one policy or mixed:
`fixed:1500000/PT5H,fixed:6000000/P7D` is 1.5 MTOK in five hours and
6 MTOK in seven days; `250000/PT1H/1500000,6000000/P7D` is a bucket for
the day's work and 6 MTOK in any seven days. A spend counts in every
part, and the allowance is used up when any one of them is.

Set it on the account's **Edit** page (**AI Site Builder allowance**) or:

```
elpanctl account edit <username> --builder-allowance="fixed:4000000/P30D"
elpanctl account edit <username> --builder-allowance=
```

An empty value is no allowance: the account pays with credits alone.

**A change of the allowance keeps what was used.** A fixed window keeps
when it opened and what it used: raised, it gives more room in the same
window; lowered, less room, possibly none; a new length moves its end. An
anchored window whose start changes counts what was spent since the new
one. A
sliding window counts the same spends against the new amount and length
at once. A bucket keeps how far below full it is: a larger burst gives
room at once, and a new rate refills from then on. A part whose policy
changes starts from what the allowance spent in its period, so editing
the notation never gives the account a fresh allowance. The only way to
empty it is a reset:

```
elpanctl account site-builder reset <username>
```

or **Reset** on the account's **AI Site Builder** tab. The next run has the
whole amount: fixed windows open afresh, anchored ones are whole until they end, buckets are full, and sliding
windows count only what is spent after the reset. Credits and the record
of spends stay. A reset is recorded with who did it.

:::caution[Parts are known by their position]
The first part of the notation keeps the first part's use, the second the
second's. Keep the order when you change an allowance: dropping the
short window from the front of `fixed:1500000/PT5H,fixed:6000000/P7D`
leaves `fixed:6000000/P7D` in first place, with the five-hour window's
use and opening time.
:::

## Credits

Credits arrive as *grants*, each with its own expiry or none:

| Grant | Given by |
| --- | --- |
| **Starting credits** | The account's setting (**AI Site Builder starting credits (tokens)**, `--builder-starting-credit-tokens`), once. |
| **Given** | You, by hand: `--source=manual`, the default. |
| **Bought** | A top-up the holder paid for: `--source=top_up`, which a [billing system](docset:fleet/billing-systems#ai-site-builder) sends. |

```
elpanctl account site-builder grant <username> 5000000
elpanctl account site-builder grant <username> 3000000 --source=top_up --expires-at=2027-03-31
elpanctl account site-builder view <username>
```

**Give Credits** on the account's **AI Site Builder** tab does the same.
Nothing takes credits back; what is left of a grant when it expires is
gone.

**Starting credits are given once per account**: when the account is
created with them, or at the first edit, plan change or `plan apply` that
gives it some. An account that had them gets nothing more when the
setting is raised, and keeps what is left when it is lowered to 0.

## The order of spending

1. **A free question**, while the account has some left
   ([The free questions](#the-free-questions)). Their cost is yours.
2. **The allowance**, while every part has room.
3. **The grants**, the one that expires first first, those that never
   expire last.

The holder can keep their credits out of runs (**Credits pay past the
allowance** in their AI Site Builder settings); the account's **AI Site
Builder** tab shows the choice as **Runs go on with credits**, on by
default. Off, a run stops when the allowance is used up and waits for it
to have room again, and the credits are not touched while the account has an
allowance. Without an allowance, credits always pay.

A run starts only when what is left covers the low end of its estimate,
and it never spends more than the run ceiling. When the money runs out in
the middle of a run, the agent gets one short closing turn, at most
200 kTOK, to leave the working copy whole; what nothing pays of it is
*overage*, your cost. A run that fails on the server's side (the agent,
the model's endpoint) is refunded to where it was taken from, and the
cost is yours too. A run the holder stops is charged. Previewing,
publishing, restoring a version and the holder's own edits cost nothing.
A run asked for while the site is being published, updated from the live
site, restored or rolled back does not start and costs nothing: the
holder is told to try again in a moment.

## The server's settings

**AI Site Builder** › **Settings**, or `server edit`:

| Setting | Option | Default |
| --- | --- | --- |
| **Free questions** | `--builder-free-questions` | `20/P30D` (20 in any 30 days) |
| **Run ceiling** | `--builder-run-ceiling-tokens` | `4000000` (4 MTOK) |
| **Confirm above** | `--builder-confirm-above-tokens` | `250000` (250 kTOK) |

They hold for every account. The run ceiling ends a run at that much,
whatever the allowance and the credits would still pay, with the same
closing turn; the holder may go on with a new run. It must be above the
closing turn's 200 kTOK. It keeps one runaway
run from spending a month's allowance. The same page has the assistant's
choice about site building
([The assistant and AI Site Builder](./index.md#the-assistant-and-ai-site-builder)).

### The free questions

A question to AI Site Builder, and the planning before a build, costs the
account nothing up to the **Free questions** setting; past it, a question
is charged like other work. Free questions are paid by nobody but you,
about $0.10 each on a Sonnet-class model: the default lets one account
cost you $2 to $3 in 30 days
([Size an offer](size-an-offer.md#the-free-questions-are-your-cost)).
The setting is a rate limit in the same notation, counted in questions,
and takes the same forms:

| Setting | Means |
| --- | --- |
| `20/P30D` | 20 in any 30 days, the default. |
| `20/P3D` | 20 in any three days. |
| `20/P1D` | 20 in any 24 hours. |
| `fixed:20/P1D` | 20 in a day that starts at the account's first free question. |
| `anchored:20/P1M` | 20 each calendar month. |
| `5/PT1H,20/P1D` | At most 5 in an hour, and 20 in any 24 hours. |
| `2/PT1H/10` | 10 saved up, 2 more each hour. |
| `0` | None: every question is charged. |

```
elpanctl server edit --builder-free-questions="5/PT1H,20/P1D"
```

Each account has its own count. A question counts once however long the
answer takes, and a question that started free stays free to its end. A
change of the setting keeps what each account has used, as a change of
the allowance does. `account site-builder view` gives how many an account
has left (`freeQuestionsLeft`) and when one more comes back
(`freeQuestionsBackAt`).

## The usage report

**AI Site Builder** › **Usage** in the admin app, or:

```
elpanctl server site-builder usage
elpanctl server site-builder usage --group-by=month --since=2026-01-01
elpanctl server site-builder usage --provider=<name> --group-by=account
```

It adds up the spends by account, model alias, day or month (UTC), for
the last 30 days unless `--since` says otherwise, in dollars (`usd`) and
in tokens (`tokens`), and the tokens by what paid them (`allowanceTokens`,
`creditTokens`, `freeTokens`, `overageTokens`). What the holders' money
did not pay is in two columns: free questions and overage. A refunded
spend is left out, so the report is less than your provider's bill by the
failed runs. [AI Usage](../ai-usage.md) has the whole cost, refunded runs and
the assistants included, and is the one to compare with the bill.

## Hosting plans

A [hosting plan](../../accounts/hosting-plans.md) carries both settings, as
it carries the other limits:

```
elpanctl plan edit <plan> --builder-allowance="fixed:4000000/P30D" --builder-starting-credit-tokens=3000000
```

Its accounts follow the allowance when it changes. The starting credits
are given to each account that never had any, as the plan is applied.

## Hosting providers

A provider gives its accounts an allowance and starting credits within
two ceilings, **AI Site Builder allowance per account** and **AI Site Builder
starting credits per account (tokens)** on its allowance
([Allowance and permissions](../../providers/allowance.md)):

```
elpanctl provider edit <name> --max-builder-allowance="fixed:6000000/P30D" --max-builder-starting-credit-tokens=3000000
```

The allowance ceiling is compared in two ways, and the provider's change
is refused when it raises either above the ceiling's:

- **What it gives in the long run**, as the AI cost budget's is.
- **The most one spend can take**: a window's amount, a bucket's burst,
  and for several parts the smallest of them. A ceiling of
  `fixed:6000000/P30D` refuses `1/P7D/50000000`, which gives almost
  nothing a week but 50 MTOK at once.

Both ceilings are under the provider's **AI** permission:
a provider that may not give its accounts AI gives them no AI Site Builder
either.

A provider cannot give credits by hand or sell top-ups: grants are yours.
Everything its accounts spend is your model cost. The provider sees its
accounts' usage, in dollars too, on its own **AI Site Builder** page; bill
it from `server site-builder usage --provider=<name> --group-by=month`.

---
title: Browser verification
description: "The proof-of-work challenge the edge puts in front of every website on the server and of the panel's own sign-in pages. Always and Adaptive, Adaptive's thresholds, its flags in the journal and turning its challenges off, the server-wide choice of crawlers Adaptive lets through on the Browser Verification screen, the addresses never challenged, the sign-in pages and what they break, the edge's files, and what the account holder controls."
sidebar:
  order: 3
---

Browser verification makes a visitor's browser run JavaScript and solve a
short proof-of-work puzzle before a gated path of a website loads, which
keeps out clients that don't run a browser: curl, scripts, simple bots. It
runs in the server's edge, elpan-nginx, in front of every website on the
server, so a request it stops never reaches Apache, PHP or a database. Account holders choose which paths
of their websites it gates and in which mode; you choose, for the whole
server, which crawlers the Adaptive mode lets through, which addresses
are never challenged, and whether it guards the panel's own
[sign-in pages](#the-panels-sign-in-pages).

What a rule gates, the settings, what not to gate and what a visitor sees
are the account holder's side: the account docs'
[Browser verification](docset:account/web-hosting/browser-verification).

## How a request is gated

Everything bound for Apache passes the gate after the rate limits. The edge
looks the hostname up in the panel's rules (a wildcard website's rules
cover the names below it, but not another website below it, even one with
no rules of its own, nor a panel host such as `accounts.example.com`);
only for a gated host does it match the path, prefix by prefix, case-insensitively, on the decoded and
normalized URI, so `PATH_INFO`, percent-encoding and dot segments don't get
round a rule. A visitor without a valid pass gets the challenge page with
status 403; the browser solves the puzzle, gets a cookie and reloads. The
pass is bound to the website and to the client's address (the IPv4 address
or the IPv6 /64), so one solved cookie can't be shared across a botnet.
`/.well-known/` is never gated.

It isn't bot detection: a headless browser solves it like a person does, and
the gate makes high-volume abuse slow and costly. The rate limits and the
ban daemon still do the volume work, and they run first: a flood on a gated
path is shed with 429 before any challenge is served.

## Always and Adaptive

Each rule an account holder adds has a mode.

| | Always | Adaptive |
| --- | --- | --- |
| Who solves the challenge | Every visitor, once per pass | Only a client that sends requests faster than people do |
| Verified crawlers | Challenged like anyone else | Let through, by the server-wide list and the website's additions |
| Stops | Every program without a browser | Scrapers, crawlers that ignore `robots.txt`, password guessing and floods from a few addresses |
| Doesn't stop | A program that drives a real browser | The same, and a botnet sending a few requests from each of thousands of addresses |

On an Adaptive path everyone gets in. The edge gives each browser a free
`elpan_seen` cookie on its first HTML page and counts requests per cookie
where there is one, else per address, so people behind one shared IPv4
address are told apart. A client over a threshold is *flagged* for the
website for one pass lifetime, and while flagged its requests to the
website's Adaptive paths go through the gate exactly as on an Always path:
the challenge, a pass, its request budget and the difficulty ramp.

The thresholds are the edge's, not the website's. They sit below the rate
limits, so an aggressive client gets a puzzle rather than a 429. The
dynamic-request limits are double for an IPv4 address, which is often
shared. The POST limit isn't: the address counters see only requests
without the cookie, and a browser has it from its first page, so a stream
of POSTs without one is a machine (credential stuffing, `wp-json/batch`
floods, an app's API).

| Signal | Per cookie | Per IPv6 /64 without a cookie | Per IPv4 address without a cookie |
| --- | --- | --- | --- |
| Dynamic requests a minute | 60 | 60 | 120 |
| Dynamic requests an hour | 600 | 600 | 1,200 |
| POSTs a minute | 20 | 20 | 12 |
| Cookies issued an hour | - | 5 | 30 |

Only dynamic requests count, not static files. Where a website's prefixes
overlap, the longest decides the mode: `/contact.php` Always above `/`
Adaptive challenges every form submitter and lets the rest of the website in
unless a client is aggressive.

:::note[A new rule's mode follows the edge]
A new rule starts as **Adaptive**, or as **Always** while Adaptive's
challenges are [turned off](#turn-adaptives-challenges-off), so that it
protects its path from day one. Account holders can pick either when they
add a rule.
:::

:::caution[An app's API and `/wp-admin/` don't belong under Adaptive]
A client that isn't a browser (a mobile app, an integration, a webhook
sender, a backup service such as Jetpack's) keeps no cookie and can't solve
the challenge, so once flagged every request it sends fails. In the
calibration reports an attendance app's API sent 90 to 220 POSTs a minute
from an office's addresses. The editor and `admin-ajax.php` in
`/wp-admin/` POST in bursts too. An account holder with such paths should
gate the sections people browse rather than `/`, since a rule covers
everything below it.
:::

## Adaptive's flags in the journal

Each time a client goes over a threshold the edge logs a `FLAG` line in the
elpan-nginx journal, with the site, host, client, whether it was counted by
cookie or by address, the signal (`dyn-minute`, `dyn-hour`, `post-minute`
or `cookies-hour`), the count and the limit. A flag is logged once, but a
client that throws its cookie away is a new client under each new cookie
and logs again, often many times from one address: count clients, not
lines. To see whom Adaptive challenged on
your server, and why:

```
journalctl -u elpan-nginx --since -7d -g 'FLAG' | grep -o 'signal=[a-z-]*' | sort | uniq -c
journalctl -u elpan-nginx --since -7d -g 'FLAG' | grep -o 'client=[^ ]* by=[a-z]*' | sort | uniq -c | sort -rn | head
```

While Adaptive's challenges are [off](#turn-adaptives-challenges-off), the
lines say `WOULD-FLAG` instead: whom it would have challenged. `-g 'FLAG'`
finds both.

:::caution[Adaptive rules added before the update challenge after it]
Earlier releases ran Adaptive as a dry run that challenged nobody. On a
server updated from one, the paths account holders put on Adaptive
meanwhile start challenging with the update. The `WOULD-FLAG` lines from
before it show whom they will challenge.
:::

## Turn Adaptive's challenges off

`/etc/elpan/nginx/adaptive.conf` overrides the package's switch on this
server, without waiting for an update. With `enforce = no` Adaptive is a
dry run again: its paths count, flag and log `WOULD-FLAG` lines, and
challenge nobody.

```
# /etc/elpan/nginx/adaptive.conf
enforce = no
```

```
systemctl reload elpan-nginx
```

`enforce = yes`, or no file, follows the package again after a reload.
Turn it off when Adaptive challenges clients it shouldn't and you need time
to find out why; for a single client, exempt its address instead
([Addresses never challenged](#addresses-never-challenged)).

While it's off, the **Browser Verification** screen and the account
holders' tabs say so, a new rule starts as **Always**, and an Adaptive path
protects nothing: an account holder who needs protection meanwhile uses
**Always**. Rules keep their mode, and Adaptive paths challenge again once
it's back on.

## Who Adaptive lets through

**Who Adaptive lets through**, on **Browser Verification** in the **Web**
menu, holds the crawlers and agents that are never counted, flagged,
challenged or given the cookie on any website's Adaptive paths. The default, with nothing chosen, lets
search engine crawlers, special-case crawlers, user-triggered fetchers and
services through, and counts the AI companies' crawlers and agents like
anyone else. Special-case crawlers and fetchers are in it because Google's
ad checks and the fetches a person asks for would otherwise be challenged;
services because backups and webhook senders are machines that can't solve
a challenge. The page says whether this server uses the default or its
own choice and lists what it lets through; **Edit** opens the choices, and
**Use the Default** there goes back to the default.

The choices are published lists, grouped: search engine crawlers,
special-case crawlers (Google's AdsBot, OAI-AdsBot), user-triggered fetchers
(Google's, Meta's), AI crawlers and agents, and services (Jetpack, Stripe's and
GitHub's webhook senders). Each group starts with lines that begin with
**Every**:

- **Every search engine crawler**, **Every AI crawler and agent** and the
  like cover the whole group, including lists a later elpan-nettags adds.
- Under AI crawlers and agents, one line per purpose: **Every AI crawler
  that collects content to train models** (GPTBot, ClaudeBot, CCBot),
  **Every AI crawler that indexes pages for AI search and answers**
  (OAI-SearchBot, PerplexityBot, Claude-SearchBot) and **Every AI agent
  fetching a page a person asked for** (ChatGPT-User, Claude-User,
  Google-Agent). The common wish is to keep training out and let a person's
  fetch in.
- Then single lists by the name the crawler sends: **Googlebot**,
  **GPTBot**.

Each choice is a path, `search-crawler`, `ai-agent/user`,
`ai-agent/training/openai`, and exempts every list at or under it; the
default is `search-crawler`, `special-crawler`, `fetcher` and `service`.
Choosing exactly those is the default again. Edge proxies (Cloudflare and the other CDNs)
are not offered: the edge counts the client behind them.

A crawler is recognized by the address ranges its operator publishes, never
by the name it sends, which any scraper can copy. The ranges come from the
elpan-nettags package, one list per path under `/usr/share/elpan/nettags/`
(`ai-agent/user/openai.lst`); the edge rebuilds its lookup table from them
at every start and reload and whenever elpan-nettags is updated, so a fresh
list is a package update ([Updates](../operations/updates.md)). A missing
or empty list exempts nobody, the safe direction; without elpan-nettags the
screen says the choices exempt nobody.

A crawler whose operator publishes no addresses, such as Baidu's
Baiduspider, can't be verified: it's counted like any other client, and
challenged on Adaptive paths once it goes over a threshold.

Anthropic publishes one address list for ClaudeBot, Claude-SearchBot and
Claude-User, so an address on it is all three. The edge then goes by the
name the request sends, which only chooses among Anthropic's own crawlers:
a request that names one of them counts as that one, and one that names
none gets through only if all three are let through.

Account holders see your choice on their website's tab and can add to it:
any of the same choices, or up to 50 addresses and networks of their own,
such as an uptime monitor. A website only widens the exemption. On
**Always** paths the crawler list is ignored: there every visitor pays.

## Addresses never challenged

The addresses exempt from the rate limits are exempt from the challenge too,
in both modes, on every website: the loopback, the container bridge, the
server's own addresses (so a WordPress cron request gets through), and any
drop-in under `/etc/elpan/nginx/ratelimit-exempt.d/`. One file there, in
`geo` syntax, exempts a client from the rate limits, the bans and the
challenge at once, after a reload.

```
# /etc/elpan/nginx/ratelimit-exempt.d/10-office.lst
198.51.100.0/24 1;
```

This is the place for a monitoring system or a partner's server that must
reach every website. An exemption for one website is the account holder's,
on their tab.

## The panel's sign-in pages

The same gate guards the panel's own sign-in pages, on every host that
carries a panel, at these names by default: the admin app
(`admin.<server hostname>`), the [provider
panel](../providers/index.md#the-provider-panel)
(`provider.<server hostname>`), the account panel
(`control.<server hostname>`), the server's identity provider
(`accounts.<server hostname>`), every account's identity provider
(`accounts.<domain>`, or whatever name the holder gave it), and a hosting
provider's own control panel and sign-in hostnames. On each host it covers
the sign-in, second-step and sign-in help pages, and the **Sign-in pages**
section of **Browser Verification** lists the hosts and their paths. Nothing
a program calls is under those paths: the OpenID Connect endpoints that
applications and webmail use (token, user info, keys, discovery), OAuth and
MCP on the account panel's host, and the server API on the admin host work
as before.

It adds to the sign-in throttling
([Second step and passkeys](../admin-access/second-step-and-passkeys.md)),
it doesn't replace it. The throttle limits how fast one address guesses; the
gate stops a script that doesn't run JavaScript before its first guess, and
makes one that does pay for every pass, which is what matters against
guesses spread thinly over many addresses.

It's on by default, on a new server and on one upgraded to the release that
brought it, and it's only on or off: the mode, the difficulty, the pass
lifetime and the request budget are fixed. Neither the crawlers Adaptive
lets through nor the account holders' rules and exemptions apply to these
pages; only the [addresses never challenged](#addresses-never-challenged)
get through without a pass.

To turn it off, or on again, use **Edit** in the **Sign-in pages** section,
or the command line, where `server view` shows it as `signInVerification`:

```
elpanctl server edit --sign-in-verification=off
elpanctl server edit --sign-in-verification=always
```

In the [server API](../integrations/server-api.md) it's
`signInVerification` on `/api/v1/server`.

:::caution[What it changes for the sign-in pages' clients]
- **An uptime monitor** that loads a sign-in page, or is redirected to
  one, gets the challenge page with status 403 and reports the panel down.
  Point it at a page outside the gated paths, such as
  `/.well-known/openid-configuration` on an identity provider's host, or
  exempt its address in `/etc/elpan/nginx/ratelimit-exempt.d/`
  ([Addresses never challenged](#addresses-never-challenged)).
  The same goes for a script that signs in through the form.
- **A person needs JavaScript** to sign in, which the panel needs anyway.
- **A sign-in form left open** longer than its pass lasts, or past its
  request budget, brings up the challenge when it's submitted; the person
  then types the password again and resubmits.
:::

## The edge's files

Two package-owned files in elpan-nginx hold the numbers the panel never
writes. Both are root-only, loaded once per configuration load, and replaced
on the next upgrade: a hand edit doesn't survive.

**The difficulty file**, `/usr/share/elpan/nginx/pow/difficulty.json`. The
panel names a preset for each website (**Very low** to **Very high**); the
file says how many bits of work each is (today 18, 20, 22, 24 and 26) and
how the ramp works: a client that uses up a pass's requests, or more passes
than its free allowance (10 for an IPv4 address, 3 for an IPv6 /64, in one
pass lifetime), gets its next challenges one step harder, at most two steps
and never above 26 bits. Hardware gets faster, so these numbers are revised
by an elpan-nginx update and nothing else. Raising a preset re-challenges
every holder of a pass on those websites; lowering it doesn't. The benchmark
page at `/.well-known/elpan/excuses/pow-benchmark/` on any website measures
what each preset costs the device you open it on.

**The Adaptive file**, `/usr/share/elpan/nginx/pow/adaptive.json`: the
enforcement switch, the flag lifetime and the thresholds above. The edge
serves a copy at `/.well-known/elpan/pow/adaptive.json` on every host. To
turn the switch off on one server, use `/etc/elpan/nginx/adaptive.conf`
([Turn Adaptive's challenges off](#turn-adaptives-challenges-off)), not a
hand edit here.

**The key**, `/var/lib/elpan/nginx/pow-key.conf`, signs every challenge,
pass and `elpan_seen` cookie. It's generated when missing and kept across
restarts, so passes survive them. `elpan-nginx-pow-rotate.timer` rotates it
weekly; the previous key is still accepted, so a pass signed before the
rotation stays valid until it expires, at most 24 hours later. The
counters (request budgets, the ramp, redeemed puzzles, Adaptive's counts
and flags) live in the edge's shared memory: they survive a reload and are
lost on a restart.

## In the logs

A challenge is a 403 in the website's access log, with the visitor's real
method. The ban daemon (`elpan-nginx-ban`) watches the edge's `elpan_shed`
4xx/5xx stream and can promote repeat offenders into the firewall's
`elpan_banned_http` and `elpan_banned_http6` sets (ports 80 and 443, TCP and
UDP/443). It ships in report-only mode (`enforce = no` in
`/etc/elpan/nginx/ban.conf`), logging `WOULD-BAN` lines to
`journalctl -u elpan-nginx-ban`.

What triggers a ban (per IPv4 address or IPv6 `/64`, per 60 seconds):

- **Scanner bait (`bait`):** 3 hits on protected paths (`/.git/`, `/.env`,
  `wp-config.php.bak`) → 24 h.
- **404 storm (`scan`):** 120 `GET`/`HEAD` 404s across at least 20 distinct
  `(host, path)` targets (query strings stripped, image/font assets
  excluded) → 15 min.
- **Auth storm (`auth`):** 60 application 401/403 answers (including
  browser-verification challenges) → 1 h. People in one office who open a
  gated page in the same minute share one address; watch `WOULD-BAN` before
  enforcing.
- **WAF refusals (`waf`):** 20 403 answers from `elpan-waf` → 1 h.
- **Rate-limit storm (`shed`):** 300 429 answers → 1 h.
- **Malformed (`malformed`):** 60 edge-answered (`by=edge`) 400/408/413/414/431/494/497
  answers → 1 h (upstream application HTTP 400s are ignored).
- **5xx (`error`):** guarded and report-only even when `enforce = yes`.

Repeat offenders escalate monotonically over a 7-day lookback (`15 min → 1 h
→ 24 h`). Bans are evaluated before `ct state established,related accept`,
so active keep-alive TCP connections, HTTP/2 streams, and UDP/443 QUIC flows
stop immediately.

:::note[Webmail and automatic HTTP bans]
HTTP bans are scoped to ports 80 and 443: they spare mail client protocols
(IMAP, POP3, SMTP, Submission, ManageSieve), SSH, FTP, and DNS, but
**webmail (Roundcube) shares port 443** with hosted websites and is covered
by an HTTP ban. Exempt high-volume customer office addresses in
`/etc/elpan/nginx/ratelimit-exempt.d/` ([Addresses never
challenged](#addresses-never-challenged)).
:::

To inspect or release a live ban immediately:

```sh
elpan-firewall blocked
elpan-firewall unblock 203.0.113.5
```

Active bans carry kernel timeouts, survive a firewall reload with their
remaining time, and are cleared by a firewall restart or reboot.

## What you can't do from the admin app

The rules, modes, settings and per-website exemptions of a website are on
the **Browser verification** tab of its website service in the account panel. The
admin app has no copy of that tab. To change a website's rules, sign in as
its account ([Act in an account](../accounts/acting-in-an-account.md)); the
account's own API and MCP tools manage the same rules with the same checks.

---
title: Bandwidth
description: "What each account and the whole server transfer, how that compares with what the network interfaces carried, choosing whether bandwidth means in, out or both, limiting an account's bandwidth and what stops at the limit, leaving a private network out, and the commands that show the same."
sidebar:
  order: 5.5
---

The server counts what every account sends and receives, by service, in both
directions. An account's figure is on its **Bandwidth** tab and in the
accounts list; the account holder sees the same page in their own panel. The
**Bandwidth** page in the admin app has the whole server.

An account can have a [limit](#limit-an-accounts-bandwidth); a new one has
none. A billing system can charge for the figures either way.

## What bandwidth is

In and out are always stored apart. **Bandwidth** › **Settings** picks which
of the two, or both together, the pages and lists start with, and which one a
billing system gets. Choose the one your data center bills you for. The
change applies to past months too.

Days and months are UTC, whatever the server's time zone is. Set the billing
system's reset date with that in mind.

Two services are counted but kept out of every total: web requests the server
refused (browser verification, rate limits, bans), so an attack on a website
doesn't become its owner's bill, and traffic to private networks. A request
the web application firewall blocks is counted as the website's.

## Limit an account's bandwidth

**Bandwidth limit** is in the account's [limits](../accounts/limits.md), and
in a [hosting plan](../accounts/hosting-plans.md), in the [rate limit
notation](../accounts/rate-limit-notation.md):

```
elpanctl account edit tambora --bandwidth-limit=anchored:100G/P1M
```

| Limit | Means |
| --- | --- |
| `anchored:100G/P1M` | 100 GB each calendar month; the count starts again on the 1st |
| `anchored:100G/P1M/15th (Asia/Jakarta)` | 100 GB a month; the count starts again on the 15th, at midnight in Jakarta |
| `100G/P1M` | 100 GB in any month; yesterday's traffic makes room again a month later |
| `1G/P1D/30G` | 1 GB more every day, saved up to 30 GB |
| `anchored:100G/P1M,anchored:20G/P1D` | Both: 100 GB a month, and never over 20 GB on one day |

It counts what the pages here count: in, out or both as **Settings** has it,
without the refused requests and private networks. Periods are in UTC unless
the limit names a time zone.

**When the bandwidth is used up** (`--bandwidth-action`) is one of:

- **Stop the websites** (`websites`, the default). Every website, alias and
  preview of the account answers 503 with a page that says the bandwidth is
  used up. That page uses none of the limit.
- **Only notify** (`notify`). Nothing stops.

Email, webmail, FTP, SSH, databases, git and Matrix servers and the control
panel keep working in both cases, and what they transfer keeps counting. The
holder gets an email at 80%, 95% and 100%, and one when it is over;
[webhooks](../integrations/webhooks.md) carry the same.

:::note[It acts a few minutes late]
Traffic is counted when a transfer ends and taken in every few minutes, so a
website stops up to about 10 minutes after the limit is reached, and a busy
one goes past it. Stopped websites come back by themselves within the same
time, once the use is under 95% of the limit.
:::

### Give more room now

**Reset** on the account's **Bandwidth** tab, or

```
elpanctl account bandwidth reset tambora
```

forgives what was used so far, and stopped websites come back at once. The
limit stays, the account stays on its plan, and the figures on this page
don't change. A higher limit gives room too, but what was used still counts
against it.

## What belongs to nobody

**Where it went** compares the accounts' figures with what the server's
public network interfaces carried. **The rest** is normally the server's own
traffic: package updates, backups to a remote location, DNS answers. It can
be negative for a day, because a long session is counted on the day it ends.

:::tip[When The rest keeps growing]
Run `elpan-check`. It says when a meter is not running or its figures are not
being taken in.
:::

Not counted for any account: DNS answers for its domains, mail refused
before it was accepted, backups, and email between two accounts on this
server.

## Networks

Private ranges (RFC 1918, carrier-grade NAT, IPv6 unique local addresses) are
left out of the accounts' totals on their own. For anything else, edit
`/etc/elpan/traffic/traffic.conf` and restart `elpan-traffic.service`:

| Setting | Use |
| --- | --- |
| `FREE_NETWORKS` | Public ranges you don't pay for, such as your data center's object storage |
| `PUBLIC_NETWORKS` | Private ranges to count as the internet, for a server whose visitors come from one |
| `INTERFACES` | The interfaces of the server's own figure, when the ones with a default route are not the right ones |

These apply to what the accounts' own processes, SSH included, exchange.
Websites, mail and FTP are counted whatever the visitor's address is.

## From the command line

```
elpanctl account traffic tambora
elpanctl account traffic tambora --by=day --month=2026-11 --direction=out
elpanctl server traffic view
```

The [server API](../integrations/server-api.md) has the same figures.
Hours are kept for 32 days, days for 400 days, and months as long as the
account exists. Deleting an account deletes its history; the server's own days
keep its bytes for 25 months.

---
title: Web application firewall
description: "The OWASP Core Rule Set in front of every website on the server. Turning it on for the server, the mode and level new websites start in, rolling it out from detection only, turning on the quiet websites, rules off everywhere, addresses trusted everywhere, who changes a website's firewall, the events and where they are, and the waf commands."
sidebar:
  order: 5
---

Every website of an account has a web application firewall: the OWASP Core
Rule Set, run on each request between the server's edge and the web server.
A request that looks like an attack (SQL injection, cross-site scripting, an
attempt to run code or read files) is refused with 403 before PHP sees it.
The panel's own hosts and the previews have none.

Account holders tune their websites' firewall on the website's **Firewall**
tab: mode, level, application profiles, exclusions for false positives, and
trusted addresses. That side is in the account docs'
[Web application firewall](docset:account/web-hosting/web-application-firewall).
Yours is the server's: **Server › Web Application Firewall** in the admin
app, and `elpanctl waf`.

## The server's settings

The settings are on the **Overview** tab, with **Edit**, and in `elpanctl
waf view` and `waf edit`. Turning the firewall off for the server keeps
every website's own settings for when it's back on, and so does taking
the account holders' control away.

The Core Rule Set's version is there too, for when you read of a bypass or
a false positive fixed in a release of it. The rules come with the
`elpan-waf` package, so they change only when it is updated.

```
sudo elpanctl waf view
sudo elpanctl waf edit --available=on --default-mode=detection-only
sudo elpanctl waf edit --disabled-rules=920350 --disabled-rules=942100
sudo elpanctl waf edit --trusted=203.0.113.0/24
sudo elpanctl waf edit --trusted=
```

A list option replaces the whole list, and an empty one clears it. The edge
applies a change within seconds.

Turn a rule off everywhere only when it trips on something every website
sends, e.g. a header your own load balancer adds. A rule that gets in the
way of one application is that website's exclusion to make, or its
application profile's.

## What it doesn't inspect

The firewall inspects the first 128 KiB of a request's body, or the first
2 MiB of a `multipart/form-data` body, the kind that uploads files. The rest
goes to the website uninspected, and so does the JSON or XML value that
crosses the 128 KiB point. A request isn't refused for being long, and the
limits can't be changed. Responses aren't inspected.

## Rolling it out

The Core Rule Set has false positives: harmless requests that match a rule,
such as an editor saving a post with HTML in it. With the firewall on, each
is a legitimate request refused. So the websites that existed before the
firewall start in **Detection only**, where a request that would have been
refused is served and recorded instead. New websites start in the mode you
set.

After a week or two of traffic, turn on the websites where nothing would
have been refused:

```
sudo elpanctl waf enable-quiet
sudo elpanctl waf enable-quiet --days=14
```

**Turn On Where Nothing Would Be Refused** on the **Overview** tab does the
same for 7 days. It turns on each website in detection only that had no
refused or would-be-refused request on its own name or an alias's in that
time. It reads the server's whole log for those days, so on a busy server
it takes a while. It leaves alone:

- a website younger than the days looked back;
- a website with such a request: the reply names them, and their events
  show whether it was an attack or a false positive to exclude first.

It refuses to run while the server's log doesn't reach back that far, e.g.
in the first days after you turned the firewall on. The logs are kept 15
days, so 14 is the most it looks back.

To set every website's mode at once, whatever the account holders chose:

```
sudo elpanctl waf mode set-all detection-only
sudo elpanctl waf mode set-all on --from=detection-only
```

## Who changes a website's firewall

An account holder changes it when both the server's setting and the
account's **Owners change the web application firewall** allow it. The
second is a hosting-plan limit, `--waf-owner-control` on `account create`
and `account edit`. When either says no, the account holder sees the
settings and can't change them.

You and the staff of the account's provider can change any website's firewall, whatever
the plan says:

- **Signed in as the account**: its website's **Firewall** tab and
  **Firewall events** work as for an account holder who is allowed. This
  includes making an exclusion from an event.
- **`elpanctl waf website`**:

```
sudo elpanctl waf website list --mode=detection-only
sudo elpanctl waf website view shop.example.com
sudo elpanctl waf website edit shop.example.com --mode=on --level=compatibility
sudo elpanctl waf website edit shop.example.com --profile-off=wordpress
sudo elpanctl waf website exclusion add shop.example.com 942100 --path=/wp-admin/ --target=ARGS:content
sudo elpanctl waf website exclusion remove shop.example.com <exclusion id>
```

An alias's name works for its website.

## Events

The **Events** tab and `elpanctl waf events` list what the firewall recorded
on every website, newest first. A request from a trusted address that would
have been refused is recorded as would-block, even with the firewall on. An
event shows each rule's match, and the exclusions that would let the
request through, narrowest first, as `elpanctl waf website exclusion add`
commands:

```
sudo elpanctl waf events --result=would-block --site=shop.example.com
sudo elpanctl waf event view <request id>
```

A refused visitor sees a page with the request ID. That's the event to
look up when an account holder reports a refused page.

The panel reads back the newest 16 MiB of the server's log, about a day on
a busy server. The whole log is `/var/log/elpan/httpd/waf_log+all`, rotated
daily into `/var/log/elpan/httpd/archive/` and kept 15 days. Each website's
events are also in the account's `log` directory, as `waf_log+<host>`,
where the account holder can read them. A JSON line per request; passwords
and other secrets are blanked out before it's written.

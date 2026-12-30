---
title: Preview domain and previews
description: "The server's automatic preview domain under elpan.dev: AI Site Builder, pre-DNS website and pull request previews, security and isolation, the framed preview and third-party cookies, and account previews with account preview list|create|revoke."
sidebar:
  order: 2
---

Every server gets an automatic, non-configurable *preview domain* under
`elpan.dev`, hosted by Elpan's DNS and backed by a centrally issued wildcard
certificate.

It serves two kinds of previews over HTTPS with no DNS setup required from
you or your account holders, and no DNS zone or port 53 required on the
server:

- **AI Site Builder and account directory previews**, so an account holder
  can build and review a site even without a domain or DNS pointed to this
  server.
- **Pre-DNS website previews**, so an account holder can open and test a
  website before pointing their domain's DNS to this server.
- **Previews of pull requests**, which a
  [deployment from git](../../websites/deployments.md#previews-of-pull-requests)
  builds from each pull request against its branch.

The preview domain cannot be changed or unset. Its status is read-only:
check the **Preview domain** card under **AI Site Builder** › **Settings**
in the admin app, or run:

```
elpanctl server preview view
```

`server preview view` reports the assigned preview domain, live DNS
resolution check, wildcard certificate status, panel cookie isolation, and
whether previews are ready.

## Security and isolation

:::note[Why previews use an elpan.dev domain]
A preview runs an account's own code, and the holder can put anything in
the directory it shows. Putting previews on `*.elpan.dev` keeps accounts'
preview traffic off your server hostname's domain and off the panel: a
blocklist that flags a preview does not flag your panel or hosting domain.
Every cookie the panel sets is a `__Host-` cookie, so a preview cannot
reach a panel session.
:::

- **Unpredictable, non-enumerable names.** Preview hostnames are built from
  identifiers carrying 74 bits of cryptographic randomness, and each account
  preview's share token carries 82 bits.
- **No zone walking or certificate leakage.** `elpan.dev` runs DNSSEC in
  NSEC3 narrow mode to prevent walking active slots. Only the server's
  wildcard DNS record and single wildcard certificate exist, so individual
  preview hostnames never appear in DNS or Certificate Transparency logs.
- **Per-license slot ownership.** A preview slot belongs to one license and
  is never shared with or transferred to another license.

## The framed preview and third-party cookies

The holder's AI Site Builder workspace shows the preview in a frame. Inside
it, the preview's `elpan.dev` domain is a third party to the panel's, and a
browser that blocks third-party cookies (Safari, and Chrome for a cookie
not marked `SameSite=None`) keeps the site from its cookies there: a
sign-in to the site, a staging WordPress or a cart, does not stick inside
the frame. The workspace notices and offers **Open in a new tab**, where it
works. Nothing on the server changes that.

## An account's previews

AI Site Builder and the deployments from git make and revoke an account's
previews by themselves. From the
command line you can list them, revoke one, or preview any directory of the
account:

```
elpanctl account preview list <username>
elpanctl account preview create <username> <directory>
elpanctl account preview revoke <username> <token>
```

A preview is a symlink in the account's home, in
`~/.local/share/elpan/preview/`, pointing at the directory it shows. `list`
shows the previews the panel made with their URLs under the server's preview
domain, then any links in that directory it did not make (a holder's own, by
SSH); `revoke` removes either kind, and the preview stops being served at
once.

`create` takes a directory relative to the home (`public`,
`sites/shop/staging`) or an absolute path in it: not the home itself,
nothing hidden, no `..`, and the directory must resolve inside the home.
It is refused while the account is suspended. A preview never changes
directory: previewing another directory, or giving the same one a new
address, is a new preview, and the old one is revoked separately.

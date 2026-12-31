---
title: White label
description: "What a provider's customers see of the provider, of the product and of the server. Whether its customers see the product, its own hostnames and how they are proved, where its customers sign in, its brand, its private nameservers, the address its customers' system mail comes from, what still names your server, and what you control on its tabs."
sidebar:
  order: 4
---

A provider's customers see the provider, not you, and the product only
when you let them ([below](#its-customers-see-the-product)). The provider
sets this up on its own panel
([White label](docset:provider/white-label) in the provider
docs), and you can set up and remove
each part on the same tab of the provider's page in the admin app.

| Part | Tab | Needs |
| --- | --- | --- |
| Hostnames for the account panel, the sign-in pages and the database tools | **Hostnames** | **Its own hostnames** |
| Name, logo, wordmark and look | **Brand** | Nothing |
| Support contact and help link | **Brand** | Nothing |
| Footer of the sign-in pages | **Brand** | A **Sign-in pages** hostname |
| Private nameservers | **Nameservers** | **Its own hostnames** |
| The sender of its customers' system mail | **Mail Sender** | Nothing |

The same goes for your own customers: theirs is the [default
provider](./default-provider.md)'s white label. To put your brand on
several servers, and on these docs, see the
[fleet manager docs](docset:fleet/your-brand).

## What its customers see

Without anything set up, a provider's customers sign in at the server's
account panel, by default `control.<server hostname>`, and see a plain brand
once signed in: "Control Panel", a neutral mark, no logo. When **Its
customers see the product** is on, they see the server's brand instead, or
the product's if the server has none. The colors, corners and fonts are the
[server's](../operations/appearance.md) either way.

:::caution[Set up the hostname before the first account]
The server's account panel can't tell whose customer is coming until they
sign in, so its sign-in page has the server's name and logo for everyone. A
provider whose customers shouldn't learn your name needs its **Control
panel** hostname in use before they first sign in.
:::

With the provider's white label in place:

- **The account panel and its sign-in pages** are on the provider's
  hostnames, under its name, logo and look.
- **The About page** shows the provider's brand, support contact and help
  link, and no product name, version, server hostname or license unless
  its customers see the product.
- **The mail the panel sends them** (notices, setup links, quota warnings)
  comes from the provider's address under its brand name, with its links
  on the provider's hostnames.
- **Their authenticator app** names the provider's brand, for an app set up
  from then on; one set up before keeps its old name and codes.
- **Their zones** are delegated to the provider's nameservers.
- **The database tools** open on the provider's phpMyAdmin and Adminer
  hostnames. Webmail stays on each domain's own mail server, by default
  `mail.<domain>`.

What still names your server, by design: the `Received:` headers of their
mail, the server's HELO name and reverse DNS, the SSH and SFTP host (the
terminal names it too), and the server's hostname and bare IP address with
their splash page. The provider panel itself is always on a name of the
server's, by default `provider.<server hostname>`: it is for the provider's
staff, not its customers.

## Its customers see the product

**Its customers see the product**, in the **Permissions** section of the
provider's **Overview** tab (`provider edit <name>
--customers-see-product[=off]`), is yours to set; its staff neither see
nor change it. On, the provider's customers see:

- the [server's name and logo](../operations/appearance.md), or the
  product's if you set none, on their panel, in the mail the panel sends them
  and in their authenticator app, where the provider has no brand name of its
  own;
- the product's version, the server's hostname and the license on their
  About page, whatever the brand.

Off, they see none of it: a plain brand until the provider sets its own.
It is on for the default provider, so your own customers see the brand you
set in [the server's theme](../operations/appearance.md), and off for every other provider; a new provider has
it off. An authenticator app set up before a change keeps
the name it was given.

## Hostnames

The provider adds one hostname per purpose: **Control panel**, **Sign-in
pages**, **phpMyAdmin**, **Adminer**. A name is used only after two checks:

1. **It is the provider's**: the name is inside a domain that one of the
   provider's own accounts holds on this server; otherwise the TXT record
   `_elpan-verify.<name>` carries the token the panel gave, or the name's
   domain is delegated to this server. The last two are the proof an
   account holder gives for a
   [domain claim](../accounts/domain-claims.md).
2. **It points here**: its A and AAAA records, CNAMEs followed, are
   addresses of the server's shared IP address groups, and no others.

The panel runs them by itself for 7 days after the name is added, and tells
the provider's staff on their devices when the name is proved, or when it
gives up. A name found ready that way waits as **Proved, not in use yet**
until somebody clicks **Use it now**, because the switch moves customers.
**Check now**, at most once a minute, checks at once at any time, and puts a
name that passes in use.

Then the panel makes the host, owned by the provider, and orders its
certificate as for any new host
([Certificates](../certificates/index.md)).

A name is refused when it is a public suffix, the server's hostname or a
name under it, a name any other account or provider already has on the
server, or a name inside a zone on this server that none of the provider's
own accounts holds. A provider can use a domain it hosts here for its
hostnames: host it in an account of its own, which counts against its
allowance like any other.

### Where its customers sign in

An account signs in only at its own panel: its provider's, once the
provider has a **Control panel** hostname in use, and the server's
otherwise. At any other panel its username is unknown. This keeps a
customer from finding your panel, or another provider's, accepting its
login.

:::caution[A new control panel hostname moves the customers]
The moment a provider's control panel hostname is in use, its customers must
sign in there. Bookmarks of the server's account panel stop working for
them, and so do the passkeys they made there: a passkey belongs to the
hostname it was made at, so they sign in with their password and add a new
passkey. The same happens the other way when the hostname is removed, or
when you turn off **Its own hostnames**. The provider should tell its
customers first. The provider's **Hostnames** tab, its **Permissions** form,
and its own **Hostnames** page say how many of its accounts have passkeys.
:::

## Brand

The provider's brand works without a hostname of its own: its customers see
it on the server's account panel once they are signed in, and in their mail.

The name with its images and the look [fall back to the server's
separately](../operations/appearance.md#when-a-provider-has-its-own). Images
without a name don't show.

**Language of new accounts**, on the same tab, is the language a new account
of the provider starts in. The provider can give one account another when it
creates it (`account create --locale=<code>`), and a holder who chooses a
language keeps it.

### The theme editor

**Mode** decides how much you set:

| Mode | You set |
| --- | --- |
| **Preset** | A **Hue**: Neutral, Cyan, Blue, Indigo, Violet, Rose, Emerald, Amber or Slate. The panel derives every shade from it. |
| **Custom** | An **Accent Color**, a **Background Color** and a **Card Color**, from which the panel derives the rest. |
| **Expert** | Every color token separately, for light and for dark mode. |
| **JSON** | The whole theme as text, without its images. |

A preset takes a text font and a heading font of your choice. **Custom** and
**Expert** also have:

- **Corners**: the radius of **Cards**, **Buttons and Inputs**, **Small
  Pieces** and **Badges and Bars**, as a step or in pixels.
- **Fonts**: the **Text Font**, **Heading Font** and **Monospace Font**,
  each with its weight, and the heading's letter-spacing. Buttons, labels
  and bold text stay the same steps heavier than the text.

:::note[Light and dark are not the theme]
A theme carries both a light and a dark palette. Which one a visitor sees
follows their operating system until they use the control in the panel's
top bar, and is then remembered per browser. The theme is yours; that
switch is theirs.
:::

:::note[Fonts come from packages]
The fonts the editor offers are the ones installed on the server:
`elpan-fonts` (which the panel requires) and `elpan-fonts-extra`, which
the `elpan` package recommends. Removing `elpan-fonts-extra` saves about
10 MB; a theme that named one of its fonts falls back to its base font,
and nothing breaks.
:::

### One file for another provider or server

**Export** downloads the name, the images and the look as `theme.json`, with
the images inside it. **Import** takes that file on any provider's **Brand**
tab, on any server. The footer, the support contact and the help link are not
in it. On the command line:

```
elpanctl provider theme show <provider> --format=json > theme.json
elpanctl provider theme set <provider> theme.json
```

The same file can be [the server's theme](../operations/appearance.md).

An exported file replaces the whole theme. You can also write a shorter one
that changes only a part:

- A field of the brand (`name`, `logo`, `logoDark`, `wordmark`,
  `wordmarkDark`) that is left out keeps its value, and `null` removes it.
- The look is replaced as a whole when the file has `mode`, and kept when the
  file has none of its fields. `"mode": null` removes it.

```json
{"name": "Bromo Hosting", "wordmark": null}
```

`--images=off` on `show` leaves the images out, for a file you want to read or
edit; setting it back keeps them. `provider theme reset <provider>` removes
both parts.

`provider theme show` prints what the provider has set itself, not what its
customers see in place of what is missing.

## Private nameservers

The provider names two to four nameservers of its own, such as
`ns1.bromo-hosting.test`. Each is answered by the server's DNS at the server's
addresses, or in a [DNS
cluster](docset:fleet/dns-cluster/move-a-servers-zones#change-dns1-and-dns2-in-the-parent-zone)
at those of one secondary: nothing new runs. From the second one in use,
every zone of the provider's accounts publishes them as its NS records, with
the first as its SOA's MNAME, and the zones change in the background.

A nameserver inside a domain one of the provider's accounts hosts here is
set up at once, and the panel publishes its A and AAAA records in that
zone. Any other is proved and checked as a hostname is. A [server without its own
DNS](../dns-and-addresses/server-without-dns.md) can't have them.

:::caution[The customers' registrars]
When a provider's nameservers come into use, its customers' domains are
still delegated to the server's names at their registrars. The
**Delegation** tab of each zone reports the mismatch until the holder
changes the nameservers there. Glue records for the provider's own
nameservers are the provider's to set at its registrar. Both directions
work while the change is pending, since both sets of names are answered
by the same server. The provider's customers can prove a domain claim by
delegating to the provider's nameservers.
:::

## The mail sender

The provider sets one address, such as `support@bromo-hosting.test`, for the
mail the panel sends its customers. The panel sends from it while:

- its domain is proved, as a hostname is (or at once when one of the
  provider's accounts hosts the domain here);
- the domain's SPF record names this server, with
  `include:<server hostname>` or `redirect=<server hostname>`;
- the domain has the two DKIM CNAMEs that point at this server's keys, the
  same pair every domain on the server carries
  ([DKIM keys](../mail/dkim-keys.md)), so a key rotation needs nothing
  from the provider.

The panel checks these on **Check now** and every day. Until they hold, and
from the first check that finds one gone, the mail comes from
`postmaster@<server hostname>`, still under the provider's brand name. The
provider's staff are told on their devices when that happens.

## What you control

- **Remove** on the provider's **Hostnames**, **Nameservers** or **Mail
  Sender** tab takes one away, as when the provider removes it, with the
  consequences above. You add them there as its staff do.
- **Its own hostnames** off ([Allowance and
  permissions](./allowance.md#the-permissions)) stops the provider's
  hostnames and nameservers being used, and keeps it from adding more,
  without removing them: turned on again, they come back as they were. Its
  brand stays in use; only the footer goes with the sign-in hostname.
- **`elpanctl provider theme reset <name>`** removes its name, images and
  look at once.
- **Terminating the provider** removes them all, with their certificates.

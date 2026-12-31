---
title: The server's theme
description: "Your name, logo, colors, corners and fonts on the admin app, the provider panel and the splash page: one file on the server. Making it, putting it there at the installation or later, where it shows, and what a hosting provider's customers see of it."
sidebar:
  order: 4
---

The server's *theme* is the file `/etc/elpan/theme/server.json`. It has two
parts: the *brand*, which is your name, logo and wordmark, and the *look*,
which is the colors, corners and fonts. A server without the file has
Elpan's.

There is no page for it in the admin app. Whoever sets up servers for others
can put their brand on each one without signing in to it.

## Make the file

It is the file that a hosting provider's **Brand** tab exports, with the
images inside it. The editor there has a preview:

1. In the admin app, open a provider under **Hosting Providers**, such as
   the [default provider](../providers/default-provider.md), and set [its
   brand](../providers/white-label.md#brand). Its customers see it as soon as
   you save.
2. Click **Export**, or run:

   ```
   elpanctl provider theme show <provider> --format=json > theme.json
   ```

You can do this on any server and use the file on all of them. You can also
write it by hand; every field is optional, but without a name the images
don't show:

```json
{"name": "Kerinci Data", "mode": "custom", "accent": "#0f766e"}
```

## Put it on a server

**At the installation**, give its URL to the
[installer](../installation/install-a-server.md#run-the-installer):

```
--theme=https://kerinci-data.test/theme.json
```

The installer downloads it once. A URL that doesn't answer with a JSON file
stops the installation before the license key is used.

**On a running server**, copy the file into place, as root:

```
install -m 0644 theme.json /etc/elpan/theme/server.json
elpanctl server theme show
```

`server theme show` prints the theme in use, or says what is wrong with the
file. A file with a mistake in it isn't used at all, and the server shows
Elpan's brand until you correct it. The panels change with the next page
someone opens, the splash page a few seconds later.

To go back to Elpan's, remove the file. Updates leave it alone, and the
server's [backups](../backups/index.md) have it with the rest of `/etc`.

## Where it shows

- **The admin app and the provider panel**, with their sign-in pages. A
  staff member's authenticator app names your brand too, when it is set up
  after you set the name.
- **The splash page** on the server hostname and the bare IP addresses.
- **The server's account panel**, by default `control.<server hostname>`,
  before anyone signs in.
- **The panels, sign-in pages and mail of a hosting provider's customers**,
  for what the provider has not set itself.

An account's own identity provider takes nothing from it: its sign-in pages
are neutral until the account holder brands them.

A brand needs a name. Without one, the logo and the wordmark stay hidden and
Elpan's brand shows.

## When a provider has its own

A provider's theme ([its brand](../providers/white-label.md#brand)) has the
same two parts. Each falls back to yours separately, and as a whole:

- A provider that sets only a name and a logo keeps them in your colors and
  fonts.
- A provider that sets a name but no logo has a neutral mark beside it, never
  your logo.
- A provider that sets only a color has the standard corners and fonts, not
  yours.

The look falls back to yours for every provider. The brand does so only
while the provider's [**Its customers see the
product**](../providers/white-label.md#its-customers-see-the-product) is on.
While it is off, customers of a provider without a name see "Control Panel"
and a neutral mark once they are signed in, so your name doesn't tell them
whose server their provider uses.

## Where Elpan's name stays

- The **License** and **About** pages of the admin app, and its notices about
  the license.
- The About page of the customers who see the product.
- The mail the server sends to you, such as a failed backup or a change of
  the license's state.

The splash page keeps its badge with the license's status.

To give every server the same theme, see the
[fleet manager docs](docset:fleet/your-brand/white-label-a-server).

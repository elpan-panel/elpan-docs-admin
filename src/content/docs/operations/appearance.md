---
title: Appearance
description: "The server's theme: its name, logo, colors, corners and fonts. Where it shows, what a hosting provider's customers see of it, where Elpan's name stays, and carrying a theme to another server as one file."
sidebar:
  order: 4
---

**Appearance**, under **Administration** in the admin app, sets the server's
*theme*. It has two parts: the *brand*, which is your name, logo and
wordmark, and the *look*, which is the colors, corners and fonts.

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

## The editor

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

## One file for another server

**Export** downloads the theme as `theme.json`, with the images inside it.
**Import** takes that file on this page or on a provider's **Brand** tab, on
any server. On the command line:

```
elpanctl server theme show --format=json > theme.json
elpanctl server theme set theme.json
elpanctl provider theme show <provider> --format=json > theme.json
elpanctl provider theme set <provider> theme.json
```

An exported file replaces the whole theme. You can also write a shorter one
that changes only a part:

- A field of the brand (`name`, `logo`, `logoDark`, `wordmark`,
  `wordmarkDark`) that is left out keeps its value, and `null` removes it.
- The look is replaced as a whole when the file has `mode`, and kept when the
  file has none of its fields. `"mode": null` removes it.

```json
{"name": "Kerinci Data", "wordmark": null}
```

`--images=off` on `show` leaves the images out, for a file you want to read or
edit; setting it back keeps them. `server theme reset` and
`provider theme reset <provider>` remove both parts.

`provider theme show` prints what the provider has set itself, not what its
customers see in place of what is missing.

To give every server the same theme, see the
[fleet manager docs](docset:fleet/your-brand/white-label-a-server).

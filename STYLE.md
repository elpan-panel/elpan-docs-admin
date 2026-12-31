# Writing guidelines

These docs cover **running an Elpan server**: installing it, the **admin
app** at `https://admin.<server hostname>/`, the operator CLI `elpanctl`
(and the maintenance CLI `elpan-maint`),
and the server API. The reader is the server's administrator, usually a
hosting company. Address the reader as "you". Call the people who host with
the reader "account holders", and the things they own "accounts". Do not
call them "your customers", "users" or "end users": a *user* is ambiguous
between an admin user, an account, and an account's domain users.

The account holder's side has its own docs, in elpan-docs-account
(<https://elpan.io/docs/account/>). Link to them for what an account holder
sees; don't explain it again here.

The admin app explains itself, and `elpanctl list` and `--help` list every
command and option. The docs explain what neither can: the concepts, what
the server does in the background, the reasons behind the defaults, and how
the pieces fit together. They are not a click-by-click walkthrough, and they
are not a copy of `--help`.

## Who the page is for

These docs are for the server operator, the account docs for the account
holder, and neither holds what only Elpan's developers need: that goes in
the panel's dev docs, elpan-panel `docs/`. Before you add something, ask
whether it is about how the operator manages the server. If it isn't, it
probably belongs to the dev docs.

Dev information, kept out of these docs:

- the package versions a release requires, and which package does what
  inside a feature (if a move or an update can't run because of a version,
  the tool or the panel says so);
- how a package does its part: privhelpers, PAM and sshd blocks, units and
  files the operator never touches, internal file formats, state files;
- timings and algorithms that change nothing the operator does (backoff
  schedules, jitter, how a lease is renewed), unless the operator waits on
  them or plans around them;
- the reasons one design was chosen over another, unless the reason tells
  the operator what to do or not to do;
- settings for testing Elpan itself (a test license server, lab overrides).

What stays: what the operator sees, decides and runs; the settings and
files they are meant to change; the logs and commands to diagnose a
problem; the consequences of a setting; what leaves the server.

### Nothing only the developers need

Information that only helps the people who build Elpan (the panel's
developers, us) never goes in these docs, however accurate it is: put it in
the dev docs, elpan-panel `docs/`. If you are documenting a feature you
just built, most of what you know about it is of this kind.

### Nothing that will soon be obsolete

Document the product as it is and will stay. Leave out what stops being
true or useful within a release or two:

- a deprecation or a migration in progress (an algorithm, a key type, a
  format or a registration method being phased out) and the steps for it;
- a one-time event at an upgrade ("everyone is signed out once at the
  upgrade that brings …");
- "since release X", "no longer", "used to" history;
- a workaround for a defect about to be fixed.

If such a change needs telling, it belongs in the release notes or the
news, not here. Once a transition is over, the docs describe its end state
only.

### For providers

Documentation for hosting providers' staff (and the operator's own support
staff on the default provider) lives in its own repository,
`elpan-docs-provider` (<https://elpan.io/docs/provider/>). Link there for
the provider panel, provider API, white-label setup and provider WHMCS;
cover only the server operator's side here in `docs/providers/`.

### For fleet managers

What several servers share is in `elpan-docs-fleet`
(<https://elpan.io/docs/fleet/>). DNS clusters and billing systems are there
in full, for one server too: link there with `docset:fleet/…`, and say here
only what the operator of one server meets, such as a publication failure.

## Voice

Write like an engineer explaining the panel to a colleague: plain, direct,
and short. Say what a thing is, what it does, and what to watch out for,
then stop. The model is [rekalogika.dev](https://rekalogika.dev).

- **Lead with the point.** Open a page or a section with one sentence that
  says what the thing is or what the guide gets you. A fragment is fine:
  "From a bare server to one that hosts its first account."
- **Cut the throat-clearing.** No "This page explains", "It is important
  to understand", "Learn this idea first", "The last point explains
  something". Start with the idea.
- **Say it once.** Don't restate a sentence in other words, and don't end a
  section by summarizing it. If a table or list already says it, the prose
  doesn't repeat it.
- **Natural sentences.** Join closely related facts in one sentence instead
  of a string of short ones. Vary the length. A sentence that runs past
  about 30 words usually holds two ideas; split it.
- **Use pronouns.** Write "it", "they", "that" when the referent is clear.
  Don't repeat the noun just to be safe.
- **Plain words.** "use", not "utilize"; "set", not "configure" when either
  works; "need", not "require". Contractions are fine ("don't", "it's",
  "you'll"), and so are "e.g." and "i.e.".
- **Active voice** when who acts matters: "the panel rejects the message".
  Passive is fine when the actor is obvious or irrelevant: "your zones are
  signed with DNSSEC by default".
- **Imperatives for instructions.** "Open **Services**", not "You should
  open **Services**".
- **Fragments in lists.** List items and table cells can be noun phrases or
  short fragments without a full sentence ("Transaction support.",
  "The addresses that point its domain to this server.").
- **Concrete over abstract.** Give an example (`example.com`,
  `/wp-login.php`) instead of describing the general case at length.
- **No idioms that don't translate.** The docs are machine-translated, so
  avoid wordplay and culture-bound idioms. Ordinary technical phrasing
  ("out of the box", "under the hood") is fine.
- **Inform, don't exclaim.** State the fact and let it carry its own
  weight. No "Learn this first", "This is important", "Read this again",
  "Remember that". No exclamation marks.
- **Don't belittle.** No "simply", "just", "easy", "obviously",
  "of course".
- **Describe only what the panel does.** Don't warn about a mistake the
  panel doesn't let you make. Check the facts against the existing page,
  not against what seems plausible.

### Formatting

- Break a list of things into a **list**; break a comparison (settings and
  their effects, this against that) into a **table**.
- Use *italics* only when you introduce a term. Use **bold** for UI labels.
- Bold a term followed by a colon to define a set of terms in a list:
  "**Zone**: the container your domains live in."
- Before an irreversible step, put the warning before the instruction.

## Tone

- Respect the reader.
- Do not describe the obvious in the UI. Do not write "click the Save
  button to save". Say where a thing is one time, then explain what
  matters.
- Do not translate the UI's own words. No "The page says | What it means"
  table, and no list of statuses, badges, messages, buttons or columns
  whose explanation only says again what the label says ("**Expired**: the
  certificate has expired", "**2 of 3 domains**: you can add one more").
  It tells the reader they can't read. Explain a label only for what it
  doesn't show: a cause, a timing, a consequence, what to do next. If only
  some labels need that, write those in prose and leave the rest out. If
  the label itself is unclear, the fix is the label in elpan-panel, not a
  gloss in the docs.
- Concept first. Open each page with the purpose of the feature and the one
  or two facts that are not obvious. Give the details after that.
- State each default and its result plainly. "DMARC defaults to reject:
  mail that fails authentication is rejected, not quarantined."

**Asides hold the traps.** A caveat in the middle of a paragraph is a
caveat that nobody reads. Move it out, into one of Starlight's four kinds:

| Type | Use for |
| --- | --- |
| `:::danger` | Loss of data, loss of access, or a security hole. Irreversible. |
| `:::caution` | The common mistake. The thing that fails without a message. |
| `:::tip` | The shortcut, the recommended posture, where to look first. |
| `:::note` | A limit or an exception that you state one time, or the reason behind a design decision. |

Give each aside a title in brackets, such as
`:::caution[Reserved names]`, when the point fits into a phrase. Two or
three asides on a page is usually correct. A page where everything is
an aside emphasizes nothing.

## Terminology

Use UI labels and command names word for word. The English source strings
are in elpan-panel (`packages/app-admin/src/Menu/AdminMenu.php`, the admin
controllers and templates). They are not in the XLIFF files. Commands and
their options are in `packages/app-cli/src/Command` and in
`elpanctl list`, and the maintenance commands in
`packages/app-maint/src/Command` and in `elpan-maint list`.

These are the core terms. Elpan has four party tiers — **server** (managed
by **admin users**) → **hosting provider** → **account** (owned by an
**account holder**) → **domain user**. Bare "account" always means the
hosting account, never a domain user or a domain address. Use these terms
consistently:

| Term | Meaning |
| --- | --- |
| server | The Elpan server that you administer. One installation is one server. |
| admin app | The web panel at `https://admin.<server hostname>/` that you sign in to. |
| admin user | A person who can sign in to the admin app. |
| account | A hosting account on the server. Its holder signs in to the account panel. Bare "account" always means the hosting account, never a domain user or a domain address. |
| account holder | The person or company that owns an account. |
| hosting provider | A customer of yours that sells hosting from the server and manages accounts of its own on the provider panel (`provider.<server hostname>`). "Provider" for short, but "Hosting providers" in titles and wherever "provider" could mean an identity, DNS or model provider. The panel never says "reseller"; the provider pages say once that other control panels call it that. |
| default provider | The provider the server names as its default, `server` unless renamed: the operator's own customers' accounts and plans are its. Every account and plan belongs to a provider; never write "the operator's accounts" as if they had none. |
| domain address | Any address on a mail-enabled domain (`DomainAddress`): a domain user, send-only address, group, forwarder, rejector, relayer, or mailing list. "Address" for short when the context cannot be mistaken for an IP address. Never "domain account". |
| domain user | The owner of a mailbox in an account (`DomainUser`). Its sign-in and OpenID Connect identity are separate from the account's. Never "host user", "email user", or "domain account". |
| send-only address | An address (`SendOnlyAddress`) that sends mail with an app password, never receives mail, and cannot sign in. Never "send-only account" or "send-only user". |
| `elpanctl` | The operator CLI. It runs across all accounts on the server. |
| `elpan-maint` | The maintenance CLI: the commands that work while the panel's web process is down or not set up yet (`server init`, `server login`, `deploy run`, `intent status`, ...). They are not in `elpanctl`. |
| server API | The admin HTTP API at `/api/v1` on the admin host, used with server API keys (`espat_…`). |
| hostname | A single name such as `www.example.com`. |
| service | A capability attached to a hostname: a website, mail, a DNS zone, or an identity provider. |
| shared IP address group | A set of addresses (IPv4 and IPv6) that accounts' services share. |

## Commands

- Put a command in a code block, ready to paste, with placeholders in angle
  brackets: `elpanctl account create <name>`. Commands run in a root shell
  on the server (`elpanctl` reaches the panel over a socket only root can
  reach; `elpan-maint` is `/usr/sbin/elpan-maint`, root only, and switches to
  the panel's own user itself); say so when one runs elsewhere. A command of `elpan-maint` is always written with it, never
  with `elpanctl`.
- Name a command by its full name, its words separated by spaces
  (`server admin-user create`), as `elpanctl` prints it; never by the colon
  form (`server:admin-user:create`), which `elpanctl` refuses (`elpan-maint`
  still accepts it), nor by an abbreviation either one happens to accept.
- When the admin app and `elpanctl` both do a thing, say so, and say what
  only one of them can do.

## Titles and casing

Page titles, headings, and `_category_.json` labels are in **sentence
case**. Capitalize the first word. Capitalize nothing else except what
running prose capitalizes: proper nouns, product names, and acronyms. For
example: "Install a server", "Backups", "How DNS publication works".

A title that names a panel screen is the exception. It takes the UI label
word for word, with its Title Case. The terminology rule outranks the
casing rule, because a reader who matches a docs page to a menu entry is
better served by "File Manager" than by consistent casing. So: "Admin
Users", "Shared IP Address Groups", "ACME Client Accounts".

Word for word means word for word. The exemption applies only when the
title **is** the label. "Outgoing mail" names no screen, so it is sentence
case; "Outgoing Mail Queue" is the label. Check
`packages/app-admin/src/Menu/AdminMenu.php` in elpan-panel. Do not assume
that a title looks official enough to qualify.

Sidebar categories are always sentence case. This includes the categories
that share a name with a menu section, such as "Domains & services". A
category is the docs' own organization. It is not a screen.

A title that describes a task is imperative, not an `-ing` form: "Install
a server", not "Installing a server".
A title that names a thing is a noun phrase: "Backups". The UI-label
exemption above outranks this rule.

## Structure

- One page for each feature or concept. Keep a page under approximately
  1,500 words.
- A page is `src/content/docs/<section>/<page>.md`. Its front matter holds
  `title` (shown as the page's heading: the body has no `#` heading of its
  own), `description` (search and SEO use it), and `sidebar: {order: N}`
  (its place in its section).
- A section is a directory with a `_category_.json` (`label`, and
  `position` among its siblings) and an index page: either an `index.md`
  of its own, or an `index.mdx` with the section's description and a card
  for each page in it (`<CategoryIndex />`).
- **Default hostnames.** `admin.`, `provider.`, `control.` and
  `accounts.<server hostname>`, `accounts.<domain>` and `mail.<domain>` are
  defaults, not fixed names. Say "by default" where a page gives one as the
  address of something; an example ("such as", "e.g.") and a command need
  no such words. Say that a name can be changed only where the product has
  a way to change it.
- **Links.** Link another page of these docs by its file, relative to the
  page (`[text](../accounts/limits.md)`); the build turns it into the page's
  URL and fails on a missing page or heading. Link the other documentation
  sets with `docset:` and the path of the page there, never a URL
  (`[text](docset:account/email/addresses/)`): a white-labeled copy points them
  at its own sites (README.md, "White-labeling").
- Link to a concept from a guide. Do not explain the concept again.

**The docs do not follow the panel's menu hierarchy.** The two answer
different questions, and each one is optimized for a different thing. The
menu is optimized to get you to a screen quickly. The docs are optimized to
explain a subject. Organize the pages by what a reader wants to understand,
at the highest level that still holds together. Do not organize them by
where the feature is in the UI, and do not make one docs category for each
menu category.

Where the two agree, that agreement is a convenience, not a constraint.
Where they disagree, the docs win. The admin app's menu groups screens by
where an operator looks for them (**Server**, **Security**, **Mail**…); the
docs split by subject (DNS, mail, certificates, web applications,
security), and a subject that is only on the command line, such as
installation or backups, gets its pages too.

Use the UI label word for word when you name a screen, and say where the
screen is; name the command when there is one. A reader can then get from a page to the panel. That wayfinding
is the only purpose the mapping ever had.

## Translation

Starlight's i18n translates the site. Two rules keep pages translatable:

- Never depend on position. Do not write "as shown above" or "the image
  below". Screenshots come later and they can move.
- Do not put a UI string in the middle of a sentence in a way that breaks
  when a translator changes the label. Quote the label: open
  **Admin Users**.

## Screenshots

Write each page so that it works without images. A screenshot
of the panel is a saved page that the build draws in the brand's theme: take
it with the `panel-screenshot` skill in `elpan-dev`, on a leased panel named
`server.test` with account `tambora` and domain `tambora-supply.test`
(**Tambora Supply**). It goes into `panel/screens/<name>.html`; the page links
`src/assets/screens/rendered/<name>.png` by its relative path. The reader may
see it in another brand's colours, so never refer to a colour in it. A
terminal's screenshot stays an image, in `src/assets/screens/`.

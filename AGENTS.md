# elpan-docs-admin

The server administrator docs of Elpan (Astro and Starlight), served at
<https://elpan.io/docs/admin/>. The reader is the server administrator.
elpan-website builds and publishes them with Elpan's brand (its README,
"The documentation sets"). The repository itself is a standalone site that
licensees fork and white-label (CC BY 4.0; `README.md`, "White-labeling",
elpan-issues `plans/docs-astro.md`).

Read `STYLE.md` before you write or change a page, and follow it. The rules
broken most often:

- **Only what the operator needs.** These docs are for the server
  operator; the account docs (elpan-docs-account) are for the account
  holder. What only the developers of Elpan need is in neither: it goes in
  the panel's dev docs, elpan-panel `docs/`. Before adding anything, ask:
  does it help the operator manage the server? If not, it is dev
  information. That covers which package versions a release requires, how
  a package does its part (privhelpers, PAM blocks, rendered files the
  operator never touches), internal file formats and state files, and the
  reasons a design was chosen over another. A requirement the operator
  can't meet is for the panel or a tool to say, not the docs.
- **Nothing only the developers need.** Information that only helps the
  people who build Elpan (us) never goes in these docs, however accurate:
  it goes in the dev docs, elpan-panel `docs/` (STYLE.md, "Nothing only
  the developers need").
- **Nothing that will soon be obsolete.** No deprecation or migration in
  progress, no one-time upgrade note, no "since release X" or "no longer"
  history: document the product as it is and will stay (STYLE.md,
  "Nothing that will soon be obsolete").
- **Don't restate the UI.** The admin app's wording and `elpanctl --help`
  are meant to be clear on their own. Never add a table or list that maps what the page says to what it
  means, or that glosses statuses, badges, messages, buttons or columns
  with their own words again. Explain only what the screen can't show: a
  cause, a timing, a consequence, what to do. When a label needs a gloss to
  be understood, change the label in elpan-panel instead.
- **Say it once.** No summary of what a table or a list already says.
- **Use UI labels word for word**, in bold, checked against the code in
  elpan-panel, not guessed.
- **Mock names, one per role.** The reader's company, which runs the
  server, is **Kerinci Data**: the server is `srv1.kerinci-data.test`, and
  whatever else the operator owns is below `kerinci-data.test` too. A second
  operator is **Siargao Systems** (`srv1.siargao-systems.test`). Never put
  the server below a customer's domain. A hosting provider is **Bromo
  Hosting** (`bromo-hosting.test`), an account **Tambora Supply** (account
  `tambora`, domain `tambora-supply.test`), a second one **Sumba Loom**
  (`sumba`, `sumba-loom.test`). An admin user is `admin`; `alice@` is a
  domain user. `server.test` is the server in screenshots only. Keep neutral
  `example.com` where prose needs no brand; never use `Northwind`, `Acme`,
  `Contoso`, or `Fernhollow`. The full table is in elpan-dev's `AGENTS.md`
  ("Mock names").
- **Screenshots.** A screenshot of the panel is a saved page, not an image:
  `panel/screens/<name>.html`, drawn in the brand's theme when the docs are
  built, light and dark. Take it with the `panel-screenshot` skill
  (`.agents/skills/panel-screenshot/SKILL.md` in `elpan-dev`) and link it from
  the page as `src/assets/screens/rendered/<name>.png`, by its relative path.
  Never edit a saved page by hand, nor `theme/` and `panel/rules/`, which are
  copies. This repository is public: a saved page holds only what it shows.

- **No Elpan look in the repository.** It ships Starlight's default look
  and a neutral `src/brand/` for licensees to replace; Elpan's own brand
  for elpan.io is elpan-website `docs-brand/`. Keep `src/brand/` small and stable:
  every change there is a conflict in a licensee's rebase.
- **Links** to another page are to its file (`../accounts/limits.md`),
  to another documentation set `docset:<set>/<path>`, never an elpan.io
  URL (STYLE.md, "Structure").

`npm run build` checks the links and headings; run it before you commit.

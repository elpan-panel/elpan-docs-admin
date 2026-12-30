---
title: Deployments from git
description: "The server's side of the accounts' deployments from git: the deploy workers and how many run at once (panel_deploy_workers), what a stop of the workers does to a run, a build run as the account inside its limits, what a build can reach on the network and the cloud metadata address refused to accounts, the push receiver, previews of pull requests and the preview domain they need, pushes to a repository on the server and the account API they call, the accounts' forge connections and the outbound policy their calls obey, pointing GitHub at a GitHub Enterprise Server (ELPAN_GITHUB_WEB_URL, ELPAN_GITHUB_API_URL), the account deployment commands, the limits and the journal."
sidebar:
  order: 6
---

An account holder can deploy a branch of a git repository to a website or
an app server: the panel fetches it, builds it into a release in the
account's home, switches the target to it, checks it and switches back if
the check fails. The holder's side is in the account docs,
[Deploy from git](docset:account/git/deploy-from-git). This page is
the server's side.

## The deploy workers

Runs are done by workers of their own, `elpan-panel-deploy@<n>`, so that a
long build never holds up the panel's other background work. They belong
to the panel's worker pool: they start, stop and restart with
`elpan-panel-worker.service`.

The number of workers is how many runs the server does at once: 1 on the
tiny and small [sizing profiles](../operations/sizing-profiles.md), 2 on
standard and large. A run holds its worker from the fetch to the end of
the build, up to the account's run time limit; the others wait in the
queue. Besides that, an account runs one deployment at a time, and a
deployment one run at a time. To change the count, set
`panel_deploy_workers` in `/etc/elpan/sizing.conf` and run `elpan-sizing
apply`, which starts or stops workers to match:

```
panel_deploy_workers=4
```

:::caution[Stopping the workers fails the runs in progress]
An upgrade of the panel, a restart of the worker pool, or an `elpan-sizing
apply` that lowers the count stops the workers, and a stop doesn't wait for
a build. A run interrupted that way fails before its switch, so the
account's live release is untouched, and its holder deploys again. A
worker killed outright leaves its run to be settled as failed within a few
minutes.
:::

What the runs did is in the journal, under `[DEPLOY:RUN]`:

```
journalctl -u 'elpan-panel-deploy@*' -g DEPLOY:RUN
```

## A build runs as the account

Every step of a run that touches the account's files (the fetch, the
build and after-switch scripts the holder wrote, the switch, the pruning)
runs as the account's user, in the account's slice. The scripts run in a
transient unit, `elpan-deploy-<run id>-build.service` under
`user-<uid>.slice`, so:

- the account's **Memory limit**, **CPU quota**, **IO weight** and
  **Process limit** cap the build together with the account's other
  processes, and its use is the account's;
- at the account's deploy run time limit the unit is stopped, every
  process it started with it;
- the releases, the git mirror and the logs are in the account's home
  (`~/deploy/<name>/`) and count against its storage limit;
- the deploy key and any token are in `~/.config/elpan/deploy/<name>/`,
  readable by the account alone, and go with the home in backups and
  account moves. Only each deployment's webhook secret is also in the
  panel's database, where the receiver needs it.

A build is the account's own code running as the account: it is what the
account could run from its shell or a cron job, with the same reach.

## What a build can reach

A fetch and a build connect as the account's user, so the firewall's
rules for the accounts apply to them, the same as to the account's shell:
the internet, the server's public addresses, private networks, and local
ports other than the server's own services. A repository URL can only be
`https://` or SSH, and an SSH host key is checked against the one the panel
ships or the holder confirmed.

The firewall refuses TCP to link-local addresses (`169.254.0.0/16`,
`fe80::/10`) and to `fd00:ec2::254`, on any port but 53, to every user but
root. That is where a cloud's instance metadata service answers, which
hands its user-data, and on some clouds the instance's credentials, to
whoever asks. Root keeps it for cloud-init and the cloud's agents, and so
do DNS and UDP (a cloud's resolver and time servers). A rule of yours in
`/etc/elpan/firewall/output.d/` comes before this one, so it can let a
user through that needs it.

## The push receiver

A forge's webhook, for a push or a pull request, reaches the server at
`https://<the account panel's host>/hooks/deploy/<deployment id>`, and a GitHub
App's at `https://<the account panel's host>/hooks/deploy/github-app/<connection id>`;
both must be reachable from the forge. Each delivery is checked against the
deployment's own secret (a GitHub App's, against the app's), and a refusal
answers with an empty body. The
receiver is rate-limited per address and per deployment before it looks
anything up. Its outcomes are logged under `[DEPLOY:WEBHOOK]`, a refusal
with its cause:

```
journalctl -u 'elpan-panel*' -g 'DEPLOY:(WEBHOOK|GITHUB-APP)'
```

## Previews of pull requests

A pull request against a deployment's branch, from a branch of the same
repository, is built into an account preview under the server's
[preview domain](../ai-features/site-builder/preview-domain.md), while the holder has
previews on for that deployment
([Previews of pull requests](docset:account/git/pull-request-previews)).
A pull request from a fork is never built: its code is not the holder's,
and the build would run it as the account.

A preview's run is a run like any other: it holds a deploy worker, runs as
the account within its run time limit, and its release is in the
account's home. Previews follow the preview domain: on a server whose
license or edition has none, or while it is being prepared, the holder's
pages say why and nothing is built, while deploys of the branch go on. A
preview left 7 days without a push is removed by the scheduler, hourly.

A preview not revoked, a release not removed, or a comment the forge did
not take is in the journal, under `[DEPLOY:PREVIEW]`:

```
journalctl -u 'elpan-panel*' -g 'DEPLOY:PREVIEW'
```

## Pushes to a repository on the server

A deployment can take its code from `~/deploy/<name>/repo.git`, which the
holder pushes to over the account's SSH
([Push to a repository on the server](docset:account/git/push-to-the-server)).
The repository's `post-receive` hook, run as the account in its SSH
session, posts the commit pushed to the account API at the account panel's
host over HTTPS, with a key that can deploy that one deployment, kept in
`~/.config/elpan/deploy/<name>/`. So the server must reach the account
panel's host, as the account's user, at the address the name resolves to
on the server. When it can't, the push still succeeds, and tells the
holder to deploy from the panel.

A push needs the account's SSH sign-in: a login shell of `nologin`,
`false` or `transfer-only-shell` refuses it, and so does a server that
takes keys only, until the holder adds one. The holder's page says which.
A hook that could not be written or removed is in the journal, under
`[DEPLOY:PUSH-HOOK]`.

## Forge connections

An account can connect its account on a forge, so that its deployments
take a repository by name: GitHub through a GitHub App the holder makes
under their own GitHub account, GitLab, Forgejo and Gitea with an access
token ([Forge connections](docset:account/git/forge-connections)).
The panel then calls the forge's API to check the token, list the
repositories, make and remove the deployments' webhooks and set a commit
status for each deploy, and for GitHub to take over the app it made and
mint its short-lived installation tokens. The token, or the app's key and
secrets, are in the account's home (`~/.config/elpan/forges/<id>/`),
readable by the account alone; only a GitHub App's webhook secret is also
in the panel's database, for the receiver.

Every one of those calls goes through the panel's outbound policy, as a
webhook endpoint's does: a forge on a private, loopback or link-local
address, or on one of the server's own addresses, is refused when the
holder connects it and on every later call, by the address the name
resolves to at the time. A self-hosted forge, or a GitHub Enterprise
Server, must be reachable at a public address. A fetch is not such a
call: it runs as the account, under the firewall's rules for builds
([above](#what-a-build-can-reach)).

What failed is in the journal, under `[DEPLOY:FORGE]` (a webhook not made
or not removed, credentials not removed, a GitHub App's installation not
removed), `[DEPLOY:GITHUB]` (an app or an installation token not kept) and
`[DEPLOY:STATUS]`:

```
journalctl -u 'elpan-panel*' -g 'DEPLOY:(FORGE|GITHUB|STATUS)'
```

A commit status the forge refuses is also a line in the run's log, and
never fails the run.

### GitHub Enterprise Server

**Connect GitHub** makes the app on github.com. To have the server's
accounts connect a GitHub Enterprise Server instead, set its web and API
addresses in the environment of every panel unit, with a drop-in that
applies to all of them, `elpan-panel-.service.d`:

```
# /etc/systemd/system/elpan-panel-.service.d/github.conf
[Service]
Environment=ELPAN_GITHUB_WEB_URL=https://github.kerinci-data.test
Environment=ELPAN_GITHUB_API_URL=https://github.kerinci-data.test/api/v3
```

Then reload systemd and restart the panel, which also interrupts the
deploy runs in progress:

```
systemctl daemon-reload
systemctl restart elpan-panel.service
```

New connections go to the addresses set. A connection keeps the ones it
was made with, so changing them later leaves the apps already made where
they are. The Enterprise Server must reach the panel's host for the app's
webhook, and the panel must reach it at a public address (above).

## Commands

The account holder creates, changes and removes deployments. You can read
them, start and roll back runs, and pause a deployment:

| Command | What |
| --- | --- |
| `account deployment list <username>` | The account's deployments, with each one's live commit and last run. |
| `account deployment view <username> <deployment>` | One deployment, by name or id: its source (for a repository on the server, the remote the holder pushes to), scripts, shared paths, host key and the releases on disk. |
| `account deployment deploy <username> <deployment> [--commit=<id>]` | Deploy the branch's newest commit, or the commit named, which must be on the branch. |
| `account deployment roll-back <username> <deployment> [--release=<id or commit>]` | Switch back to a kept release, the one before the live one without `--release`. No build runs. |
| `account deployment pause <username> <deployment>`, `resume` | While paused, every trigger is recorded as skipped and nothing is built. |
| `account deploy-run list <username> <deployment>` | The deployment's runs, newest first, with their trigger and who started them. |
| `account deploy-run view <username> <run id>` | One run: its steps and the newest 64 KiB of its log, secrets masked. |
| `account forge-connection list <username>` | The account's forge connections: the forge, its address, the forge's user and when its token was last checked. |

The account holder sees the runs you start as started by the server
administrator, with your name. Nothing here shows a webhook secret, a
deploy key or a forge's token.

## Limits

Three account limits govern the feature: how many deployments the account
can have, the time limit of one run, and how many pull-request previews it
keeps at once. Their defaults and options are in
[Limits](../accounts/limits.md#deployments-from-git). Deployments are off
on a [demo server](../operations/demo-server.md).

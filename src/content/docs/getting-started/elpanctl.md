---
title: elpanctl
description: The operator CLI. Where it runs, how to find a command and its help, the output formats for scripts, the refresh commands and when to run them, and driving a server from another machine with a profile.
sidebar:
  order: 3
---

`elpanctl` is the operator CLI: most of what the admin app does, and the
server tasks that have no screen, such as restoring a backup and the bulk
repairs. It runs across all accounts on the server.

The commands that must work while the panel's web process is down or not
set up yet, initializing the server and the deploy tasks of an upgrade
among them, are not elpanctl's but [elpan-maint](elpan-maint.md)'s. The
emergency sign-in is both: `elpanctl server login` on the server, and
`elpan-maint server login` while the web process is down
([Emergency sign-in on the host](../admin-access/break-glass.md)).

It runs in a root shell on the server: it sends each command to the
running panel over a socket only root can reach, so you never run it
through `sudo -u`. From another machine, or as another user on the server,
it drives the server over HTTPS with an API key instead
([From another machine](#from-another-machine)). Either way the panel's web
process does the work; what must work without it is
[elpan-maint](elpan-maint.md)'s.

```
elpanctl <command> [arguments] [options]
```

## Finding a command

A command's name is a few words separated by spaces, such as
`server admin-user create`.

`elpanctl list` lists the commands with a one-line description each,
grouped by namespace, the first word of the name, and `list` takes a
namespace to show only its commands:

```
elpanctl list
elpanctl list account
elpanctl help account create
```

`elpanctl list` prints every command on a line of its own, so a family of
commands with a common prefix, such as `account purge run`, `account purge
list` and `account purge status`, stands together under its namespace, and
`elpanctl list account purge` shows just that family. No command is the
prefix of another: running the prefix alone (`elpanctl account purge`)
lists the commands under it.

`elpanctl help <command>`, or `<command> --help`, prints a command's
arguments and options. Commands are named by their full name; an
abbreviation `elpanctl` happens to accept is not a name to rely on.

The namespaces, by what they are about:

| Namespace | What it covers |
| --- | --- |
| `account` | Accounts: create, list, view, edit the limits, suspend, terminate, delete, impersonate, reset credentials, and the holds of accounts being moved. |
| `service`, `host` | Services (DNS zones, websites, mail, identity providers) and the hostnames they are attached to. |
| `address`, `domain-user`, `send-only-address`, `forwarder`, `group`, `rejector`, `relayer` | Domain addresses of a mail domain: list, view, delete, refresh, quarantine, and manage mailboxes, send-only addresses, forwarders, groups, rejectors and relayers. |
| `provider`, `plan` | [Hosting providers](../providers/index.md), their staff users and API keys; [hosting plans](../accounts/hosting-plans.md). |
| `server` | The server itself: `server view` and `server edit`, admin users, server API keys, sign-in help requests, the address mail leaves from, telemetry, the AI models and what they cost (`server ai`, [AI models](../ai-features/ai-models.md), [AI Usage](../ai-features/ai-usage.md)). |
| `license` | The server's [license](../operations/license.md). |
| `dns`, `certificate` | DNS publication and inspection, whether the server has a [DNS service](../dns-and-addresses/server-without-dns.md) and where its own zone is, and importing [dynamic hosts](../dns-and-addresses/dynamic-hosts.md); the server's place in a [DNS cluster](docset:fleet/dns-cluster/); certificates and the ACME accounts that issue them. |
| `backup`, `database` | [Backup locations](../backups/locations.md), [the schedule](../backups/schedule.md), assets and snapshots; accounts' databases. |
| `waf` | The [web application firewall](../websites/web-application-firewall.md). |
| `task` | Long jobs: list them, follow one ([below](#long-jobs)). |
| `webapp` | The web applications across all accounts: the inventory and its scans, installing, mass upgrades and remediation, the release feeds and advisory sources ([Web Applications](../websites/web-applications.md)). |
| `oidc` | The identity providers: their applications, who is signed in, and the server's signing keys ([Identity Providers](../accounts/identity-providers.md)). |
| `webhook` | The webhook endpoints of the server and of every account, their delivery log, and the event types ([Webhooks](../integrations/webhooks.md)). |
| `ip-address-group` | The shared IP address groups ([Shared IP Address Groups](../dns-and-addresses/shared-ip-address-groups.md)). |
| `appserver` | The accounts' application servers: list, view, create, remove, refresh. |
| `mail`, `mailing-list` | `mail tls status` and `mail tls probe` ([Outbound MTA-STS](../mail/outbound-mta-sts.md)); `mailing-list housekeeping` and `mailing-list member view`. |
| `assistant` | The AI assistant's conversations ([AI assistant](../ai-features/ai-assistant.md#conversations)); on the server only. |
| `search` | `search reindex`: the panel's search documents rebuilt, all of them, one account's, or only the menus and tools (`--global`). A task. |
| `webauthn` | The FIDO metadata the passkeys are checked against: `webauthn mds status`, `webauthn mds sync`, and `webauthn mds check-credentials`, which warns the owners of passkeys on a model with a compromise report, as the weekly run does (`--dry-run` sends nothing). |
| `geolocation`, `web-icon`, `email-icon` | What the panel finds about an address or a name: `geolocation lookup <ip>` (where it is, its network, its reverse name, the lists it is on), `web-icon fetch <hostname>` and `email-icon fetch <address>` (the icon the webmail shows, fetched now, with where it came from). |
| `housekeeping` | `housekeeping purge`: the nightly purges of old records, for running one by hand with a cut-off of your own ([Housekeeping](../operations/housekeeping.md)). |
| `dkim` | The server's DKIM key: `dkim status`, `dkim rotate` and `dkim revoke` ([DKIM Keys](../mail/dkim-keys.md)). |

Besides a command's own options, every command takes `-n`
(`--no-interaction`, no questions: for scripts). A command that asks for
confirmation before something destructive takes `--yes` (below).

### How the commands behave

Every command is an operation of the panel's admin API, which `elpanctl`
sends to the running panel over a socket only root can reach. Their help
comes from the panel, and their options are the API's fields:

- **Confirmation.** A command that asks for confirmation asks on a terminal;
  `--yes` answers it, and without a terminal the command refuses to run
  unless `--yes` is given. It never reads an answer from standard input.
- **Booleans.** `--persistent-services` on its own is `on`;
  `--persistent-services=off` (or `on`, `true`, `false`, `yes`, `no`,
  `1`, `0`) says which.
- **Empty values.** `--storage-limit=` (nothing after `=`) is no limit,
  as an empty field is in the admin app.
- **Repeatable options.** An option that takes a list, such as `server
  edit --admin-email`, is given once per item; once with an empty value
  clears the list.
- **A list of arguments.** A command whose last argument is a list, such
  as `backup asset backup <assets>...` or `account reset <username>...`,
  takes the rest of the command line's arguments for it, and the panel
  takes them in one request: if one of them is wrong, none is done.
- **Several values.** Many commands whose last argument names one thing,
  such as `domain-user create <address>...`, `account suspend
  <username>...` or `server api-key revoke <id>...`, take several of it:
  one request each, in order ([below](#several-values)).
- **Files.** A command that reads a file, such as `database restore
  <database> <dump>` or `certificate import <bundle>`, takes its path, or `-` for standard input; `elpanctl`
  reads it, as the user who runs it, and sends it to the panel.
- **Downloads.** A command whose result is a file, `database dump` and
  `backup asset tar`, writes it to `-o <file>` (`--output`), first as
  `<file>.part`, renamed only once the panel has sent all of it: a download
  cut short fails and leaves no file. Without `-o` it goes to standard
  output, which must not be a terminal. The panel writes nothing on the
  server.
- **Icons.** `web-icon fetch` and `email-icon fetch` answer the icon in the
  reply, beside its type and where it came from: its bytes are `content`,
  base64. To save one:
  `elpanctl web-icon fetch example.com --format=json | jq -r .content | base64 -d > icon.png`.

### Several values

A command whose help shows its last argument as `<address>...` or
`<username>...`, and that is not a list of the kind above, runs once for
each value you give, in the order given:

```
elpanctl domain-user create alice@example.com budi@example.com orders@example.com
```

- **A failure does not stop the others.** One that the panel refuses, such
  as an address that is already taken, is reported on standard error with
  its value, and the next one runs. At the end `elpanctl` says how many
  failed and which, and exits 1; it exits 0 when none did. A panel that
  stops answering, or Ctrl-C, stops it at once.
- **One confirmation.** A command that asks for confirmation asks once,
  naming every value; `--yes` answers it.
- **Options apply to each.** `elpanctl domain-user edit` of three mailboxes
  with `--quota=5Gi` sets the quota of all three.
- **No shared secret.** An option read without echo, such as
  `domain-user create --password`, is refused with several values: a
  password typed once for many mailboxes is one password shared by all of
  them. Leave it out and the panel makes one for each, shown with its
  address; set one yourself afterwards with `elpanctl domain-user password
  <address>`.
- **Output.** On a terminal the replies are one table, with the columns
  the command names (`domain-user create`: the address and its password),
  or each reply under its value. With `--format=json` they are a JSON
  array; with `--format=jsonl` one reply per line, the same shape for one
  value as for several, which is the form for a script that passes a
  varying number of values.
- **Long jobs** run one after another, each followed as one would be
  ([below](#long-jobs)); Ctrl-C leaves the running one to the worker and
  starts no more, and `elpanctl` names the values it did not start.

With one value none of this applies: the reply and the exit code are the command's own.

### Long jobs

A command that starts something long, such as `account purge run`,
`account purge retry`, `account home backup`, `account quota audit`,
`account apply-memory-default`, `backup asset backup`, `backup run`,
`database upgrade run`, `database reapply-limits`,
`certificate provision manual`, `dns republish`, `dns caa check`,
`dkim rotate`, `webapp scan` or `webapp upgrade`, does not do the work itself. The panel queues it as
a *task* for a background worker and answers at once; `elpanctl` then
follows the task until it has finished, and shows how far it has got: the
step it is on, `3/21` where the steps are counted, and the last lines the
job logged. It returns when the task has settled, 0 when it succeeded and
non-zero when it failed or was cancelled, with the reason on standard
error.

- **`--no-wait`** queues the job, prints the task's id and returns at once.
- **Ctrl-C** stops following and leaves the job running: it is the
  worker's, not the terminal's. `elpanctl` prints the command that picks
  it up again.
- **`elpanctl task show <id>`** prints where a task has got to, once;
  with `--follow` it follows it as the command that started it would.
- **`elpanctl task list`** lists the recent tasks, newest first: `--kind`
  (`account-purge`, `backup-run`, `database-upgrade`, …; the list shows each
  task's) and `--limit` narrow it. Deletions and the
  scheduled backups are tasks too.
- **The result.** A job that makes something to read, such as `account
  quota audit`'s findings, prints it when it has succeeded;
  `--format=json` gives it as the panel sent it. A job whose failure is a
  finding, such as `webapp audit` finding advisories, fails (exit 1) and
  keeps what it found: `--format=json` prints it beside the error.

```
elpanctl account purge run shop --now --yes --no-wait
elpanctl task show 0193b0c4-5e1f-7a2b-9c3d-4e5f60718293 --follow
elpanctl task list --kind=account-purge
```

With `--format=json` `elpanctl` prints the task as the panel last sent
it.

## Output formats

Commands that list things print a table by default and take `--format`:

| Format | Shape | For |
| --- | --- | --- |
| `table` | Aligned columns, the default. | Reading. |
| `tsv` | One row per line, tab-separated, with a header row unless `--no-header`. | `awk`, `cut`, `xargs`. |
| `jsonl` | One JSON object per line. | `jq`. |
| `json` | The panel's reply as it came. | `jq`. |

A command that shows one thing (`account view`, `server
view`, the reply of `account edit` or `account suspend`) prints it as two
columns, each member of the reply by its JSON name and its value:

```
username  shop
status    suspended
```

A list (`account list`) is a table with the columns the panel names for it,
and takes the same `--format` values; `--format=json` gives either kind as
the panel sent it, with every member.

A command that issues a setup link prints it in its reply, and
`--format=json` is the form for a script: `account create`'s holds the
username and the setup link (`setupLink`: `url`, `claimUrl`, `pin`,
`expiresAt`); `account reset`'s is a row per account (`username`, `url`,
`claimUrl`, `pin`, `reason`, `expiresAt`), `domain-user reset`'s and `domain-user
lockdown`'s a row per mailbox (`address`, `passwordReset`, `url`,
`claimUrl`, `pin`, `expiresAt`; a lockdown that keeps the password has no
link); `server admin-user create`'s holds `setupLink`, and `password` with
`--with-password`; `server admin-user reset-credentials`' holds
`username`, `url`, `claimUrl`, `pin`, `reason` and `expiresAt`.

The first column of a `tsv` listing is usually the identifier the matching
`refresh`, `view` or `remove` command takes, which is what makes the
pipelines below work.

## The refresh commands

The panel writes configuration to the host (Apache and nginx vhosts, mail
routing, DNS records, Unix users and their lock state, database logins)
whenever the thing it describes changes. A `refresh` command rewrites
that configuration for the objects it names as if they had just changed,
without changing anything in the panel's own records:

| Command | Takes | Rewrites |
| --- | --- | --- |
| `host refresh <hostname or UUID>...` | Hosts. | Each host's configuration and DNS records. |
| `service refresh <uuid>...`, or `--type`, `--owner`, `--all` | Services by UUID (from `service list`), or every one of a type or an owner. A task. | Their configuration. |
| `account refresh <username or UUID>...` | Accounts. | Each account's Unix side, and then its status again: the lock state of its Unix users, its websites, mail gates, DNS and database logins. |
| `address refresh <user@hostname or UUID>...` | Mailboxes, send-only addresses, forwarders, groups, rejectors and relayers. | Their mail configuration. |
| `ip-address-group refresh <group ID>...` | Shared IP address groups (from `ip-address-group list`). | Each group's web server configuration (Apache, and the nginx frontend of every host in the group), the name server's and the mail filter's lists of the group's addresses, and the server's own DNS records. |
| `appserver refresh <ID>...` | App servers (from `appserver list`). | Their firewall rules, files and units. |

When to run one:

- **After a release that changes what the server renders.** The upgrade
  runs its own deploy tasks ([Updates](../operations/updates.md)); when a
  release note says to refresh a kind of object, this is how.
- **When the host drifted from the panel**: the files on it no longer match
  what the panel holds, e.g. after a configuration file was edited by hand.
  The refresh puts back what the panel would have written.
- **After a repair of the panel's records**, so the host matches them.

For the daemons configured from the panel's intent, `elpan-maint intent
status` says whether each one applied it, and `elpan-maint intent rebuild`
writes the intent of every object again at once
([Server configuration](../operations/server-configuration.md)). The
server's own configuration is `elpan-maint server refresh`
([elpan-maint](elpan-maint.md#server-refresh)).

Refreshing everything of one kind is a `tsv` listing piped into the refresh
command:

```
elpanctl account list --format=tsv --no-header | awk '{print $1}' | xargs elpanctl account refresh
elpanctl ip-address-group list --format=tsv --no-header | awk '{print $1}' | xargs elpanctl ip-address-group refresh
```

Services need no pipeline: `service refresh --type=<type>` and
`--owner=<username or server>` refresh every service of one kind or one
account in a worker, which is how you refresh, say, every website and
nothing else (`service refresh --type=userwebsiteservice`).
[Hosts and services](../dns-and-addresses/hosts-and-services.md) covers the
service types.

## From another machine

The commands also work from another machine, or from a user other than root
on the server, through the admin host (by default
`https://admin.<server hostname>/`) with a server API key ([API
Keys](../integrations/api-keys.md)). Every Elpan server has `elpanctl`, so
one of your servers can drive the others. The key and where to send it are in a
*profile*, a JSON file:

```json
{
  "url": "https://admin.srv1.kerinci-data.test/",
  "token": "espat_<id>_<secret>",
  "ca_file": "/home/admin/private-ca.pem"
}
```

- `url` and `token` are needed. `url` is the admin host's.
- `ca_file` is for a server whose certificate comes from a private CA:
  the CA's certificate, in PEM. Without it the system's trusted CAs
  decide. The certificate is always verified; there is no option to skip
  it.
- Any other key is an error, so a misspelled one does not go unnoticed.

Name the profile on each command with `--profile`, or once in
`ELPANCTL_PROFILE`; the option wins over the variable:

```
elpanctl --profile=./server.json account list
export ELPANCTL_PROFILE=./server.json
elpanctl server view
```

The path is a file's path, relative to the current directory; elpanctl
does not look profiles up by name.

### Making a profile

- **On the server, as root:** `server api-key create` writes one with
  `--profile-out`, the key's token and the admin host's URL in it, mode
  `0600`:

  ```
  elpanctl server api-key create admin laptop --scope=all:readwrite --expires-at=2027-06-30T00:00:00Z --profile-out=./server.json
  ```

  Then copy the file to the machine that will use it.
- **In the admin app:** a new key's token, shown once on **Integrations ›
  API Keys**, comes with **Download Profile**, the same file made in your
  browser. Save it before you close the dialog: the token is not shown
  again.
- **By hand,** from a key made either way.

:::danger[The profile holds the token]
Anyone who can read the file can do what the key's admin user can, within
its scope. Keep it private: `chmod 600 ./server.json`. elpanctl refuses a
profile that its group or others can read, or that another user owns, and
it never prints the token.
:::

### What you can run

- **What the key's scope allows.** A read-only key sees only the commands
  that read; `elpanctl list` shows what the profile can do.
- **No socket-only command.** Some commands act on the host itself and are
  root's on the server alone, such as `server api-key create`: an API key
  cannot make another key. They are not offered with a profile, and the
  admin host answers them `404`.

Confirmations name the server they act on ("On srv1.kerinci-data.test:
Terminate account shop?"), so with several profiles you can see which
server you are about to change. What you do with a profile is done as the
key's admin user, and that user's
[allowed addresses](../admin-access/allowed-addresses.md) do not apply to
the key.

---
title: Configuration drop-ins
description: "Your own configuration beside the panel's in /etc/elpan, which drop-ins the transformers check and what a broken one does, what a mail drop-in must allow for since Postfix 3.11 (changed defaults, deprecated names, TLS protocol lists), the transformers' commands as root (run --force, diff, check, render, paths) and their man pages."
sidebar:
  order: 9
---

Your own configuration for a daemon goes in a drop-in directory under
`/etc/elpan/<svc>/`, which no package and no transformer writes. Most
transformers check your drop-ins with the configuration they render, so a
broken one stops the panel's changes from reaching the daemon, not the
daemon itself ([Server configuration](server-configuration.md)).

| Package | Drop-ins | Checked by the transformer | After a change |
| --- | --- | --- | --- |
| elpan-nginx | `/etc/elpan/nginx/conf.d/*.conf`, `/etc/elpan/nginx/ratelimit-exempt.d/` | Yes, with the whole configuration (`nginx -t`). | Reload it: `systemctl reload elpan-nginx`. |
| elpan-haproxy | `/etc/elpan/haproxy/conf.d/*.cfg` | Yes, with the whole configuration (`haproxy -c`). | Reload it: `systemctl reload elpan-haproxy`. |
| elpan-httpd | `/etc/elpan/httpd/default.conf.d/`, `<group UUID>.conf.d/`, `<hostname>.conf.d/` (`*.conf`) | Yes, each shared IP address group on its own (`httpd -t`). | Reload the group's server: `systemctl reload elpan-httpd@<group UUID>`. |
| elpan-mail-in | `/etc/elpan/mail-in/main.cf.d/`, `master.cf.d/` | Yes (`postconf -n` of the assembled `main.cf`). | The transformer reloads elpan-mail-in. |
| elpan-mail-out | `/etc/elpan/mail-out/main.cf.d/`, `master.cf.d/` | Yes, with the whole configuration (`postconf -n`). | The transformer reloads elpan-mail-out. |
| elpan-resolver | `/etc/elpan/resolver/conf.d/` | No: they are the resolver's, not the transformer's. | Reload it: `systemctl reload elpan-resolver`. |

The mail check finds a line Postfix can't read, not a setting it doesn't
know: a misspelled name passes, and does nothing. After a change to a mail
drop-in, look at the settings in force, with a warning for each name
Postfix does not use (`mail-in` instead of `mail-out` for incoming mail):

```
postconf -c /var/lib/elpan/mail-out/config -n
```

The daemons' man pages (`elpan-httpd(8)`, `elpan-nginx(8)`, ...) say what
goes in each and give examples.

## A broken drop-in

A transformer that checks drop-ins notices a change to one and checks
again within a minute. A broken one fails the check:

- **nginx, HAProxy, mail-in, mail-out**: the run fails and installs nothing. The
  daemon keeps its last good configuration, the panel's changes wait, and
  the **Configuration** screen shows the transformer **Failed** with the
  validator's message (for mail-out, the drop-in and its line).
- **Apache**: the groups the drop-in breaks are left as they are
  installed, the other groups go ahead, and the run fails, naming them. A
  virtual host whose new configuration breaks its group, such as a new
  website with a broken `<hostname>.conf.d/`, is refused instead and keeps
  its last good configuration (none, for a new one).

Fixing the drop-in is picked up on the next tick: the run passes,
installs what waited, and reloads.

:::caution[The check protects a reload, not a restart]
The transformer does not stop the daemon from reading a broken drop-in.
nginx's, HAProxy's and Apache's reloads test the configuration first and
keep the old one, but a restart, and a reboot, read the drop-in as it is.
After editing one, look at the **Configuration** screen before anything
restarts the daemon. elpan-mail-out alone checks its drop-ins at a start
too, and starts with its last good configuration when one is broken.
:::

## Apache MPM defaults

Each shared IP address group runs its own `elpan-httpd@<group UUID>`
instance under `mpm_event`, with these defaults in
`/usr/lib/elpan/httpd/conf.d/mpm-event.conf`:

| Directive | Default | Notes |
| --- | --- | --- |
| `ServerLimit` | `48` | Three times the active daemon cap (`16`), leaving 32 scoreboard slots for previous-generation children draining long-lived requests during graceful reloads (`GracefulShutdownTimeout 3600`). |
| `ThreadLimit` | `64` | Matches `ThreadsPerChild`. |
| `ThreadsPerChild` | `64` | Worker threads per child process. |
| `MaxRequestWorkers` | `1024` | 16 active children × 64 threads. |
| `StartServers` | `3` | 192 worker threads ready immediately on start and reload. |
| `MinSpareThreads` | `128` | Two children at rest. |
| `MaxSpareThreads` | `384` | Six idle children at most. |
| `AsyncRequestWorkerFactor` | `2` | Async connection headroom per idle worker. |
| `MaxConnectionsPerChild` | `0` | Children are not recycled on a request count. |

To raise concurrency on a busy host, put an `<IfModule mpm_event_module>`
drop-in in `/etc/elpan/httpd/default.conf.d/` (or `<group UUID>.conf.d/`
for one group) and reload the instance (`systemctl reload
elpan-httpd@<group UUID>`). Keep `ServerLimit` at least 2–3×
`MaxRequestWorkers / ThreadsPerChild` so draining children after a reload
cannot fill the scoreboard (`AH03490`), and keep `ServerLimit ×
(ThreadsPerChild + 3)` below the unit's `TasksMax=8192` (or raise
`TasksMax=` in a systemd drop-in alongside it). Note that changing
`ServerLimit` or `ThreadLimit` requires a restart rather than a reload.

Keep `MaxRequestWorkers` well above 512. While the panel is not running, up
to 512 requests for it wait, each with one worker, and the rest of the workers
serve the websites. To lower `MaxRequestWorkers` on a small server, lower
`Backlog=` in a drop-in for `elpan-panel.socket` with it.

## Mail drop-ins

The two mail servers, elpan-mail-in and elpan-mail-out, run Postfix 3.11
from Elpan's repository. Write a drop-in for that version. Two settings
don't belong in a drop-in; remove them where they are:

- **`compatibility_level`.** Elpan sets it to 3.11 in both. A lower value
  changes nothing the mail servers do, and makes Postfix log
  `Postfix is using backwards-compatible default settings` at every start
  and reload.
- **`smtpd_tls_cert_file` and `smtpd_tls_key_file`** in mail-in. They are
  ignored: the certificates the panel installs are in
  `smtpd_tls_chain_files`, which takes their place, and the mail log warns
  `Both smtpd_tls_chain_files and one or more of the legacy … are
  non-empty` for as long as the lines are there.

### Defaults to know

| Parameter | Postfix's default | What Elpan sets | What it means for a drop-in |
| --- | --- | --- | --- |
| `smtpd_forbid_bare_newline` | `normalize` | `normalize` in mail-in; the default in mail-out. | Only `<CR><LF>.<CR><LF>` ends a message. A line ending in a bare `<LF>` is still accepted. Clients in the listener's `mynetworks` are exempt (`smtpd_forbid_bare_newline_exclusions`, default `$mynetworks`); on port 25 that is nobody. To exempt a device that can't end a message properly, add its address and keep `$mynetworks`: `smtpd_forbid_bare_newline_exclusions = $mynetworks, 192.0.2.10`. |
| `smtpd_forbid_unauth_pipelining` | `yes` | `yes` in mail-in; the default in mail-out. | A client that sends commands without waiting for the replies is disconnected with `554 5.5.0 Error: SMTP protocol synchronization`. A script of yours that pipes a whole SMTP dialogue into the server has to wait for each reply. |
| `requiretls_enable` | `yes` | `no` in both. | Leave it off. REQUIRETLS promises a sender that every hop to the mailbox is TLS to a verified server, and the server's own hops (forwarders, groups, relays, mailing lists) don't carry the request on. |
| `milter_default_action` | `shutdown` | `tempfail` in both, and `shutdown` on mail-in's port 25 service. | While the spam filter restarts, port 25 ends the session with `421` and the sender reconnects. A value in a mail-in drop-in doesn't reach port 25, whose service has its own. |
| `tls_eecdh_auto_curves` | `?X25519MLKEM768:DEFAULT` | Nothing, except on mail-in's port 25: `$elpan_smtpd_tls_eecdh_auto_curves` (`X25519MLKEM768/secp384r1/X25519`). | Outgoing connections offer the post-quantum hybrid X25519MLKEM768. A drop-in that sets a list of its own keeps that list, without the hybrid; remove the line to take the default. In mail-in the parameter doesn't reach port 25: to change port 25's list, set `elpan_smtpd_tls_eecdh_auto_curves`. There, the `/` between them puts each in a preference group of its own, which makes port 25 ask a sender that sent only an X25519 key for the hybrid, or for P-384; write it with no space around it, or Postfix drops it and port 25 takes the X25519 key instead. |
| `tls_ffdhe_auto_groups` | empty | Nothing, except on mail-in's port 25: `$elpan_smtpd_tls_ffdhe_auto_groups` (`ffdhe2048 ffdhe3072`). | The finite-field groups come through `DEFAULT` in the list above. With a curve list of your own, TLS 1.3 has none unless you name them here. Port 25 has these two; to change them, set `elpan_smtpd_tls_ffdhe_auto_groups`. |
| `smtp_tls_enforce_sts_mx_patterns` | `yes` | Nothing. | Outgoing mail connects only to the MX hosts a destination's MTA-STS policy names ([MTA-STS on outgoing mail](../mail/outbound-mta-sts.md)). |
| `smtp_log_tls_feature_status` | `yes` | Nothing. | Each delivery line in the mail log has `tls=<status>` between `delays=` and `dsn=`: a log parser of yours must allow for it. Leave it on; the [Email Traffic Log](../mail/email-traffic-log.md) takes the encryption of each delivery attempt from it. |

### Deprecated names

These still work, with a warning that names the replacement. `postconf`
prints the warnings for an instance's assembled configuration, and nothing
when there are none:

```
postconf -c /var/lib/elpan/mail-in/config -n > /dev/null
postconf -c /var/lib/elpan/mail-out/config -n > /dev/null
```

| In a drop-in | Write instead |
| --- | --- |
| `smtp_use_tls`, `smtp_enforce_tls`, `smtp_tls_enforce_peername` | `smtp_tls_security_level` (`may`, `encrypt`, `verify` or `secure`) |
| `smtpd_use_tls`, `smtpd_enforce_tls` | `smtpd_tls_security_level` |
| `smtp_tls_per_site` | `smtp_tls_policy_maps`; the table's format differs too |
| `disable_dns_lookups` | `smtp_dns_support_level` |
| `smtpd_tls_dh1024_param_file`, `smtpd_tls_eecdh_grade`, `smtp_cname_overrides_servername` | Nothing: remove the line |
| `fallback_relay` | `smtp_fallback_relay` |
| `virtual_maps` | `virtual_alias_maps` |
| `smtp_per_record_deadline`, `smtpd_per_record_deadline`, `lmtp_per_record_deadline` | `smtp_per_request_deadline`, `smtpd_per_request_deadline`, `lmtp_per_request_deadline` |
| `smtpd_client_connection_limit_exceptions` | `smtpd_client_event_limit_exceptions` |
| `authorized_verp_clients` | `smtpd_authorized_verp_clients` |

The `lmtp_` forms of the TLS names are deprecated the same way. The
restriction `permit_mx_backup` warns in the mail log, not in `postconf`;
use `relay_domains`. Three restrictions of older Postfix versions don't
exist in 3.11: a list that names `check_relay_domains`, `reject_maps_rbl` or
`permit_naked_ip_address` answers `451 4.3.5 Server configuration error`, and the mail log names the
replacement.

### TLS protocol lists

Elpan sets none of `smtp_tls_protocols`, `smtp_tls_mandatory_protocols`,
`smtpd_tls_protocols` and `smtpd_tls_mandatory_protocols`. In a drop-in
that does, write a bound with no space after the operator:

```
smtp_tls_protocols = >=TLSv1.2
```

A `>=` or `<=` with nothing after it is an error, which
`postconf` doesn't report: the receiving side then offers no TLS and the
sending side abandons the TLS session, each with `Invalid TLS protocol
list` in the mail log.

## The transformers' commands

As root, each transformer has its own commands. It is not on `PATH`:

```
/usr/lib/elpan/nginx/elpan-nginx-confgen diff
/usr/lib/elpan/nginx/elpan-nginx-confgen run --force
```

| Command | What it does |
| --- | --- |
| `run` | What the units run. |
| `run --force` | A run even when nothing it reads changed: everything is rendered, checked and installed again, and the daemon reloaded for what that changed. |
| `diff` | What a run would change, without changing anything: each file `missing`, `extra`, or differing in `content` (the lines, never a secret's) or `mode`, and the objects a run would refuse. Exits 0 when nothing would change, 1 when something would, 2 when it cannot render (waiting for the panel included). |
| `check` | Renders every object and prints the refused ones and a summary. Exits 0 when nothing is refused, 1 otherwise. |
| `render <kind> <key>` | What one object renders to, secrets left out. |
| `paths` | The directories it writes, its state directory, the files it reads besides the intent, and the drop-ins its validator reads. |

`diff` and `check` run no validator: a broken drop-in is no difference,
and `diff` exiting 0 says that what is installed is what the panel wrote,
not that the daemon accepts it.

`run --force` is rarely needed: a transformer runs on every change of what
it reads, puts back what was edited by hand, and retries a failure every
minute ([What retries by itself](server-configuration.md#what-retries-by-itself)).

## The man pages

Every transformer has its manual page, `elpan-<svc>-confgen(8)`, such as
`man elpan-nginx-confgen`: the kinds it reads, the files it writes and
their modes, its validator, how it acts on the daemon, its units, its
report and its retries. A daemon's own page, such as `elpan-nginx(8)`,
says what the panel configures in it under **CONFIGURATION FROM THE
PANEL**.

---
title: Which scripts websites run
description: Why the web server refuses a PHP script the website wrote and a CGI program it wrote or could have written, where each refusal shows, the .htaccess rules for files the website could have written (lines left out, AH10815), the CGI programs setting, and what changes for existing accounts on upgrade.
sidebar:
  order: 4
---

A website runs as the account's `-www` user, and anything that user can
write might have been written by an attacker who got in through an upload.
The server refuses a script for these reasons:

| Reason | The script | Refused for |
| --- | --- | --- |
| `owner` | Belongs to the `-www` user: the website wrote it. | PHP and CGI |
| `folder` | Is in a folder the `-www` user can write, by its mode or an ACL entry. | CGI |
| `file` | Can be changed by the `-www` user, e.g. an owner's file at mode 0666. | CGI |

A refused PHP script answers **200** with the text `Security policy
disallows executing scripts uploaded by another script.`, and so does one
whose owner can't be resolved. A refused CGI program answers **500
Internal Server Error**. Only the script the request names is checked: a file it
includes still loads.

A PHP script the account owner owns runs wherever it is, even in a folder
the website can write, or when the website can change it. The website could
have planted or changed such a script. The holder's side, what to set and what to do about a refused
script, is in the account docs:
[Which scripts the web server runs](docset:account/web-hosting/user-security-model#which-scripts-the-web-server-runs).

## Where refusals are logged

| What | Where |
| --- | --- |
| A refused PHP script | Not logged as a refusal: the website's access log has the request, with status 200. |
| An `.htaccess` line left out | The website's error log, `/home/<account>/log/error_log+<website>`: `AH10815` (below), at most once a minute per httpd process for each file and line. |
| A PHP version the server does not have | The same log: `mod_php_fpm: handler php74 is not installed here; … does not run`. |
| A refused CGI program | `journalctl -t suexec`: `program owner … is neither the account owner …`, `directory is writable by the target user`, `file is writable by the target user`. |
| A web permission change | `journalctl -t chwperm`, one line per change, from the panel too. |

## `.htaccess` files the website could have written

An `.htaccess` is read as usual only when the account owner or root owns
it and the `-www` user can write neither the file nor its folder. Any other
`.htaccess` is read with limits. It keeps access rules, authentication,
method limits, rewrites and redirects, headers, content types and index
settings, and it may switch options off. It may not:

- name a PHP, CGI, FastCGI, server-side include or Lua handler or type in
  `AddHandler`, `AddType`, `SetHandler` or `ForceType`, nor set one with an
  expression, with one exception: `AddHandler php<VER> .php` (and `AddType`
  of the same handler) still picks the PHP version for `.php`, which runs
  PHP anyway; its other extensions are left out;
- add the `INCLUDES` output filter;
- use `Action`, `Script`, any `Fcgid*` or `FastCgi*` directive, or the
  other directives of the `Options` class (`XBitHack`, `Filter*`);
- use a `RewriteRule` flag `[H=…]` or `[T=…]` naming such a handler or
  computed per request;
- switch an option on.

The server leaves such a line out, logs it, and reads the rest of the
file: a planted `AddHandler php85 .jpg` runs nothing and the site keeps
working. A `RewriteRule` loses only the offending flag, so its
`RewriteCond`s still belong to it. The site's error log names the file,
the line, what was left out and why the file was read with limits:

```
AH10815: /home/tambora/home/public/example.com/uploads/.htaccess line 2: AddHandler php85 for .jpg ignored: it would run a program (the website could have written this .htaccess, so it may neither run a program nor switch an option on: the website can write its folder)
```

A proxy (`[P]`, a `proxy:` handler) is refused for every request from
any `.htaccess`, trusted or not, with 403. An unknown directive, or one
the `AllowOverride` list does not allow at all, still gives 500 as in any
Apache.

:::note[Options, for every .htaccess]
Any `.htaccess` may switch options off, so `Options -Indexes -ExecCGI
-Includes` passes everywhere. A trusted one may switch on `Indexes`,
`MultiViews`, `FollowSymLinks` and `SymLinksIfOwnerMatch`, and `ExecCGI` on
a website with **CGI Programs** on. Anything else is left out and logged,
and the rest of the line applies: `Options All -Indexes` keeps the allowed
part of `All` and switches `Indexes` off. An option left out keeps the
value the folder inherits, so the `FollowSymLinks` rewrites need stays on.
:::

`AddHandler php74 .php` on a server without PHP 7.4 answers 503 with a page
that says the PHP version is missing, logged as above. Add the version with
the [older PHP versions](../installation/optional-features.md#older-php-versions),
or have the account holder name another. A handler name of another panel
(cPanel's `application/x-httpd-ea-php74` in a trusted file) runs the default
PHP version. The script's source is never sent.

`.ht*` files and `.user.ini` are never served: a request for one gets 403.
`man elpan-httpd` has these rules with the rest of the web server's
configuration.

A PHP handler is recognised by its name (`php*`, `application/x-*php*`),
which covers every handler Elpan installs and those cPanel and other panels
write. Only the last extension of a file name selects one, so
`photo.php.jpg` is served as an image.

## CGI programs

CGI is a website setting, **CGI Programs**, off by default. Off, a `.cgi`
or `.fcgi` file answers 403; on, the website runs them, and `index.cgi`
can be its index page. A program is refused for the `owner`, `folder` and
`file` reasons, and also when the account owner doesn't own it. It then
answers 500, not 403.

The holder sets it on the website's settings
([**CGI Programs**](docset:account/domains-and-services/services#cgi-programs));
you can change it by [acting in the account](../accounts/acting-in-an-account.md).

The upgrade that brings the setting turns it on for each website whose
document root, or a folder mounted into it, holds a `.cgi`, `.fcgi`, `.pl`
or `.py` file the account owns and can execute, and leaves every other
website off. Its deploy task, `20261208120000_keep_cgi_on_where_it_is_used`,
names each website it turned on, and the ones it could not read, in
`journalctl -u elpan-panel-upgrade.service`.

## Upgrading a server

The upgrade that brings these rules changes, for every account:

| What | Before | After |
| --- | --- | --- |
| CGI | On for every website | Off, except on websites that use it |
| A CGI program in a folder the website can write, or one it can change | Runs | Refused (`folder`, `file`) |
| An `.htaccess` the website could have written | Read as any other | Read with limits; a forbidden line is left out and logged |
| `Options All`, `Options +ExecCGI` | Allowed | The options the site does not allow are left out and logged (`+ExecCGI` passes on a website with CGI on) |

PHP is unchanged: a script the website wrote was refused before and still
is, and the owner's scripts run wherever they are. What can break is a CGI
program the website could have written or changed, and a site that relied
on an `.htaccess` line the server now leaves out. Find them before you
upgrade:

1. List each account's CGI programs that the website can change, or whose
   folder it can write, as the account's `-www` user:

   ```
   runuser -u tambora-www -- find /home/tambora/home -type f \
     \( -name '*.cgi' -o -name '*.fcgi' -o -name '*.pl' -o -name '*.py' \) \
     \( -writable -o -execdir test -w . \; \) -print 2>/dev/null
   ```

   Set each folder or program back to **Read, Execute**, or move the
   program out.
2. Upgrade the server as usual ([Updates](../operations/updates.md)).
3. Look for the `.htaccess` lines the server leaves out, which it logs as
   the websites get requests: `grep AH10815 /home/*/log/error_log+*`.
   Nothing fails for them, but a site that relied on one (a PHP handler for
   `.html`, CGI through `Options +ExecCGI` in a folder the website can
   write) behaves differently.

---
title: Emergency sign-in on the host
description: elpanctl server login, the sign-in token that root on the server makes for any admin user, and elpan-maint server login for when the panel is down. When to use it, what it skips, what it leaves in the auth log, and the other host commands that get a locked-out admin user back in.
sidebar:
  order: 4
---

There is nobody above an admin user to ask for help, so the admin app's
last resort is the server itself: whoever has a root shell on it can sign
in as any admin user with a token from `elpanctl server login`, without that
admin user's password, second step or allowed addresses. Root on the host
can do anything in the panel.

```
elpanctl server login <username>
elpanctl server login
```

The command works on the server only: it goes through the panel's own
socket, which only root on the server can reach, and an
[API key](../integrations/api-keys.md) can't call it from another machine.
It prints the sign-in page's URL and a token. Open the page,
select **Server Token**, paste the token and select **Sign In With
Token**. The token works once and expires after five minutes. Without a
username, the token is for the admin user `root`, who is created when
missing; any other name must already exist. The username can also be the
admin user's id.

When the panel's web process is down, elpanctl gets no answer. `elpan-maint
server login [<username>]` makes the same token without it, straight from
the panel's database ([elpan-maint](../getting-started/elpan-maint.md)).

## When to use it

- **A fresh server.** It has no admin user, and the sign-in page offers
  only the token form, with a sentence naming the command. A bare
  `server login` signs you in as `root`; from there, create the admin users
  you want on **Admin Users**. See
  [The admin app](../getting-started/the-admin-app.md).
- **An admin user locked out.** They lost their password and their
  passkeys, their authenticator app and backup codes are gone, or their
  own allowed addresses shut them out (see
  [Allowed addresses](allowed-addresses.md)). The token signs them in;
  they set new credentials on **Password & Security**.
- **A passwordless admin user without a passkey.** The passwordless page
  names exactly this way back.
- **An admin user created before the admin app was set up.** There was
  no page to claim a setup link on, so `server admin-user create` said to
  use `server login` once the panel is up.

For the common cases, ask another admin user first: they can
reset the credentials on **Admin Users** and hand out a new setup link,
without a root shell. See
[Reset an admin user's credentials](admin-users.md#reset-an-admin-users-credentials).

## What the token skips, and what it doesn't

A token sign-in is a sign-in as that admin user, with everything that
follows from it. It skips:

- the password and the second step;
- the admin user's allowed addresses.

It does not skip the record. The sign-in is a **Signed in** row of the
[Auth Log](auth-log.md) with the method *token*, and a refused token (used
twice, expired, or forged) is a **Sign-in failed** row. The admin user's
**Password & Security** page then shows a note that no second step was
asked, and why; its **Server Token** row says the same at all times. A
token sign-in is not announced to the admin user's devices; a password or
passkey sign-in is.

Making the token is recorded too, on the admin user it signs in as:
`elpanctl server login` as **Sign-in token issued on the server**, naming
`root`, and the server API's form of the same token, for a server API key,
as **Sign-in token issued**, naming the key (see
[API Keys](../integrations/api-keys.md)). `elpan-maint server login` leaves
no row: it doesn't go through the panel.

The token also works when the admin app asks you to confirm your
identity (see
[Confirm your identity](second-step-and-passkeys.md#confirm-your-identity)):
the confirmation page offers **Use a server token**, and the token form
there names the command.

:::caution[Not for automation]
A token is one sign-in for a person. A system that calls the server
regularly uses a server API key, which authenticates as its owner on
`/api/v1`; see [API Keys](../integrations/api-keys.md).
:::

## The other host commands

The rest of the emergency way in is the `server admin-user` family, which needs
no token: `server admin-user set-password` gives a locked-out admin user a
password, `server admin-user reset-credentials` removes every credential
and prints a new setup link, `server admin-user set-allowed-ips --clear`
lets them sign in from anywhere again, and `server admin-user delete`
deletes them with none of the screen's refusals. Each takes a username or
an id; what each does is on [Admin Users](admin-users.md).

## What the sign-in page tells a locked-out admin user

**Can't sign in?** under the sign-in form is the admin user's own
checklist: sign in with a passkey if they have one and change the
password; use a backup code in place of the authenticator app; or ask
another admin user to reset their credentials on **Admin Users**. It
names no host command. A fresh server without an admin user is the one
exception: there the sign-in page itself says to run `elpanctl server login`.

:::tip[Who has root has the admin app]
Every protection of an admin user's sign-in ends at the root shell. Guard
access to the host as you would guard every admin user at once, and make a
root shell the rare path: an admin user with a second passkey and a set of
backup codes kept outside the panel never needs it.
:::

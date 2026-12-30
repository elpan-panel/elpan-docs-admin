---
title: Auth Log
description: The one list of every sign-in, failed sign-in and credential change on the server, for domain users, accounts and admin users. Its filters, what a row holds, what is not recorded, who else sees which rows, and how long rows are kept.
sidebar:
  order: 5
---

**Auth Log**, in the **Accounts** menu, reads the whole authentication log
of the server: domain users, accounts, provider staff users and admin
users in one list, newest first. Everybody else sees only their own rows;
the admin user is the one person entitled to all of them.

## Filters

| Filter | Matches |
| --- | --- |
| **IP Address** | One exact address, IPv4 or IPv6; not a range. A value that isn't an address lists nothing and says why. |
| **Username** | The username as typed on a failed sign-in, or the name of the user a row is about: a domain user's address, an account's or an admin user's username. |
| **Who** | **Domain users**, **Accounts**, **Provider users** or **Admin users**; **Everyone** by default. |
| **Event** | One event type, e.g. **Sign-in failed**; **All** by default. |
| **From** / **To** | A time range. |

The filters combine. **Clear** drops them all.

## A row

| Column | Holds |
| --- | --- |
| **Who** | The kind of user (**Domain user**, **Account**, **Provider staff user**, **Admin user**) and their name. An account links to its page; a domain user shows the account it belongs to. A failed sign-in that matched nobody shows the username as typed. |
| **Time** | When, and how long ago. |
| **Event** | What happened; see [The events](#the-events). |
| **By** | Who caused it: the user themselves, an **Account owner** acting on a domain user, an **Administrator**, or the **System**. **Impersonated** marks a session an admin user opened in an account; see [Act in an account](../accounts/acting-in-an-account.md). |
| **Client** | The browser or program, from its user agent. |
| **Location** | The address and its country. The filter icon beside the address lists every row from it, from every kind of user. |

Locations are estimated from network addresses.

## Failed sign-ins

A failed sign-in is recorded for every kind of user, as **Sign-in
failed**, with:

- the username as typed;
- the stage: the first step, or the second step after a *right* password;
- the method or second factor tried: a password, a passkey or a token at
  the first step; the authenticator app's code, a backup code, a trusted
  device, a device approval or a passkey at the second;
- for an admin user, the reason when the credential was right but the
  address wasn't allowed (see [Allowed addresses](allowed-addresses.md)).

A username that matched nobody is still a row, in nobody's own log, so this
screen is the one place it shows. The sign-in forms are throttled and
behind [browser verification](../websites/browser-verification.md#the-panels-sign-in-pages),
which bounds the noise an attacker can make here.

:::note[What is not recorded]
A request with a bad CSRF token, a throttled attempt, one that browser
verification stopped at the edge, a sign-in to a disabled user, a passkey
the server doesn't know, and a failed "confirm your identity" check leave
no row. None of them got as far as a
credential being checked against a user.
:::

## The events

The **Event** filter lists every type. The ones about how people sign in:

| Event | Recorded when |
| --- | --- |
| **Signed in**, **Signed out** | A sign-in, with its method, and a sign-out. |
| **Sign-in failed** | See above. |
| **Sign-in denied** | A sign-in with the right password was refused on one of the user's devices. |
| **Identity confirmed** | A signed-in user proved themselves again, before a sensitive change or for an application that asked for a stronger sign-in. |
| **Password changed**, **Password removed** | A new password, or going passwordless. |
| **Password found in a list of leaked passwords** | The password a user signed in with is on a public list of leaked passwords. One row per password. |
| **Passkey added**, **Passkey removed** | A passkey registered or deleted. |
| **Authenticator app set up**, **Authenticator app removed**, **Backup codes regenerated**, **Trusted devices revoked** | The second step and what stands in for it. |
| **Device added**, **Device removed**, **Device approvals turned on**, **Device approvals turned off** | Web Push devices. |
| **Setup link generated**, **Setup link used** | A setup link, for an account or an admin user. |
| **Sign-in reset** | Every credential of an admin user removed at once, on **Admin Users** or with `server admin-user reset-credentials`. An account's or a domain user's reset takes the password only, and is recorded as **Password removed** and **Setup link generated**. |
| **Session revoked** | One OpenID Connect session of a domain user revoked on request. Sessions that end as the side effect of another change have no row of their own. |
| **User created**, **Admin user deleted** | The first row of every user's log; an admin user deleted, recorded on the admin user who deleted. |
| **Allowed addresses changed** | An admin user's allowed addresses replaced. |
| **Sign-in token issued** | A server API key made a sign-in token for an admin user. A token made on the host leaves no row; see [Emergency sign-in on the host](break-glass.md). |
| **Locked down** | A domain user was locked down; the row names the measures applied. Kept past the retention period. |
| **Sign-in help requested**, **Sign-in help request closed** | An account or a domain user asked for help; see [Sign-in Help Requests](../accounts/sign-in-help-requests.md). |

The log also holds a few rows that are about a user but not about signing
in: app passwords, OAuth application access, a webhook secret revealed, the
outgoing-mail quarantine of a mailbox, and an account holder's
[domain moves](../accounts/domain-moves.md#what-you-see) (**Domain transfer
authorized**, **Transfer access opened**, **Transfer credentials**).

## Who sees which rows

| Who | Sees | Where |
| --- | --- | --- |
| An admin user | Every row on the server. | **Auth Log** |
| An admin user | Their own rows, failed sign-ins on their username included. | **Your Activity** on **Password & Security** |
| An account holder | The account's rows. | [Account Activity](docset:account/password-and-security/account-activity) in the account panel, and the account API |
| A domain user | Their own rows. | The sign-in portal's activity page |
| A hosting provider's staff | The provider's rows: its staff users' sign-ins and credential changes, and what it did as its accounts. | **Activity** on the provider panel |

Admin users' rows never leave the admin app: no API, and no account sees
them.

## Retention

Rows are kept 90 days, and a daily task of the panel's worker deletes the
older ones. Two things outlive that:

- **Locked down** rows, which the domain user's page reads as history,
  are kept for the life of the user.
- Every row is also written to syslog when it is recorded. That copy lives
  as long as the host's log rotation keeps it, and is the record to ship
  to a central log server.

Separately from the log, each passkey, each app password and each domain
user's password remembers its last use, which the **Last used** columns
show. The time stays; the address is forgotten after 180 days, by another
daily task or by hand:

```
elpanctl housekeeping purge credential-use
elpanctl housekeeping purge credential-use --before="-30 days"
```

See [Housekeeping](../operations/housekeeping.md) for the other timers.

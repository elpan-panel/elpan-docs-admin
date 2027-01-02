---
title: After the installation
description: "What to do on a new Elpan server before it hosts anyone: the first admin user, DNS for the server hostname, the address for the server's own mail, a backup location, the AI model and who gets the AI assistant, SSH hardening, and the first account."
sidebar:
  order: 2.5
---

From a server that runs to one that is ready for its first account. Nothing
is backed up, and no AI feature answers anyone, until you set them up here.

## Sign in to the admin app

A new server has no admin user. As root, get a token for the login page,
then make an admin user for each person who administers the server:

```
elpanctl server login
elpanctl server admin-user create <username>
```

[The admin app](../getting-started/the-admin-app.md) has the details. If its
hostname doesn't resolve yet, put it in your own computer's hosts file with
the address of the shared IP address group. The browser then warns about a
temporary certificate.

## DNS and mail

1. Delegate the server hostname to the server ([DNS for the server
   hostname](before-you-install.md#dns-for-the-server-hostname)). The
   panels' names and certificates wait for it. On a server without
   `elpan-dns`, as on the tiny profile, [publish its records at your DNS
   provider](../dns-and-addresses/server-without-dns.md#the-zone-of-the-server-hostname)
   instead.
2. Set reverse DNS and the address mail leaves from ([Get mail
   delivered](../mail/get-mail-delivered.md)).
3. Say who gets the server's own mail, if you didn't give the installer an
   address:

   ```
   elpanctl server edit --admin-email=<address>
   ```

:::caution[Without an admin email, nobody reads the server's own mail]
Mail to root, Postfix alarms and copies of abuse reports accumulate unread
on the server. See [System mail](../mail/system-mail.md).
:::

## Backups

Backups go to a bucket in S3-compatible object storage, and start once the
server has an active backup location. The [quick
start](../backups/quick-start.md) has these steps in full.

1. Create the bucket, with versioning turned on, and a key for the server
   that can't delete ([The bucket and its
   key](../backups/locations.md#the-bucket-and-its-key)).
2. Add the location in **Server → Backups → Add Backup Location**, with
   **Rustic** as the engine and **Set as active backup location** on. Its page
   then says whether the backups there [resist
   ransomware](../backups/ransomware-resistance.md#what-the-server-checks). Or:

   ```
   elpanctl backup location create rustic <description> \
     --param uri=https://<endpoint>/<bucket>/<path> \
     --param accessKeyId=<access-key-id> \
     --param accessKeySecret=- \
     --set-active
   ```

3. Save the encryption password and the [recovery
   kit](../backups/locations.md#the-encryption-password-and-the-recovery-kit)
   somewhere other than the server. Without the password, nobody can read
   the backups once the server is lost.
4. Set up the [maintenance
   host](../backups/retention-and-pruning.md#the-maintenance-host), another
   machine that removes expired snapshots. Until it runs, the bucket only
   grows.

Every account, database and mailbox you add later is backed up by itself.
[What is backed up](../backups/what-is-backed-up.md) has the intervals, and
[The backup schedule](../backups/schedule.md) says how to change them.

## AI assistant

The AI assistant and AI Site Builder need a model, which you pay for at its
provider. Skip this if you don't want AI on the server: without a model,
accounts see neither.

1. Choose the model in **Accounts → AI Models**, or give a provider and your
   key there. The second command asks each model for a short answer:

   ```
   elpanctl server ai edit --mode=direct --provider=anthropic --api-key
   elpanctl server ai test
   ```

   [AI models](../ai-features/ai-models.md) has the other providers, models
   on your own hardware, and one proxy for many servers.
2. Set a monthly spend limit on the key, at the provider. No setting on the
   server caps what all the accounts spend together.
3. Give accounts an [AI cost
   budget](../ai-features/ai-assistant.md#the-budget), best in their [hosting
   plan](../accounts/hosting-plans.md). An account without one doesn't have
   the assistant.
4. For an assistant of your own in the admin app, turn on **AI Assistant for
   administrators and hosting providers** on the same page, and set
   **Administrators' AI budget**: it has no limit until you do ([The
   administrators' assistant](../ai-features/admin-assistant.md)).

A server on the tiny profile comes without the agent. Install
`elpan-ai-agent` first ([Optional features](optional-features.md)).

## SSH

To accept keys only and leave port 22, run `elpan-ssh-harden` now, before
account holders have an SSH port and passwords to change ([SSH
hardening](optional-features.md#ssh-hardening)).

## The first account

Add the [optional features](optional-features.md) you left out of the
install, such as virus scanning or a database engine. Then [create an
account](../getting-started/create-an-account.md), or link a [billing
system](docset:fleet/billing-systems) that does.

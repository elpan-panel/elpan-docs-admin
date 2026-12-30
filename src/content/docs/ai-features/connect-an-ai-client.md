---
title: Connect an AI client
description: "The server's MCP server: Claude Code or another MCP client driving the server through sudo elpanctl mcp on the server or, by default, https://admin.<host>/mcp with a server API key. Which to choose, read-only and read-write keys, confirmations, tasks, download links, narrowing the tools with ns, and what the record shows."
sidebar:
  order: 5
---

The server's operator commands are also tools for an AI client that speaks
the Model Context Protocol (MCP), such as Claude Code: one tool for each
`elpanctl` command, named with `_` for the spaces (`account list` is
`account_list`), taking the command's arguments and options as its fields.
The model can then read the server's state and, if you let it, change it,
under the same checks as the admin app and `elpanctl`.

This is the server's MCP server, for you. Account holders have their own,
which works inside one account
([MCP server](docset:account/ai/mcp-server) in the account
docs), and the [AI assistant](ai-assistant.md) in the account
panel is a third thing again.

The **MCP Server** card on **Integrations** in the admin app has the setup
for each client it knows, ready to copy: a command, a config file, an
install button, or the steps to take in the client. The examples on this
page are for a server named `srv1.kerinci-data.test`, with the admin app
at its default hostname, `admin.srv1.kerinci-data.test`.

## Two ways in

| | On the server, as root | Remotely, with a key |
| --- | --- | --- |
| Where the client runs | On the server. | Anywhere that reaches the admin host. |
| Credential | None to make or store: root. | A server API key ([API Keys](../integrations/api-keys.md)). |
| What the model may do | Everything `elpanctl` does as root, including the commands that act on the host itself. | What the key's scope allows, read-only or read and write. |

Choose the key unless the work needs root's host commands. A key can be
read-only, can expire, and can be revoked from the admin app without
touching the machine the client runs on. On the card, **Remote** is the
key and **On this server** is root.

### On the server

```bash
claude mcp add -s user srv1_kerinci_data_test -- sudo elpanctl mcp
```

`elpanctl mcp` is the MCP server on standard input and output: the client
starts it and talks to it, and it passes each message to the panel over
the same socket as every other `elpanctl` command. A client configured
with a JSON file takes the same command, in the shape most clients use:

```json
{
  "mcpServers": {
    "srv1_kerinci_data_test": {
      "command": "sudo",
      "args": ["elpanctl", "mcp"]
    }
  }
}
```

:::caution[sudo must not ask for a password]
The client starts `sudo elpanctl mcp` itself, with nobody at a terminal to
answer a password prompt, so a prompt makes the server fail to start. Run
the client as root, or give its user a sudoers rule for
`/usr/sbin/elpanctl mcp` with `NOPASSWD`. Either way, whoever uses that
client drives the whole server as root.
:::

### Remotely

```bash
claude mcp add -t http -s user -H 'Authorization: Bearer <key>' \
  srv1_kerinci_data_test https://admin.srv1.kerinci-data.test/mcp
```

The key is a server API key, `espat_…`. Make one for the client alone, so
you can revoke it without disturbing anything else:

```bash
elpanctl server api-key create <admin-user> <name> --expires-at='+30 days'
```

or **Create API Key** on **Integrations › API Keys**. In a JSON file the
same connection is usually:

```json
{
  "mcpServers": {
    "srv1_kerinci_data_test": {
      "type": "http",
      "url": "https://admin.srv1.kerinci-data.test/mcp",
      "headers": { "Authorization": "Bearer <key>" }
    }
  }
}
```

Field names vary between clients; the URL and the header are what matter.
A key is not held to its admin user's
[allowed addresses](../admin-access/allowed-addresses.md), here as on the
server API.

### claude.ai and other web clients

A web client connects from its provider's servers, not from your machine,
so it can use the admin host only when that is reachable from the internet
on port 443. claude.ai takes the key as a request header on a custom
connector, and the connector is then in Claude Desktop and the Claude
mobile apps too. The key is stored in that Claude account and sent
from Anthropic's servers: give the connector a key of its own, read-only
unless it needs to write.

ChatGPT signs in only with OAuth, and the admin host takes a key, not an
OAuth sign-in, so ChatGPT can't connect; the card leaves it out.

:::note[A client that only signs in with OAuth]
A client that starts a local process can instead run `elpanctl mcp` with a
[profile](../getting-started/elpanctl.md#from-another-machine) on your own
machine: `elpanctl --profile=/home/admin/server.json mcp`. Give the
profile's full path, as the client may start the command in any directory.
:::

## The server name

Every client asks for a name for the server, and the AI sees that name in
every tool it calls: in Claude Code, `account list` is
`mcp__srv1_kerinci_data_test__account_list`. A name that says which server the
tools act on lets the AI tell two servers apart when the client is
connected to both, so the card recommends the server's hostname, whole.

Each client has its own rules for the name, so the card changes it to fit
the client you pick, and every command and file it shows uses that form. The
Claude clients, Cursor, GitHub Copilot CLI and OpenCode take no period:
`srv1.kerinci-data.test` becomes `srv1_kerinci_data_test`. Gemini CLI,
Antigravity and Codex keep it. Cursor, Gemini CLI and Antigravity also limit
the server name and the tool name together, which leaves about 22 to 24
characters for the name, so a longer hostname is cut there. You can type
another name, e.g. a short one of your own for a fleet; **Reset** brings the
hostname back.

## Read-only and read-write keys

A key with **All (read-only)** sees only the tools that read: the model
can look at accounts, services, DNS, certificates, tasks and logs, and
change nothing. A write tool called by name anyway is refused. A key with
**All (read and write)** sees every tool. Start with a read-only key, and
make a read-write one when you have a job for it.

Whatever the key or the way in, the commands that make a credential or
sign in are never tools: `server api-key create`, `server login`,
`server admin-user create` and `server admin-user set-password`. A model
cannot give itself a wider or longer-lived credential than the one it was
given.

:::caution[What the tools return goes to the model]
Every tool result is sent to the model the client uses, and so to its
provider: account names, domains, addresses, log lines. So is every
argument the model passes, a password for a new mailbox included; where a
command can generate the password itself, the tool's description tells
the model to leave it out.
:::

## Confirmations

A command that asks for confirmation in `elpanctl` (terminating an
account, removing a database) runs as a tool only when the model passes
`"confirmed": true`. Without it, the tool answers that it was not run and
tells the model to ask you first. The panel also marks each tool as
read-only or destructive, for the clients that show it.

That makes the client's own approval prompt the place where you stay in
control: the call with `"confirmed": true` is the one that acts. Let the
client run read tools without asking if you like, but keep its approval
prompt on the write tools, above all on a read-write key or the root way
in.

## Long jobs

A command that `elpanctl` follows as a task ([Long
jobs](../getting-started/elpanctl.md#long-jobs)) comes back at once with
the task, and the model follows it with `task_show` until it has
succeeded, failed or been cancelled. The job runs in the panel's workers
whatever the client does: closing the client does not stop it, and
`elpanctl task show <id>` picks it up from a shell.

## Downloads

`database dump` and `backup asset tar` answer a link instead of the file, by
default `https://admin.<server hostname>/mcp/downloads/…`, for one fetch,
within five minutes, with no credential. The model fetches it with any HTTP
client, e.g. `curl`. A second fetch, a late one, or one after its key was
revoked is refused; the model asks the tool again for a new link.

The link is always on the admin host, also when the client came in
through `sudo elpanctl mcp`, so the machine that fetches it must reach the
admin host.

:::caution[The link is a credential for five minutes]
Anyone who has the link before it is used can fetch the file. It is in the
client's transcript; keep that transcript as private as the dump.
:::

## Fewer tools

A client gets one tool per command, which is a long list. Some clients
take only a limited number of tools, or answer slowly with all of them.
Narrow the list to the namespaces you need, the first words of the
commands ([the namespaces](../getting-started/elpanctl.md#finding-a-command)):

```bash
claude mcp add -s user srv1_kerinci_data_test -- sudo elpanctl mcp --ns=account,dns,task
claude mcp add -t http -s user -H 'Authorization: Bearer <key>' \
  srv1_kerinci_data_test 'https://admin.srv1.kerinci-data.test/mcp?ns=account,dns,task'
```

Keep `task` in the list when the work starts long jobs, so `task_show` is
there to follow them. The filter shortens the list the client sees; it is
not a limit. A tool outside it still runs if the model calls it by name,
as far as the key's scope allows.

## What the record shows

What a model does through MCP is done as the key's admin user, or as root,
like any other request, and the panel records how it came in. Where the
panel names who started something (a deletion, a domain removal, a backup,
an upgrade run), a call through MCP reads:

```
api:<key id> via=mcp client=claude-code/2.1.0
admin:<id> via=elpanctl-mcp pid=… login=… client=claude-code/2.1.0
```

The first is a key on the admin host, the second root through `elpanctl
mcp`, whose calls also mark the panel's log lines in the same way. The
client's name and version are what the client says it is, so they tell
you which tool was used, not who used it; the key, or the login, is what
identifies the person.

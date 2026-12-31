---
title: Install a server
description: From an empty Enterprise Linux 10 machine to a running Elpan server. The license key, hostname, static addresses, quotas on /home, install.sh and its options, the reboot, and what the installer leaves behind.
sidebar:
  order: 2
---

From an empty Enterprise Linux 10 machine (Rocky, Alma or RHEL 10) to a
running Elpan server. The installer, `install.sh`, does most of it; before
you run it you need a [license](../operations/license.md) activation key,
the hostname and static network addresses, and you need to know which
filesystem holds `/home`: the accounts' storage limits are its quotas.

:::caution[Choose the machine first]
Read [Before you install](before-you-install.md) before you rent one. It
must be empty, its public addresses must be on the machine itself and not
behind a NAT, and its provider must open port 25 for mail.
:::

The installer refuses a host with less than 2.5 GiB of RAM as the kernel
sees it (a 3 GB host). What a host of each size can run is in
[Sizing profiles](../operations/sizing-profiles.md). It also refuses a disk
that the installation would fill ([The
machine](before-you-install.md#the-machine) has the sizes).

## Before the installer

### License key

Every new server is activated with a single-use activation key
(`ELPAN-XXXXX-…`, for a trial too) before any package is installed. The
installer checks the key with Elpan's license server and uses the repository
token it returns to reach the package repository. If you are reinstalling an
existing server, deactivate the old one first to get a new key
([License](../operations/license.md#move-to-another-server)).

### Hostname

Elpan is initialized with the machine's fully qualified hostname, which the
installer reads with `hostname -f` (or takes from `--hostname`) and asks you
to confirm. Set it first:

```
hostnamectl set-hostname <server hostname>
hostname -f
```

The server's own services live under this name, by default: the admin app at
`admin.<server hostname>`, the provider panel at
`provider.<server hostname>`, the account panel at
`control.<server hostname>`, the mail servers and the name servers (`dns1`
and `dns2`). For them to resolve, the parent domain has to delegate the
name to the server ([DNS for the server
hostname](before-you-install.md#dns-for-the-server-hostname)), which you do
after the install.

### Static addresses

The websites, the panels, mail and DNS answer on the addresses of a *shared
IP address group*: one IPv4 address, and one IPv6 address if you use IPv6.
Each account belongs to one group, and one group is enough to start;
[Shared IP Address Groups](../dns-and-addresses/shared-ip-address-groups.md)
explains when you want more.

The first group can use the address the machine already has: give that
address to the installer's `--ip-group`. With a second address, you can keep
the machine's own for SSH and the connections the server makes, and give the
group the other one. Mail then needs [one more
step](../mail/get-mail-delivered.md#4-mail-leaves-from-that-address).

Behind a [1:1 NAT](../dns-and-addresses/shared-ip-address-groups.md#behind-a-11-nat),
give the group the machine's private address and the public one together:
`--ip-group 10.0.0.5=203.0.113.5`. If you leave the public one out, the
installer finds it and asks you to confirm it; with `-y` it stops and prints
the option to use.

Set the addresses statically with NetworkManager, with a public resolver.
While Elpan's resolver runs, the server uses it. When it stops, the server
uses the public resolver you set here ([The system
resolver](../operations/host-system.md#the-system-resolver)):

```
nmcli con mod <connection> \
  ipv4.method manual \
  ipv4.addresses <IPv4 address>/24 \
  ipv4.gateway <gateway> \
  ipv6.method manual \
  ipv6.addresses <IPv6 address>/64 \
  ipv6.gateway <gateway> \
  ipv4.dns 8.8.8.8 ipv4.ignore-auto-dns yes \
  ipv6.dns "" ipv6.ignore-auto-dns yes
nmcli con up <connection>
```

With more than one address, separate them with commas, the machine's own
first. For an IPv4-only server, set `ipv6.method disabled` instead of the IPv6
lines. `nmcli device` lists the interfaces and their connection names, and
`nmtui` is an interactive alternative.

:::caution[Changing the address you are connected on]
Run `nmcli con up` from the console, not over SSH, when it changes the
address of your SSH session.
:::

### Quotas on /home

By default an account lives in `/home/<account>`: its home directory is
`/home/<account>/home`, beside its mail and logs. Account storage limits
are filesystem quotas on that directory, and without quotas no storage
limit holds. `findmnt --target /home` shows the filesystem. What to do
depends on its type:

- **XFS**, what Enterprise Linux installs by default: give the installer
  `--setup-quotas`. It adds `usrquota,grpquota,prjquota` to the
  filesystem's line in `/etc/fstab`, keeping a copy of the file beside it,
  and, when `/home` is on the root filesystem, to the kernel command line.
  They take effect at the reboot the installation needs anyway.
- **btrfs:** nothing. It needs no mount options. Each account's directory
  has to be a subvolume, which the panel makes. When you move or restore
  one by hand, make the subvolume first (`btrfs subvolume create`):
  storage of an account in a plain directory can't be counted or limited,
  and `elpanctl account quota audit` lists it as misconfigured.
- **ext4:** two features have to be turned on while the filesystem isn't
  mounted (the root filesystem: from the provider's rescue system), before
  you run the installer:

  ```
  e2fsck -f <device>
  tune2fs -O project -Q usrquota,grpquota,prjquota <device>
  ```

  Then add `usrquota,grpquota,prjquota` to its options in `/etc/fstab` and,
  for the root filesystem, to the kernel command line:

  ```
  grubby --update-kernel=ALL --args="rootflags=usrquota,grpquota,prjquota"
  ```

The installer looks at `/home` only. If you put accounts on another
filesystem, with `/home/<account>` a symbolic link to it, turn the quotas on
there yourself. An XFS filesystem takes them only when it is mounted anew,
not with `mount -o remount`.

Without quotas the installer warns you and asks whether to go on; with `-y`
it only warns.

## Run the installer

As root, with your license activation key and the options you need:

```
curl -fsSL https://repo.elpan.io/install.sh | sudo bash -s -- \
  --license ELPAN-XXXXX-XXXXX-XXXXX-XXXXX-XXXXX \
  --setup-quotas --reboot \
  --admin-email <address> \
  --ip-group <IPv4 address>,<IPv6 address> \
  --with-databases=mariadb-13,postgres-19,valkey-9
```

| Option | What it does |
| --- | --- |
| `--license <key>` | The license's single-use activation key (`ELPAN-XXXXX-…`). Required for a new server (trials too); ignored on re-runs once the server is activated. See [License](../operations/license.md). |
| `-y`, `--yes` | Don't ask anything: the hostname, the admin email, whether to go on without quotas. |
| `--hostname <fqdn>` | Set the server hostname before initializing, instead of reading `hostname -f`. |
| `--admin-email <address>` | Where the server's own mail goes: cron failures, mail alarms, license notices, abuse reports. Repeatable. Asked for on a terminal when you don't give it. See [System mail](../mail/system-mail.md). |
| `--theme=<URL>` | Give the server your name, logo and colors: the URL of a theme file, which is saved as `/etc/elpan/theme/server.json`. See [The server's theme](../operations/appearance.md). |
| `--setup-quotas` | Turn on the quotas that storage limits need, on an XFS `/home` ([Quotas on /home](#quotas-on-home)). |
| `--ip-group <addresses>` | Create a shared IP address group from these addresses, separated by commas. Behind a 1:1 NAT, an address is `<private>=<public>`. Repeatable, one group per occurrence. |
| `--allow-private` | Accept a private address with no public one, for a server that only an internal network reaches. |
| `--with-databases=<engines>` | Install the database engines accounts can create databases on: `mariadb-13` (or the older `mariadb-12`), `postgres-19` (or the older `postgres-18`), `valkey-9`, separated by commas. Default: none. New databases go on the newest version of each engine installed; see [Database engine versions](../database/database-versions.md). |
| `--with-clamav` | Virus scanning of mail. Needs an 8 GB host; the installer refuses it on less. See [Virus scanning](../mail/virus-scanning.md). |
| `--profile <profile>` | The sizing profile: `auto` (default, from the RAM), `tiny`, `small`, `standard` or `large`. A profile you give is written to `/etc/elpan/sizing.conf`, so it holds whatever the RAM says later. |
| `--staging` | Use the certificate authority's test environment (the Let's Encrypt staging directory), for a test server. |
| `--acme <URL>` | The ACME directory URL of another certificate authority, instead of Let's Encrypt. |
| `--no-devtools` | Skip the development toolchains (Node.js, Python, Ruby, Perl, Go, Rust, Java, .NET, Composer, WP-CLI). |
| `--no-brew` | Skip the Homebrew installation. |
| `--demo` | Install the locked-down public demo build in place of the standard panel. Dedicated hosts only; see [Demo server](../operations/demo-server.md). |
| `--demo-ssh-allow <addresses>` | With `--demo`, the addresses and networks SSH is admitted from, separated by commas. Default: the address your SSH session comes from. |
| `--ignore-disk-space` | Install on a disk with less free space than the installer asks for. It can then run out half way. |
| `--reboot` | Reboot by itself when a reboot is needed, and go on with the installation after it ([The reboot](#the-reboot)). |
| `--repo-url <URL>` | Install from a mirror of the Elpan repository. |
| `--remi-url <URL>` | Install from a mirror of the Remi repository. |

Most options can also be given as environment variables (`ELPAN_LICENSE`,
`ELPAN_YES`, `ELPAN_HOSTNAME`, `ELPAN_ADMIN_EMAIL`, `ELPAN_THEME`,
`ELPAN_SETUP_QUOTAS`,
`ELPAN_IP_GROUPS`, `ELPAN_DATABASES`, `ELPAN_CLAMAV`, `ELPAN_PROFILE`,
`ELPAN_STAGING`, `ELPAN_ACME_URL`, `ELPAN_DEMO`, `ELPAN_DEMO_SSH_ALLOW`,
`ELPAN_IGNORE_DISK_SPACE`, `ELPAN_REBOOT`, `ELPAN_REPO_URL`,
`ELPAN_REMI_URL`), which is how a provisioning system passes them. An option without a value is turned on
with `1`. In `ELPAN_IP_GROUPS`, separate the groups with spaces or
semicolons, and the addresses within a group with commas.
[Install from a provisioning
tool](before-you-install.md#install-from-a-provisioning-tool) says what
else it needs.

### What the installer does

In order:

1. Checks RAM and disk space, picks the sizing profile, downloads the file
   of `--theme`, and activates the license with
   Elpan's license server before changing anything on the system (on a
   re-run of an activated server, keeps the existing activation).
2. Disables SELinux (`selinux=0` on the kernel command line), and sets up
   the quotas with `--setup-quotas`.
3. Verifies Elpan's repository signing keys (ML-DSA-87+Ed448, and a classical one),
   installs the EPEL, Remi and Elpan repositories, and enables CRB.
4. Installs the quality-of-life tools, and the development toolchains
   unless `--no-devtools`.
5. Removes firewalld (Elpan has its own firewall) and installs the `elpan`
   package, the database engines of `--with-databases` and `elpan-clamav`
   if asked for. On the `tiny` profile the optional components are left
   out ([Sizing profiles](../operations/sizing-profiles.md)); on `tiny` and
   `small`, it also masks `fwupd` and caps the runtime journal in RAM.
6. Reboots with `--reboot`, or stops and asks you to ([The
   reboot](#the-reboot)).
7. After the reboot, starts the platform
   (`elpan.service`, now and at every boot), initializes the server with the
   hostname (`elpan-maint server init`), creates the shared IP address
   groups, starts the database engines, and checks that Elpan's resolver has
   become the system resolver.
8. Installs Homebrew, unless `--no-brew`.

The installer records each completed step under `/var/lib/elpan-install`,
so running it again skips what is done. Its output is in
`/var/log/elpan-install.log`.

### The reboot

SELinux is disabled on the kernel command line, which takes effect at boot,
and Elpan is initialized only once it is off. Quotas take effect at the same
reboot.

- **With `--reboot`** the machine reboots, and the installer goes on by
  itself once it is back. Follow it with:

  ```
  journalctl -fu elpan-install
  ```

- **Without it** the installer stops. Reboot, then finish the installation
  as root:

  ```
  /var/lib/elpan-install/continue
  ```

  Running the install command again does the same.

Until the installation is finished, every login on the server says so, with
the command that goes on with it. If the run after the reboot failed, the
login says that instead; it isn't tried again at the next boot. The cause is
at the end of `/var/log/elpan-install.log`: put it right, then run the same
command.

## What the installer leaves behind

- **A running platform.** `elpan.service` starts every component at boot.
  `systemctl list-dependencies elpan.service` shows each one. Run
  `elpan-check` to verify that every component is well
  ([Check the server](../operations/check-the-server.md)).
- **The admin app**, by default at `https://admin.<server hostname>/`, with
  no admin user yet. [The admin app](../getting-started/the-admin-app.md) is
  the next step.
- **The provider panel**, by default at
  `https://provider.<server hostname>/`, and **the account panel**, by
  default at `https://control.<server hostname>/`, with the server's
  [default provider](../providers/default-provider.md) ready for your accounts.
- **A splash page** on the bare server hostname. The bare hostname is not
  the admin app; it serves a static page and the server API.
- **Elpan's resolver** (`10.91.3.53`) as the system resolver while it runs:
  [The system resolver](../operations/host-system.md#the-system-resolver).
- **The sizing profile.** The admin app's home page shows which profile the
  host runs and what is not installed.

What it changed on the machine itself is in [The host
system](../operations/host-system.md).

## After the install

The server runs, but it has no admin user, no backups and no AI model yet.
[After the installation](after-the-installation.md) has what to set up
before the first account.

---
title: Compatible storage
description: "Which storage services and self-hosted software can hold the backups, which of them can keep an attacker on the server from deleting them, and what Ceph, SeaweedFS, RustFS, MinIO and Garage need first."
sidebar:
  order: 1.7
---

Backups go to any storage with an S3 API. Whether they survive an attacker
who takes over the server depends on two more things: a key that can write
but not delete, and versioning, with a rule that removes old versions.

| Protection | What it means |
| --- | --- |
| **Full** | It has both. An attacker on the server can't destroy the backups. |
| **None** | Backups work, but the server's key can delete them. |

## Services

| Service | Protection | Set it up with |
| --- | --- | --- |
| AWS S3 | Full | The [wizard](quick-start.md#with-the-wizard) or the [AWS CLI](bucket-with-aws-cli.md) |
| Wasabi | Full | The wizard or the AWS CLI |
| Impossible Cloud | Full | The wizard (**Other**), with the IAM address `https://iam.impossibleapi.net` |
| Backblaze B2 | Full | By hand: application keys, the server's without `deleteFiles` |
| Hetzner Object Storage | Full | By hand: keys made in the console in another project than the bucket's, and a bucket policy that lists what each may do |
| Cloudflare R2 | None: a key that writes also deletes, and there is no versioning | By hand |

This is what the services document. Elpan's own tests run on the self-hosted
software below.

A service that isn't here works if it has both things. To find out, make the
server's key and try to delete an object with it.

## Self-hosted software

Elpan makes and restores backups on each of these, and the wizard sets up
all of them.

| Software | Protection | Before you run the wizard |
| --- | --- | --- |
| Ceph (RADOS Gateway) | Full | Make [an account with a root user](#ceph) |
| SeaweedFS | Full | Start it with [`-s3.iam.readOnly=false`](#seaweedfs) |
| RustFS | Full | Nothing. Use the root key or an administrator's |
| MinIO | Full | Nothing. The community edition [is no longer maintained](#minio) |
| Garage | [None](#garage) | Set `s3_region = "us-east-1"` |

:::caution[Not on the same machine]
Run the storage on other hardware than the server, best in another building.
Whoever has root on the storage itself can delete everything, whatever the
keys allow.
:::

Whatever the software, its region has to be `us-east-1`, which is the usual
default, and its address needs a certificate the server trusts. Plain `http`
works too, but only belongs on a private network: the backups are encrypted
before they leave the server, the requests around them aren't.

### Ceph

The IAM API answers to the root user of an *account*. On a Ceph node:

```
radosgw-admin account create --account-name=<name>
radosgw-admin user create --uid=<uid> --display-name=<name> \
  --account-id=<account-id> --account-root
```

The first command prints the account's ID, the second the access key to give
the wizard. The IAM API has the same address as the S3 API.

### SeaweedFS

SeaweedFS refuses to create users until its S3 gateway runs with
`-s3.iam.readOnly=false` (for `weed server`). The administrator key is one
with the `Admin` action. You can turn the option off again after the setup.

### MinIO

The community edition was archived in 2026 and gets no security updates.
An existing MinIO works, but choose something else for a new one.

On MinIO, `s3:DeleteObject` covers old versions as well, and `s3:ListBucket`
covers the list of them. If you make the
maintenance key by hand, add this statement to its policy, so that the key
can't remove them:

```json
{
  "Effect": "Deny",
  "Action": "s3:DeleteObjectVersion",
  "Resource": "arn:aws:s3:::<bucket>/*"
}
```

The wizard does this by itself.

### Garage

Garage has no key that writes without deleting, and no versioning, so nothing
stops an attacker on the server from deleting the backups. The wizard asks
before it goes on. If you use Garage, keep a second copy that the server
can't reach, such as filesystem snapshots of Garage's disks.

For the same reason [`verify`](verify.md) finds an overwritten file only when it
reads that part of the backups, and can't name a version to put back.

The wizard needs the address of the administration API and its token
(`admin_token`) beside the address of the S3 API.

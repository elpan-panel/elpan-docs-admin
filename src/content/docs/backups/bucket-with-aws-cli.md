---
title: Create the bucket with the AWS CLI
description: "The backup bucket, its versioning and lifecycle rule, and its two keys, as commands you can put in a script, for AWS, Wasabi and other storage with an IAM API."
sidebar:
  order: 1.5
---

The bucket and the two keys of the [quick start](quick-start.md), made with
the [AWS CLI](https://aws.amazon.com/cli/) instead of your storage
provider's console. The commands work wherever the storage has AWS's IAM API
beside its S3 API, as AWS and Wasabi do.

Run them in Bash on your own computer, one block after another in the same
shell. They need AWS CLI version 2.

:::danger[Keep the administrator key off the server]
These commands use a key that can do anything in your storage account. An
attacker who finds it on the server can delete the backups, which is what
the two keys are there to prevent.
:::

## Set the names

1. Save the administrator key in a profile of its own. On AWS, take the key
   of an IAM user with administrator access rather than the root user's.

   ```
   aws configure set aws_access_key_id <administrator-access-key-id> --profile elpan-backup-setup
   aws configure set aws_secret_access_key <administrator-secret-access-key> --profile elpan-backup-setup
   ```

2. Set the region, the endpoints and the names. This example is for Wasabi:

   ```bash
   export AWS_PROFILE=elpan-backup-setup
   export AWS_REGION=eu-central-1
   export AWS_ENDPOINT_URL_S3=https://s3.$AWS_REGION.wasabisys.com
   export AWS_ENDPOINT_URL_IAM=https://iam.wasabisys.com
   SERVER=srv1
   BUCKET=kerinci-data-backup-srv1
   ```

   | Storage | `AWS_ENDPOINT_URL_S3` | `AWS_ENDPOINT_URL_IAM` |
   | --- | --- | --- |
   | AWS | `https://s3.$AWS_REGION.amazonaws.com` | `https://iam.amazonaws.com` |
   | Wasabi | `https://s3.$AWS_REGION.wasabisys.com` | `https://iam.wasabisys.com` |
   | Ceph, SeaweedFS | Your S3 address | The same address |

   Ceph and SeaweedFS need `AWS_REGION=us-east-1`, and [some preparation
   first](compatible-storage.md#self-hosted-software).

   A bucket name is taken once for all customers of the storage provider, so
   put your company's name in it.

## Create the bucket

```bash
aws s3 mb "s3://$BUCKET"

aws s3api put-bucket-versioning --bucket "$BUCKET" \
  --versioning-configuration Status=Enabled

cat > lifecycle.json <<'JSON'
{
  "Rules": [
    {
      "ID": "remove-old-versions",
      "Status": "Enabled",
      "Filter": {"Prefix": ""},
      "NoncurrentVersionExpiration": {"NoncurrentDays": 30},
      "Expiration": {"ExpiredObjectDeleteMarker": true}
    }
  ]
}
JSON

aws s3api put-bucket-lifecycle-configuration --bucket "$BUCKET" \
  --lifecycle-configuration file://lifecycle.json
```

The rule removes an object's old versions 30 days after they were deleted or
overwritten, then the delete marker they leave behind. It never removes a
current object.

## Create the two keys

Each key belongs to a user of its own, with one policy.

```bash
cat > server.json <<JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::$BUCKET"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::$BUCKET/*"
    }
  ]
}
JSON

sed -e 's/"s3:ListBucket"/["s3:ListBucket", "s3:ListBucketVersions"]/' \
  -e 's/"s3:PutObject"/"s3:GetObjectVersion", "s3:PutObject", "s3:DeleteObject"/' \
  server.json > maintenance.json

for role in server maintenance; do
  user="elpan-backup-$SERVER-$role"
  aws iam create-user --region us-east-1 --user-name "$user"
  policy=$(aws iam create-policy --region us-east-1 --policy-name "$user" \
    --policy-document "file://$role.json" --query Policy.Arn --output text)
  aws iam attach-user-policy --region us-east-1 --user-name "$user" --policy-arn "$policy"
  (umask 077; aws iam create-access-key --region us-east-1 --user-name "$user" \
    --query 'AccessKey.[AccessKeyId,SecretAccessKey]' --output text > "$role.key")
done
```

Only the maintenance key can list and read old versions, which it does to [find
overwritten files](verify.md).

On Ceph, which has no policies of their own, put this in the loop in place of
the `policy=` and `attach-user-policy` commands:

```
aws iam put-user-policy --region us-east-1 --user-name "$user" \
  --policy-name backup --policy-document "file://$role.json"
```

`server.key` and `maintenance.key` now hold an access key ID and its secret
each. The storage never shows the secret again.

:::caution[IAM is always us-east-1]
Keep `--region us-east-1` in the `aws iam` commands, whatever the bucket's
region is. Wasabi refuses them otherwise.
:::

## Check the keys

A new key can take a few seconds to work.

```bash
as() {
  local id secret
  read -r id secret < "$1.key"
  shift
  env -u AWS_PROFILE AWS_ACCESS_KEY_ID="$id" AWS_SECRET_ACCESS_KEY="$secret" "$@"
}

echo test | as server aws s3 cp - "s3://$BUCKET/key-test"
as server aws s3 rm "s3://$BUCKET/key-test"
as maintenance aws s3 rm "s3://$BUCKET/key-test"
```

The second command must fail with `AccessDenied`. The other two must work.

## Use the keys

Go on with [Set up the server with
elpanctl](quick-start.md#set-up-the-server-with-elpanctl), or do that from
the same shell too. This needs `jq`, and SSH access to the server as root:

```bash
HOST=srv1.kerinci-data.test
umask 077

read -r id secret < server.key
ssh "root@$HOST" "elpanctl backup location create rustic 'Main backups' \
  --param uri=$AWS_ENDPOINT_URL_S3/$BUCKET/$SERVER \
  --param accessKeyId=$id --param accessKeySecret=- \
  --set-active --format=json" <<< "$secret" > location.json
location=$(jq -r .id location.json)

ssh -n "root@$HOST" "elpanctl backup location export-recovery-kit $location --format=json" \
  > recovery-kit.json

read -r id secret < maintenance.key
ssh -n "root@$HOST" "elpanctl backup location maintenance-command $location \
  --include-secrets --format=json" | jq -r .envFile |
  sed -e "s|<MAINTENANCE_ACCESS_KEY>|$id|" -e "s|<MAINTENANCE_SECRET_KEY>|$secret|" \
  > elpan-backup-maint.env
```

Then:

1. Move `elpan-backup-maint.env` to the machine that runs the maintenance,
   and add [its jobs](quick-start.md#run-the-maintenance-off-the-server)
   there.
2. Put `recovery-kit.json` and `server.key` in a password manager or an
   offline vault. Without the encryption password in the kit, nobody can
   read the backups once the server is lost.
3. Delete `location.json`, which has the encryption password too, and
   `maintenance.key`.
4. Remove the `elpan-backup-setup` profile from `~/.aws/credentials`, and
   delete the administrator key at your storage provider if you made it for
   this.

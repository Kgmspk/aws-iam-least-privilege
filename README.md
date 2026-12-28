# AWS IAM Least Privilege Policies

This repository contains least-privilege IAM permission policies for a small team and a single web application (using S3 for file storage, DynamoDB for user data, and CloudWatch for logs).

## Design Principles
- **No Wildcard Actions:** No `"Action": "*"` or service-wide wildcards like `"s3:*"` are used.
- **Scoped Resources:** Every permission is tied to a specific resource ARN rather than `"Resource": "*"`.

## Roles & Explicit Restrictions

### 1. Developer Role (`developer-role.json`)
- **Can do:** Read/write objects in the dev S3 bucket and view dev CloudWatch logs.
- **Deliberately cannot do:** Cannot access production buckets or DynamoDB tables, cannot delete S3 buckets, and cannot modify IAM policies or users.

### 2. Auditor Role (`auditor-role.json`)
- **Can do:** List objects in the prod S3 bucket and read prod CloudWatch logs for monitoring.
- **Deliberately cannot do:** Cannot upload, modify, or delete any S3 objects, cannot write to DynamoDB, and cannot change any AWS infrastructure.

### 3. App Runtime Role (`app-runtime-role.json`)
- **Can do:** Read/write files inside the `uploads/` prefix of the prod S3 bucket, and get/put/update items in `AppUsersTable`.
- **Deliberately cannot do:** Cannot delete DynamoDB tables, cannot read other S3 buckets/folders, cannot launch EC2 instances, and cannot access IAM.

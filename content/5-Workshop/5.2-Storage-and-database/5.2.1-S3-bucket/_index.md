---
title: "Create an Amazon S3 bucket"
weight: 1
chapter: false
pre: "<b>5.2.1. </b>"
---

### Deployment settings

| **Setting** | **Bucket 1** | **Bucket 2** |
| --- | --- | --- |
| Bucket Name | `lost-link-data` | `lostfound-app-images-143795941068` |
| AWS Region | `ap-southeast-2` | `ap-southeast-2` |
| Bucket Type | General purpose | General purpose |
| Object Ownership | Bucket owner enforced | Bucket owner enforced |
| ACLs | Disabled | Disabled |
| Block all public access | Enabled | Enabled |
| Bucket Versioning | Disabled | Disabled |
| Default Encryption | SSE-S3 (AES256) | SSE-S3 (AES256) |
| SSE-C | Blocked | Blocked |
| Bucket Key Enabled | True | False |
| Bucket ARN | `arn:aws:s3:::lost-link-data` | `arn:aws:s3:::lostfound-app-images-143795941068` |

### Bucket purposes

- `lostfound-app-images-143795941068` stores images uploaded through LostLink.
- `lost-link-data` holds images for AI processing, embeddings and similarity search.

The `lost-link-report-sync` Lambda function synchronizes images between the backend and AI buckets.

### Lab procedure

1. In Amazon S3, choose **Create bucket**.
2. Select **Asia Pacific (Sydney)** and **General purpose**.
3. Enter the bucket name for the corresponding purpose in the table.
4. Under Object Ownership, choose **ACLs disabled (Bucket owner enforced)**.
5. Enable **Block all public access** and disable versioning.
6. Select **Server-side encryption with Amazon S3 managed keys (SSE-S3)**.
7. Choose **Create bucket**. Repeat for the other bucket and compare both configurations with the table.

### Deployment screenshots

![Bucket and object ownership settings](/fcj-workshop-quangiaman/static/images/5-Workshop/5.2.1/evidence-04.png)

![Block Public Access, versioning and encryption](/fcj-workshop-quangiaman/static/images/5-Workshop/5.2.1/evidence-02.png)

![LostLink buckets](/fcj-workshop-quangiaman/static/images/5-Workshop/5.2.1/evidence-03.png)

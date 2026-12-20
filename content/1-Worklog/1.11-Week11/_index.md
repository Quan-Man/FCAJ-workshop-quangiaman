---
title: "Week 11 Worklog"
date: 2026-12-14
weight: 11
chapter: false
pre: " 1.11. "
---

### Week 11 Objectives

- Complete URL issuance, private upload, confirmation and viewing.
- Check retries and interrupted operations across S3 and DynamoDB, then prepare the backend handover.

### Tasks to be carried out this week

**Backend work · Upload, confirmation and viewing APIs**

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Preparing the image function | 14/12/2026 | 14/12/2026 | Presigned URL · [First Lambda function](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) |
| Tuesday | Checking ownership before issuing a URL | 15/12/2026 | 15/12/2026 | Presigned URL · [Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Wednesday | Validating the actual file | 16/12/2026 | 16/12/2026 | Presigned URL · [Prevent overwrites](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) |
| Thursday | Handling repeated and concurrent confirmations | 17/12/2026 | 17/12/2026 | Presigned URL · [Conditional writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Friday | Reconciling the workflow and preparing handover | 18/12/2026 | 18/12/2026 | Presigned URL · [Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |

#### Monday · 14/12 · Preparing the image function

I checked the Python runtime, x86_64 architecture and Linux build of Pillow. I configured the table and bucket separately and checked read and update access to Reports and object permissions under the report prefix.

*Deliverable* — Lambda package

#### Tuesday · 15/12 · Checking ownership before issuing a URL

I used the API-issued `reportId`, compared the owner with the caller’s `sub` and checked that the report was open. Once eligible, the backend generates the image ID, key and PUT URL. I used B for a denial case on A’s report, keeping the file metadata unchanged so identity is the only variable.

*Deliverable* — Upload contract

#### Wednesday · 16/12 · Validating the actual file

I sent the binary body with the signed headers and checked the stored object’s actual length. During confirmation the handler checks the format, dimensions and whether Pillow can decode the image. I included a text file labelled as JPEG to test the case where S3 accepts the bytes but the application refuses to attach them.

*Deliverable* — File validation

#### Thursday · 17/12 · Handling repeated and concurrent confirmations

I tracked `imageKeys` and `version` around confirmation. The conditional update checks ownership, status, version, remaining capacity and whether the key is already present. I distinguished two confirmations of the same image from two different images competing for the last slot. In the latter case the second writer must recheck the latest state.

*Deliverable* — UpdateItem conditions

#### Friday · 18/12 · Reconciling the workflow and preparing handover

I followed one report ID from the creation response to the S3 object and the entry in the image list. For each error case I recorded which layer should reject it and what state must remain unchanged. I prepared sample requests, environment variable names and log lookup notes, excluding tokens and signed links from the handover material.

*Deliverable* — Backend handover

### Week 11 Achievements

- I compiled three image routes, nine test cases and a report-level reconciliation checklist. The handover relates the API response, S3 object, key list and record version. Cases without logs or screenshots should be flagged for another run.
- A successful PUT establishes that S3 received the object. Linking it to a report also requires confirmation, access checks and an updated record. Distinguishing those states makes it easier to choose which operation to retry without creating another report.
- Across the four project weeks I focused on storage and queries, two Lambda functions, S3 access and API contracts. I used the report UUID to reconcile state across services. For claims and handovers, the scope here covers table design, sample records and queries. Verifying the corresponding business APIs requires separate execution evidence.
- I distinguish a failed upload from a completed upload awaiting confirmation. Comparing `reportId`, the object key and `imageKeys` helps the next developer decide whether to upload again, retry confirmation or investigate viewing permissions.

**From report ID to confirmed image**

| Request | Check |
| --- | --- |
| `POST /reports/{reportId}/uploads` | Owner’s bearer token. Receive imageId, objectKey, uploadUrl and requiredHeaders. |
| `PUT uploadUrl` | Send binary data directly to S3 with the signed Content-Type and `If-None-Match: *`. Omit the bearer token. |
| `POST /reports/{reportId}/images/confirm` | Submit imageId as the poster. The first attachment moves version from 1 to 2 if no other update intervened. |
| `GET /reports/{reportId}/images/{imageId}/url` | A signed-in member requests a downloadUrl for a linked image. The S3 download uses that temporary link. |

The sample implementation allows up to 5 images per report. Each still JPEG, PNG or WebP is limited to 5 MiB and 12 million pixels. The requested URL lifetime is 300 seconds. These are application settings.

**Nine image workflow tests**

| Item | Expected outcome |
| --- | --- |
| T1 · A uploads a valid image | Each step returns 200, the image is readable and the report contains one copy of the key. |
| T2 · B requests an upload URL for A’s report | 403, no URL issued. |
| T3 · Missing API token | 401 on an authenticated route. |
| T4 · Repeat PUT to an existing key | With a valid URL and `If-None-Match: *`, S3 normally returns 412. |
| T5 · Confirm before PUT | 409, image list unchanged. |
| T6 · Text file labelled JPEG | Confirmation returns 415. Requesting a view URL for the unlinked image returns 404. |
| T7 · Repeat confirmation on an open report | 200, no duplicate key and no further version increment. |
| T8 · Expired PUT URL | S3 rejects a new upload. Request a fresh URL before retrying. |
| T9 · Closed report or five images already attached | 409 when requesting another upload URL. |

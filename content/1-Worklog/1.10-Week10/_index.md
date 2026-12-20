---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Prepare report image storage, check upload and read permissions and define how the backend constructs keys.
- This week covers storage infrastructure and the access rules for the image API.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | **Defining the image storage boundary**<br>I checked that the development bucket shared the backend Region and reserved a prefix for report images. I recorded object ownership, the four public-access settings and default encryption. This path holds illustrations that community members may see. Evidence submitted to prove ownership requires a separate read policy.<br>*Deliverable* — Bucket settings | 30/11/2026 | 30/11/2026 | BE02 · Amazon S3<br>[Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Tuesday | **Checking the R001 test image**<br>I chose an object photo without visible personal documents and recorded its byte length and filename. Each segment of the test key identifies the owner, report or image. I compared the stored object with the source and marked `demo-A` as a fixture. The live workflow constructs the key from authenticated identity data.<br>*Deliverable* — Object metadata | 01/12/2026 | 01/12/2026 | BE02 · Amazon S3<br>[S3 tutorial](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) |
| Wednesday | **Comparing three ways to read one image**<br>I compared an authorized console session, an unsigned object URL and a temporary signed link. All three must refer to the same key for a fair comparison. For the anonymous check I used a private window and inspected the URL. I removed signature parameters before including any response in the report.<br>*Deliverable* — Read access matrix | 02/12/2026 | 02/12/2026 | BE02 · Amazon S3<br>[Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Thursday | **Preparing for browser uploads**<br>I obtained the expected origin from the frontend side and checked scheme, hostname and port. The API receives a JWT, while the file request goes directly to S3 using the signature. I listed methods and headers for each destination so a browser failure can be traced to the correct configuration.<br>*Deliverable* — CORS settings | 03/12/2026 | 03/12/2026 | BE02 · Amazon S3<br>[S3 CORS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html) |
| Friday | **Reconciling abandoned uploads**<br>I documented a successful upload followed by a lost connection before confirmation. The object can exist in the bucket without appearing in `imageKeys`. Before removing test data I check the report, upload time and processing state. A newly uploaded image may still be awaiting confirmation.<br>*Deliverable* — Reconciliation rules | 04/12/2026 | 04/12/2026 | BE02 · Amazon S3<br>[Object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) |

### Week 10 Achievements:

- I consolidated key naming, storage location, CORS settings and criteria for spotting unlinked images. The BE04 handover includes the bucket name, Region and ownership rules.
- I use the failing request’s hostname to decide where to start. For S3 I check the signature and headers. For the gateway I check the route, JWT and application permissions.

**Settings and conventions for BE04**

| Item | Expected outcome |
| --- | --- |
| Development bucket | Bucket owner enforced, Block Public Access enabled and SSE-S3 as the planned default encryption. |
| Test key | `reports/demo-A/R001/vi-demo.jpg` is a storage fixture only. |
| Backend-generated key | `reports/{ownerId}/{reportId}/{imageId}` is constructed after an ownership check. |
| S3 CORS | Use the application origin, PUT and GET, and allow `Content-Type` and `If-None-Match`. |
| HTTP API CORS | Use the application origin, POST and GET, and allow `Authorization` and `Content-Type`. |

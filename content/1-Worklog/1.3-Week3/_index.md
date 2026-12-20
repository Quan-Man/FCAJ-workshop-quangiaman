---
title: "Week 3 Worklog"
date: 2026-10-19
weight: 3
chapter: false
pre: " 1.3. "
---

### Week 3 Objectives

- Trace an image from upload to deletion.
- Explain why an object available in the console might be denied when opened directly in a browser.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Designing traceable object keys | 19/10/2026 | 19/10/2026 | [S3 tutorial](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) · [Getting started with Amazon S3 – Demo](https://www.youtube.com/watch?v=FZCZbPEMlXk) (YouTube · Amazon Web Services) |
| Tuesday | Separating access from encryption | 20/10/2026 | 20/10/2026 | [Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) · [S3 tutorial](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) |
| Wednesday | Checking link expiry | 21/10/2026 | 21/10/2026 | [Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Thursday | Reading a preflight request | 22/10/2026 | 22/10/2026 | [S3 CORS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html) · [Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Friday | Tracing versions after deletion | 23/10/2026 | 23/10/2026 | [Object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) · [S3 tutorial](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) |

#### Monday · 19/10 · Designing traceable object keys

I uploaded two files named `cover.jpg` under `books/A/` and `books/B/`. I recorded the full bucket name and object key for each. Storing the filename alone in a form would leave the application unable to tell which book the cover belonged to.

#### Tuesday · 20/10 · Separating access from encryption

I tested one object in two access contexts. In the console I checked which signed-in identity could read it. In a private window I opened an unsigned link. I recorded encryption and Block Public Access separately because storage protection and permission to read answer different questions.

#### Wednesday · 21/10 · Checking link expiry

I recorded when the link was issued and when it should expire. For each test I started a fresh download so a cached copy would not be mistaken for a new S3 response. The evidence only needed the HTTP method, response code and test time. I kept the signed query string out of screenshots.

#### Thursday · 22/10 · Reading a preflight request

I changed the port and hostname separately to see how each affects the origin. For a PUT request, I compared `Origin`, `Access-Control-Request-Method` and `Access-Control-Request-Headers` with the bucket configuration. A failure at OPTIONS deserves attention before investigating the file contents.

#### Friday · 23/10 · Tracing versions after deletion

I checked versioning before deletion. In a versioned bucket, a normal delete can create a delete marker while earlier data remains. I documented how to inspect versions, kept cleanup within the lab bucket and marked any examples that needed to be preserved.

### Week 3 Achievements

- I compared console access, a direct URL and a presigned URL, recording the access conditions and test time for each.
- Two objects can share a filename if their keys differ. When sharing a private image, I need to control who receives the link and how long it remains valid.
- To distinguish a link issue from a browser restriction, I keep the object fixed and try the same unexpired URL twice. I open it directly, then use JavaScript from another origin to read the response and inspect the CORS headers.

**Comparing read access to a private bucket**

| Scenario | Check |
| --- | --- |
| Authorized console session | The object is readable when permission is granted and no applicable restriction blocks it. |
| Anonymous unsigned URL | Access to the private object should be denied. |
| Presigned URL | Download is possible while the signature, expiry and signer permissions remain valid. Retest with a fresh request after expiry. |

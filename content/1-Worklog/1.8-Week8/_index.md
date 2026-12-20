---
title: "Week 8 Worklog"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

- Combine serverless architecture study with the analysis of LostLink.
- By Friday, settle the request flow, responsibilities, storage model and implementation order so backend work can begin in week 9.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | **Understanding the problem LostLink addresses**<br>After studying serverless architecture and how Amplify Hosting serves a web application, I worked through a campus scenario. A finds a wallet in the library and wants to return it. B wants to claim it and must provide a detail only the owner would know. I separated the public description, the claimant’s private evidence and the handover record. Each category leads to a different read-access decision for the API.<br>*Deliverable* — Problem statement | 16/11/2026 | 16/11/2026 | [Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html)<br>[Amplify deployment](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html) |
| Tuesday | **Comparing two ways to run the backend**<br>I compared a continuously running EC2 service with an HTTP API invoking Lambda per request. For a small community pilot I chose the latter to reduce server administration. I noted initialization latency, execution time limits and cross-service failures as issues to watch. I deferred cost estimates until usage data is available.<br>*Deliverable* — Trade-off analysis | 17/11/2026 | 17/11/2026 | [Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html)<br>[Best practices for serverless developers · SVS401](https://www.youtube.com/watch?v=5wokwEtddtc) (YouTube · AWS Events) |
| Wednesday | **Mapping screens to database operations**<br>I studied DynamoDB modelling and listed questions by role. Viewers need open reports, posters need their own submissions, owners need incoming claims and claimants need the claims they submitted. I mapped those views to four index queries. Once the handover ID is known, the detail view only needs a primary-key read.<br>*Deliverable* — Query map | 18/11/2026 | 18/11/2026 | [Data modelling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql.html)<br>[Global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)<br>[DynamoDB transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) |
| Thursday | **Defining the boundary between API calls and image transfer**<br>I studied URL signing and conditional writes in S3. I then separated report creation from the transfer of image bytes. The API returns a report ID that remains usable after a network interruption. Lambda checks ownership before issuing a URL, S3 receives the bytes and a confirmation step links the image in the database. I included a user closing the tab after uploading to account for unlinked objects.<br>*Deliverable* — Image workflow | 19/11/2026 | 19/11/2026 | [Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)<br>[Prevent overwrites](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) |
| Friday | **Finalizing the architecture and implementation order**<br>I finalized the backend and database design, including the data written at each step, the service responsible and the errors returned to the client. Dependencies determine the implementation order. Tables precede report writes, the bucket precedes URL signing and an authenticated report must exist before a meaningful image ownership test.<br>*Deliverable* — Final architecture | 20/11/2026 | 20/11/2026 | [Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) |

### Week 8 Achievements:

- I set four implementation milestones for my role. BE01 covers tables and indexes, BE02 storage, BE03 report creation and BE04 images. Claim and handover records provide fixtures for checking the key design.
- Separating small requests from file transfer had the largest impact. Users can retry an upload against the same report ID, but the backend needs confirmation and a way to handle abandoned objects.

**Architecture decisions on 20/11/2026**

| Component | Decision |
| --- | --- |
| Web client and sign-in | React on Amplify Hosting with a Cognito user pool. My integration points are access-token handling and the allowed client origin. |
| Request handling | API Gateway HTTP API validates JWTs. Python Lambda handlers enforce business rules, record access and input validation. |
| Application data | DynamoDB holds Reports, Claims, Matches and four GSIs. Claim details are kept separate from report content. |
| Images and diagnostics | Private S3 holds images. DynamoDB stores confirmed keys. CloudWatch groups diagnostic information by request ID. |

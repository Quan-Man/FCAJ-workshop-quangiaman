---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
pre: " 1.7. "
---

### Week 7 Objectives

- Protect the library API built in week 6.
- Focus on user authentication, token types and authorization at the individual record level.
- Combine serverless architecture study with the analysis of LostLink.
- By Friday, settle the request flow, responsibilities, storage model and implementation order so backend work can begin in week 8.

### Tasks to be carried out this week

Each day I start with an authentication exercise on the library API and then apply it to a LostLink design decision.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Separating accounts from login sessions · Understanding the problem LostLink addresses | 16/11/2026 | 16/11/2026 | [User pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) · [Secure AWS API Gateway with Amazon Cognito](https://www.youtube.com/watch?v=cTF9nHk29EU) (YouTube · AWS with Jaymit) · [Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) · [Amplify deployment](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html) |
| Tuesday | Choosing the correct token · Comparing two ways to run the backend | 17/11/2026 | 17/11/2026 | [Access tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html) · [ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) · [Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) · [Best practices for serverless developers · SVS401](https://www.youtube.com/watch?v=5wokwEtddtc) (YouTube · AWS Events) |
| Wednesday | Checking requests at API Gateway · Mapping screens to database operations | 18/11/2026 | 18/11/2026 | [JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [Verify JWTs](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) · [Data modelling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql.html) · [Global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) · [DynamoDB transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) |
| Thursday | Protecting another reader’s history · Defining the boundary between API calls and image transfer | 19/11/2026 | 19/11/2026 | [JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [Access tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html) · [Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [Prevent overwrites](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) |
| Friday | Distinguishing authentication from authorization failures · Finalizing the architecture and implementation order | 20/11/2026 | 20/11/2026 | [JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [Verify JWTs](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) · [Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) |

#### Monday · Understanding the problem LostLink addresses

**Self-study · Separating accounts from login sessions**

I kept using the library exercise from the previous week. I drew the reader, web application, user pool and API. Considering a reader signing out on a shared computer helped me identify where sessions are kept and how the API identifies each caller. I outlined the steps from account creation to the first request.

**LostLink design**

After studying serverless architecture and how Amplify Hosting serves a web application, I worked through a campus scenario. A finds a wallet in the library and wants to return it. B wants to claim it and must provide a detail only the owner would know. I separated the public description, the claimant’s private evidence and the handover record. Each category leads to a different read-access decision for the API.

*Deliverable* — Problem statement

#### Tuesday · Comparing two ways to run the backend

**Self-study · Choosing the correct token**

I compared redacted access and ID tokens from the same sign-in. I recorded the purpose of each and the relevant fields, including `token_use`, `iss`, `exp`, `client_id` or `aud`. My notes retain field names and synthetic examples only, so they can be shared safely.

**LostLink design**

I compared a continuously running EC2 service with an HTTP API invoking Lambda per request. For a small community pilot I chose the latter to reduce server administration. I noted initialization latency, execution time limits and cross-service failures as issues to watch. I deferred cost estimates until usage data is available.

*Deliverable* — Trade-off analysis

#### Wednesday · Mapping screens to database operations

**Self-study · Checking requests at API Gateway**

I attached a JWT authorizer to the loan-history route, using the user pool issuer and the appropriate app client audience. I traced the checks performed before Lambda runs. For an access-token-only route I added a token-purpose check in the handler and documented the required scope where the route uses one.

**LostLink design**

I studied DynamoDB modelling and listed questions by role. Viewers need open reports, posters need their own submissions, owners need incoming claims and claimants need the claims they submitted. I mapped those views to four index queries. Once the handover ID is known, the detail view only needs a primary-key read.

*Deliverable* — Query map

#### Thursday · Defining the boundary between API calls and image transfer

**Self-study · Protecting another reader’s history**

I used two readers, A and B. A self-service history route derives the reader ID from the verified `sub`. A route that fetches an individual loan also needs a record-level authorization check. I wrote down the expected result if B supplies the identifier of A’s loan.

**LostLink design**

I studied URL signing and conditional writes in S3. I then separated report creation from the transfer of image bytes. The API returns a report ID that remains usable after a network interruption. Lambda checks ownership before issuing a URL, S3 receives the bytes and a confirmation step links the image in the database. I included a user closing the tab after uploading to account for unlinked objects.

*Deliverable* — Image workflow

#### Friday · Finalizing the architecture and implementation order

**Self-study · Distinguishing authentication from authorization failures**

I prepared cases for missing credentials, an expired token, valid credentials for the wrong resource and a fully authorized request. For each one I marked the layer that should stop processing and whether Lambda should run. This helps avoid extending a function’s IAM permissions when the caller’s token is the real issue.

**LostLink design**

I finalized the backend and database design, including the data written at each step, the service responsible and the errors returned to the client. Dependencies determine the implementation order. Tables precede report writes, the bucket precedes URL signing and an authenticated report must exist before a meaningful image ownership test.

*Deliverable* — Final architecture

### Week 7 Achievements

**Authentication and access control**

- I assembled a failure map and a two-reader test set. Each case specifies the caller, resource, authorization decision and information that may be returned.
- Decoding a JWT makes the contents readable. Trusting an identity requires signature and claim checks. The application then needs to decide what the user may do with the record.

**Cases to distinguish on a protected route**

| Scenario | Check |
| --- | --- |
| Missing or expired token | Expect a 401 from the gateway before the handler runs. |
| B accesses A’s private loan | Under the lab contract, return 403 after verifying identity and checking permissions. |
| A reads A’s history | Return 200 and restrict the results to A’s identity. |

**My responsibilities and the agreed design**

- I applied the ownership lab to LostLink. For image uploads, the backend must obtain the authenticated identity, look up the owner by `reportId` and issue a URL only when both the caller and report state allow it.
- My four backend milestones cover tables and indexes (BE01), private storage (BE02), report creation (BE03) and image APIs (BE04). Claim and handover records provide fixtures for checking the key design.
- Separating small requests from file transfer had the largest impact. Users can retry an upload against the same report ID, but the backend needs confirmation and a way to handle abandoned objects.

**Architecture decisions on 20/11/2026**

| Component | Decision |
| --- | --- |
| Web client and sign-in | React on Amplify Hosting with a Cognito user pool. My integration points are access-token handling and the allowed client origin. |
| Request handling | API Gateway HTTP API validates JWTs. Python Lambda handlers enforce business rules, record access and input validation. |
| Application data | DynamoDB holds Reports, Claims, Matches and four GSIs. Claim details are kept separate from report content. |
| Images and diagnostics | Private S3 holds images. DynamoDB stores confirmed keys. CloudWatch groups diagnostic information by request ID. |

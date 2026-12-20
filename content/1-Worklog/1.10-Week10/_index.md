---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " 1.10. "
---

### Week 10 Objectives

- Implement `POST /reports` for LOST and FOUND reports.
- Check the source of identity, payload validity and consistency between the response, Reports and its two GSIs.

### Tasks to be carried out this week

**Backend work · Report creation API**

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Setting up the report creation function | 07/12/2026 | 07/12/2026 | POST /reports · [Execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) |
| Tuesday | Normalizing submission data | 08/12/2026 | 08/12/2026 | POST /reports · [Python handler](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html) |
| Wednesday | Binding the write to the caller | 09/12/2026 | 09/12/2026 | POST /reports · [Conditional writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Thursday | Separating test events from real HTTP calls | 10/12/2026 | 10/12/2026 | POST /reports · [JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) |
| Friday | Verifying the persisted report | 11/12/2026 | 11/12/2026 | POST /reports · [Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html) |

#### Monday · 07/12 · Setting up the report creation function

I configured the target table through `REPORTS_TABLE`. I checked logging access and restricted `dynamodb:PutItem` to Reports. The report function has a separate role from image processing because this step only receives report data. That separation helps identify missing permissions if one function works and the other fails.

*Deliverable* — Lambda and IAM role

#### Tuesday · 08/12 · Normalizing submission data

I defined six accepted fields, trimmed whitespace and checked the lengths of the title, description and location. The occurrence time must include a time zone and cannot be in the future. I convert it to UTC while preserving a separate creation time so a late report is ordered by submission time.

*Deliverable* — Validation rules

#### Wednesday · 09/12 · Binding the write to the caller

I use the `sub` from JWT claims validated by the gateway. A body containing `ownerId` violates the six-field contract and should be rejected. I prepare the feed and owner keys and use `attribute_not_exists(reportId)`. The condition protects an existing ID, while two separate submissions can still generate different UUIDs.

*Deliverable* — Record structure

#### Thursday · 10/12 · Separating test events from real HTTP calls

I used a simulated Lambda event to check handler branches, then switched to Postman with account A’s access token to exercise the authorizer, integration and HTTP response. The two checks serve different purposes. A successful simulated event cannot establish that the gateway accepts a real token.

*Deliverable* — Postman collection

#### Friday · 11/12 · Verifying the persisted report

I captured each returned UUID and checked the stored `ownerId`, `status`, `version` and `imageKeys`. I then looked for that ID in the correct feed and the owner’s index. I selected an OPEN report created by A for the image workflow to avoid relying on a manual fixture with missing attributes.

*Deliverable* — UUID checks

### Week 10 Achievements

- I compiled the API contract, two input examples and six test cases. New records need `version=1` and `imageKeys=[]` so image confirmation can update a list of known type.
- A 201 response provides the starting point for verification. I use the UUID to inspect the base record first and then check the indexes. This separates incorrect key construction from index propagation delay.
- I use a successful creation request as a baseline and vary one field at a time. For example, when adding `ownerId` to the request body, I need to check both the error response and the absence of an unintended item in Reports.

**Example payload for `POST /reports`**

```json
{
  "type": "FOUND",
  "title": "Wallet found in the library",
  "description": "I found a wallet near the circulation desk.",
  "category": "WALLET",
  "location": "Library, Building A",
  "occurredAt": "2026-12-08T09:00:00+07:00"
}
```

For the second case I set `type` to `LOST`, use “Wallet lost at the library” as the title and rewrite the description from the owner’s perspective. For both types the backend generates `reportId`, derives `ownerId` from the token and uses `createdAt#reportId` for `feedSK` and `ownerSK`.

**Six report creation tests**

| Item | Expected outcome |
| --- | --- |
| T1 · FOUND | 201, new UUID, `status=OPEN` and `feedPK=FOUND#OPEN`. |
| T2 · LOST | 201, different UUID and `feedPK=LOST#OPEN`. |
| T3 · Missing token | 401, no record created. |
| T4 · Missing title or future timestamp | 400 before PutItem is invoked. |
| T5 · Caller supplies ownerId | 400 because this field is outside the input contract. |
| T6 · Reconcile UUIDs | Both reports belong to the caller and appear in their feed groups once the indexes catch up. |

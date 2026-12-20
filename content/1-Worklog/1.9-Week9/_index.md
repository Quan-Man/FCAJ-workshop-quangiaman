---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Set up three application tables and four indexes for LostLink.
- Check the design with an open report, a reserved report, an accepted claim and a pending handover.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | **Selecting keys for each record type**<br>I kept `reportId` as the single key for a report so the API can retrieve it after creation. On Claims I distinguished the attribute names `PK` and `SK` from stored values. For example, claim C001 uses `CLAIM#C001` and `META`. For Matches I documented where to obtain the `matchId` from an accepted claim.<br>*Deliverable* — Three table keys | 23/11/2026 | 23/11/2026 | BE01 · DynamoDB<br>[DynamoDB tutorial](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html) |
| Tuesday | **Separating the public feed from a poster’s history**<br>I combined report type and status into `feedPK`. Two found-item reports belong to different groups once one has a selected recipient. The sort value combines a UTC timestamp with the report ID. A stable `ownerId` allows the poster to find both open and reserved reports in the same history.<br>*Deliverable* — ByFeed and ByOwner | 24/11/2026 | 24/11/2026 | BE01 · DynamoDB<br>[Global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| Wednesday | **Limiting what the claim indexes contain**<br>I used `ByReport` for incoming claims and `ByClaimant` for claims a user submitted. With `KEYS_ONLY`, the query returns identifiers for a follow-up read. I specified an authorization check before any verification details are returned. Projection alone cannot enforce privacy.<br>*Deliverable* — ByReport and ByClaimant | 25/11/2026 | 25/11/2026 | BE01 · DynamoDB<br>[Global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| Thursday | **Building fixtures that expose status errors**<br>I used two reports by the same poster to separate owner-key errors from feed-key errors. R001 is an open wallet report. R002 is a set of keys reserved for a recipient. B’s claim C001 points to R002, and M001 records the pending handover. If both reports appear in the open feed, I inspect the stored `feedPK` on each item.<br>*Deliverable* — Four test items | 26/11/2026 | 26/11/2026 | BE01 · DynamoDB<br>[Data modelling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql.html) |
| Friday | **Checking lookup paths and index propagation**<br>I wrote a procedure for empty query results. First I inspect the base item, including the spelling and types of both GSI keys. Then I check the selected index and retry after a short interval. For the handover I read C001 from Claims to retrieve the actual `matchId` instead of inferring it from the fixture sequence.<br>*Deliverable* — Five reference reads | 27/11/2026 | 27/11/2026 | BE01 · DynamoDB<br>[Read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) |

### Week 9 Achievements:

- I produced a screen-to-key map and five reference lookups. Both Reports indexes use ALL. Both Claims indexes use KEYS_ONLY. Handovers are read by known ID, so Matches needs no additional index for this scope.
- A report status change must update the derived `feedPK` along with `status`. Updating only the status can leave the item in its old feed group. I added this check to the acceptance criteria for future updates.

**Index definitions**

| Table | GSI | Partition key | Sort key | Projection |
| --- | --- | --- | --- | --- |
| Reports | ByFeed | `feedPK` | `feedSK` | ALL |
| Reports | ByOwner | `ownerId` | `ownerSK` | ALL |
| Claims | ByReport | `reportId` | `reportSK` | KEYS_ONLY |
| Claims | ByClaimant | `claimantId` | `claimantSK` | KEYS_ONLY |

**Five lookups on the sample dataset**

| Item | Expected outcome |
| --- | --- |
| Q1 · ByFeed | `feedPK=FOUND#OPEN` returns R001. R002 belongs to `FOUND#RESERVED`. |
| Q2 · ByOwner | `ownerId=demo-A` returns both R001 and R002. |
| Q3 · ByReport | `reportId=R002` returns the keys `CLAIM#C001` and `META`. |
| Q4 · ByClaimant | `claimantId=demo-B` should lead to the same C001 claim. |
| Q5 · Matches | `matchId=M001` corresponds to `AWAITING_HANDOVER`. |

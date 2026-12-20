---
title: "Week 4 Worklog"
date: 2026-10-26
weight: 4
chapter: false
pre: " 1.4. "
---

### Week 4 Objectives

- Use library loans to choose keys from real queries.
- Compare a single-item read, a query within one key group and a filtered scan.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | From a question to a primary key | 26/10/2026 | 26/10/2026 | [DynamoDB tutorial](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html) · [Data modeling with Amazon DynamoDB – Part 1](https://www.youtube.com/watch?v=fiP2e-g-r4g) (YouTube · AWS Events) |
| Tuesday | Controlling changes to one item | 27/10/2026 | 27/10/2026 | [DynamoDB tutorial](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html) · [Conditional writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Wednesday | Paging through loan history | 28/10/2026 | 28/10/2026 | [Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html) · [Pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html) |
| Thursday | Looking up a book across readers | 29/10/2026 | 29/10/2026 | [Global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) · [Read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) |
| Friday | Evaluating how much data a read examines | 30/10/2026 | 30/10/2026 | [Scan](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Scan.html) · [Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html) |

#### Monday · 26/10 · From a question to a primary key

I started with the question “Which books did this reader borrow this month?” The reader ID groups loans together. A normalized date followed by a loan ID gives each record a position within that group. Two books checked out on the same day can therefore have distinct keys.

#### Tuesday · 27/10 · Controlling changes to one item

I inserted two loans with the same date for different readers and changed one return date. Reading both records again checks that the intended key was used. For a duplicate loan I compared a plain write with a conditional write that protects an existing item from replacement.

#### Wednesday · 28/10 · Paging through loan history

I set a small read limit to force multiple pages. I passed the previous page’s `LastEvaluatedKey` as the next request’s `ExclusiveStartKey`, keeping the query condition unchanged. After combining the pages I compared the loan IDs with the original dataset to check for gaps and duplicates.

#### Thursday · 29/10 · Looking up a book across readers

When I know the book ID but not the reader, the base table partition key is inconvenient. I designed a GSI on `bookId`, listed the attributes needed for a history view and considered the storage cost of projecting them. I also planned for a new record taking time to appear in the index.

#### Friday · 30/10 · Evaluating how much data a read examines

I used the same question for both access methods and recorded items evaluated, items returned and page count separately. A filtered page can be empty and still have a continuation key. I stopped when that key was absent and compared the complete result sets.

### Week 4 Achievements

- I mapped three lookups to their keys. A single loan uses the full primary key, a reader’s history uses the base table and a book’s history uses the GSI.
- Two reads can return the same number of items while examining different numbers of records. I now check `ScannedCount` when comparing access patterns.
- I check pagination with two items per page. I pass the previous page’s `LastEvaluatedKey` as the next request’s `ExclusiveStartKey` and compare the combined loan IDs with the fixed sample to detect omissions or duplicates.

**Choosing a read operation for loan records**

| Scenario | Check |
| --- | --- |
| Read one loan | `GetItem` with `readerId` and `loanSK`. |
| October history | Use `Query` with the reader ID and the `2026-10` sort-key prefix. |
| Who borrowed B01? | `Query` the GSI with partition key `bookId=B01`. |

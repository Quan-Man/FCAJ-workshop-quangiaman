---
title: "Week 4 Worklog"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Use library loans to choose keys from real queries.
- Compare a single-item read, a query within one key group and a filtered scan.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | **From a question to a primary key**<br>I started with the question “Which books did this reader borrow this month?” The reader ID groups loans together. A normalized date followed by a loan ID gives each record a position within that group. Two books checked out on the same day can therefore have distinct keys. | 19/10/2026 | 19/10/2026 | [DynamoDB tutorial](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html)<br>[Data modeling with Amazon DynamoDB – Part 1](https://www.youtube.com/watch?v=fiP2e-g-r4g) (YouTube · AWS Events) |
| Tuesday | **Controlling changes to one item**<br>I inserted two loans with the same date for different readers and changed one return date. Reading both records again checks that the intended key was used. For a duplicate loan I compared a plain write with a conditional write that protects an existing item from replacement. | 20/10/2026 | 20/10/2026 | [DynamoDB tutorial](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html)<br>[Conditional writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Wednesday | **Paging through loan history**<br>I set a small read limit to force multiple pages. I passed the previous page’s `LastEvaluatedKey` as the next request’s `ExclusiveStartKey`, keeping the query condition unchanged. After combining the pages I compared the loan IDs with the original dataset to check for gaps and duplicates. | 21/10/2026 | 21/10/2026 | [Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html)<br>[Pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html) |
| Thursday | **Looking up a book across readers**<br>When I know the book ID but not the reader, the base table partition key is inconvenient. I designed a GSI on `bookId`, listed the attributes needed for a history view and considered the storage cost of projecting them. I also planned for a new record taking time to appear in the index. | 22/10/2026 | 22/10/2026 | [Global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)<br>[Read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) |
| Friday | **Evaluating how much data a read examines**<br>I used the same question for both access methods and recorded items evaluated, items returned and page count separately. A filtered page can be empty and still have a continuation key. I stopped when that key was absent and compared the complete result sets. | 23/10/2026 | 23/10/2026 | [Scan](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Scan.html)<br>[Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html) |

### Week 4 Achievements:

- I mapped three lookups to their keys. A single loan uses the full primary key, a reader’s history uses the base table and a book’s history uses the GSI.
- Two reads can return the same number of items while examining different numbers of records. I now check `ScannedCount` when comparing access patterns.

**Choosing a read operation for loan records**

| Scenario | Check |
| --- | --- |
| Read one loan | `GetItem` with `readerId` and `loanSK`. |
| October history | Use `Query` with the reader ID and the `2026-10` sort-key prefix. |
| Who borrowed B01? | `Query` the GSI with partition key `bookId=B01`. |

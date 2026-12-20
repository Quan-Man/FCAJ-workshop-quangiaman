---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Write a book lookup function with input checks and limited read permissions.
- Locate individual CloudWatch entries to distinguish validation problems, authorization failures and initialization time.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | **Defining the handler’s responsibilities**<br>I separated event parsing, validation and the database lookup. The validator accepts plain input, so I can exercise it without AWS permissions. A sample ID with surrounding whitespace helped me decide what to normalize before starting a lookup. | 26/10/2026 | 26/10/2026 | [First Lambda function](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html)<br>[Python handler](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html)<br>[Introduction to AWS Lambda](https://www.youtube.com/watch?v=eOBq__h4OJ4) (YouTube · Amazon Web Services) |
| Tuesday | **Building controlled test cases**<br>I used one valid event as a control and changed one field per copy. I tried zero, a string in place of a number and a whitespace-only book ID. For each rejected case, I added an expectation that validation should stop the function before any DynamoDB call. | 27/10/2026 | 27/10/2026 | [Python handler](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html)<br>[First Lambda function](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) |
| Wednesday | **Scoping a read-only function**<br>The handler only looks up a book by key, so I selected `dynamodb:GetItem` for the lab table ARN. Comparing that permission with `PutItem` and `Scan` clarified what the function actually needs. I moved the table name into an environment variable so the same logic can run against another test table. | 28/10/2026 | 28/10/2026 | [Execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)<br>[IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Thursday | **Locating the right invocation in CloudWatch**<br>I included the request ID in the log entries for the start and end of each branch. For closely spaced invocations I searched by ID. I reviewed duration, memory use and `Init Duration` when present, taking care not to draw performance conclusions from a single invocation. | 29/10/2026 | 29/10/2026 | [Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html)<br>[Lambda lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html) |
| Friday | **Isolating the cause of a failure**<br>I considered a valid event reaching a function that lacked read permission. My diagnostic order was the attached role, action, table name, Region and ARN. I kept the events with the source so I could reproduce the exercise during the API week without leaving the lab resources provisioned. | 30/10/2026 | 30/10/2026 | [Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html)<br>[Execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) |

### Week 5 Achievements:

- I saved a set of sample events and a request ID lookup procedure. The events let me replay the same inputs after editing the handler.
- I separated validation errors from IAM errors. For a permission failure, I compare the action and resource ARN in the error with the function’s policy.

**Function behaviour to verify**

| Scenario | Check |
| --- | --- |
| Blank book ID | Stop during input validation before calling the database. |
| Book missing | The read is valid but no item exists. Return a specific application response. |
| Missing GetItem permission | Find the invocation log and review the role. Keep ARNs and stack traces out of user responses. |

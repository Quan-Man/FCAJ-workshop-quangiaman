---
title: "Week 6 Worklog"
date: 2026-11-09
weight: 6
chapter: false
pre: " 1.6. "
---

### Week 6 Objectives

- Connect API Gateway, Lambda and DynamoDB for a sample book service.
- Trace a request across layers to locate failures in the browser, route, handler or table.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Separating route matching from data lookup | 09/11/2026 | 09/11/2026 | [HTTP API tutorial](https://docs.aws.amazon.com/apigateway/latest/developerguide/getting-started.html) · [Use Amazon API Gateway with AWS Lambda](https://www.youtube.com/watch?v=aH6S_UKxJ-M) (YouTube · Digital Cloud Training) |
| Tuesday | Reading a version 2.0 HTTP API event | 10/11/2026 | 10/11/2026 | [Lambda integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) · [Python handler](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html) |
| Wednesday | Checking the effect of each write | 11/11/2026 | 11/11/2026 | [CRUD API tutorial](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html) · [Conditional writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Thursday | Comparing two clients | 12/11/2026 | 12/11/2026 | [HTTP API CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) · [Lambda integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) |
| Friday | Packaging a repeatable test collection | 13/11/2026 | 13/11/2026 | [CRUD API tutorial](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html) · [Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |

#### Monday · 09/11 · Separating route matching from data lookup

I compared `GET /books/B01` with `GET /book/B01`. The second path tests a route mismatch in API Gateway. I then sent an unknown book ID to the valid route to see how two 404 responses can originate in different parts of the system.

#### Tuesday · 10/11 · Reading a version 2.0 HTTP API event

I located the method, path, parameters and JSON content in the event. For a request with a body, I checked whether decoding was needed before parsing JSON. I gave errors a consistent shape so the caller could display a useful message without receiving internal exception details.

#### Wednesday · 11/11 · Checking the effect of each write

I ran a create, read, update and delete sequence for a single book ID. After the update I compared fields that should change with those that should remain stable. After deletion I read the original key again to distinguish a deleted record from a row disappearing in a test interface.

#### Thursday · 12/11 · Comparing two clients

I sent the same payload from Postman and a browser and compared the method, headers and URL. If the browser only sent OPTIONS, I reviewed the origin and permitted headers first. If the main request was present, I moved on to the integration response and the function logs.

#### Friday · 13/11 · Packaging a repeatable test collection

I moved the base URL and book ID into Postman environment variables. Success cases use a fresh ID so they do not depend on yesterday’s data. Failure cases check both the HTTP status and the state of the record. I removed credentials and unnecessary internal addresses from the saved collection.

### Week 6 Achievements

- I built a Postman collection and mapped the route to its handler and database table. Each test includes an input and an expected response.
- When a request works in Postman but fails in a browser, I inspect the preflight response and CORS headers before changing the database logic.
- I added a read-back check after book creation. For a valid ID, the retrieved fields must match the submitted values. For a rejected request, I inspect both the response and the table to catch unintended writes.

**Book API test cases**

| Scenario | Check |
| --- | --- |
| `GET /books/B01` | With B01 present, expect 200 and the correct ID in the JSON response. |
| `GET /books/UNKNOWN` | Expect a 404 from the function after lookup. |
| `POST /books` without an ID | Expect 400 and no change to the number of test records. |

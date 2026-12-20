---
title: "Monitor and test the system"
weight: 9
chapter: false
pre: "<b>5.9. </b>"
---

- [Review CloudWatch Logs and Metrics](#cloudwatch)
- [Test System Functionality](#functional)
- [Review Security](#security)

### Review CloudWatch Logs and Metrics {#cloudwatch}

Open Amazon CloudWatch in the AWS Region where your Lambda functions run. For each function, compare the logs and metrics for the same test period.

#### CloudWatch Logs

Under **Management Log → Log groups**, select the function's log group and open the corresponding log stream. Check the execution time, results, and any errors against the request you sent.

![Log groups](image.png)
![Processing logs for a single report](image-1.png)

![Example outside the summary below. START, END and REPORT entries for /aws/lambda/lostlink-reports share a RequestId for each invocation.](image-23.png)

*Example outside the summary below. START, END and REPORT entries for /aws/lambda/lostlink-reports share a RequestId for each invocation.*

During **December 16-19, 2026 (UTC)**, CloudWatch Logs collected **262 `REPORT` entries** across 7 Lambda functions. Each row below summarizes the entries for one function during that period.

| Function name | REPORT entries | Maximum duration (ms) | Max Memory Used (MB) |
| --- | ---: | ---: | ---: |
| `lostlink-app-api` | 16 | 966.94 | 94 |
| `lost-link-report-sync` | 43 | 699.36 | 135 |
| `lost-link-processing-v2` | 44 | 6684.83 | 110 |
| `lost-link-search-text` | 99 | 3708.11 | 123 |
| `lost-link-search-image` | 7 | 2913.54 | 96 |
| `lost-link-automatic-matching` | 32 | 1735.32 | 93 |
| `lost-link-ws-notification` | 21 | 843.71 | 96 |

**Interpreting the data** — The figure 262 counts `REPORT` entries. It does not tell you how many independent tests ran or how many passed.

During the same period, the logs showed **2** `Runtime.UserCodeSyntaxError` entries for `lost-link-search-image` and **3** for `lost-link-ws-notification`. This error no longer appeared in subsequent entries. To confirm that each function worked as expected, compare the test inputs, responses, and resulting data.

#### CloudWatch Metrics

Go to **Metrics → Classic metrics → Browse** and search for Lambda. Use the following metrics to assess each function's activity.

| Lambda metric | What to check during the test period |
| --- | --- |
| Invocations | How many times the function ran. |
| Errors | The number of errors and the corresponding log entries. |
| Duration | How long the function took to run. |
| Throttles | Whether Lambda throttled any invocation requests. |

![Example metrics for the Report API](image-2.png)

### Test System Functionality {#functional}

Run the following scenarios in order using your team's actual data. After each step, record the Pass/Fail result and capture a screenshot as evidence.

#### Test Lambda Functions {#lambda-tests}

Test each Lambda function independently before connecting it to a trigger or an API. Check both the return value and any changes to the data.

1. Open the function you configured in [Section 5.5](../5.5-lambda/) and select **Test**.
2. Create a test event using a real JSON payload for that function, then select **Test**.
3. Check the **Execution result**, status code, and response. Use the execution time to match the **Execution Logs** with the entries in [CloudWatch Logs](#cloudwatch).
4. Verify the data the function read or wrote. Redact sensitive information before saving the test event and execution results. Repeat these steps for the remaining functions.

#### Test the Website {#website}

1. Open the hosting URL.
![LostLink home page before sign-in](image-3.png)
2. Check the home page layout.
![User home page](image-7.png)
3. Check navigation between pages.
![Admin home page](image-4.png)
![Admin dashboard for managing users](image-5.png)
![Admin dashboard for managing reports](image-6.png)
![User page for managing reports](image-16.png)
![Form for reporting a found item](image-11.png)
![Form for reporting a lost item](image-12.png)
![LOST report details](image-8.png)
![FOUND report details](image-9.png)
![Item claim details](image-10.png)
![Item claim details after form submission](image-13.png)
![User page for managing item claims](image-14.png)
![AI search page](image-15.png)
![User notifications page](image-17.png)

#### Test Business Workflows and AI Features

| Scenario | What to test |
| --- | --- |
| Cognito | Sign up, sign in, and check the redirects. Sign out at the end of the session. |
| LOST and FOUND | Upload an image and create a report for each report type. Check the API response and the stored data. |
| AI | Check the image description, classification, and embedding vector for the report. |
| Search | Run both text and image searches. Check whether the results match the item you are looking for. |
| Automatic Matching | Test matching in both directions, LOST → FOUND and FOUND → LOST. |
| WebSocket | If deployed, connect, send and receive notifications, verify that only the intended, authorized recipient receives them, then disconnect. |
| Error handling | Compare browser errors with API responses and Lambda logs. |
| End-to-End | Sign in → submit a report → process it with AI → find matches → send a notification if applicable → view the results. |

**Check LOST and FOUND data.** The examples below use different resource names from Section 5.2. During testing, look up the same report ID in DynamoDB and S3.

![Check report IDs and item categories in the lostfound-dev-Reports DynamoDB table.](image-21.png)

*Check report IDs and item categories in the lostfound-dev-Reports DynamoDB table.*

![Report folders and the demo-A folder under reports/ in Amazon S3.](image-22.png)

*Report folders and the demo-A folder under reports/ in Amazon S3.*

### Review Security {#security}

| Scope | What to review |
| --- | --- |
| IAM | Compare each execution role's permissions with the resources its Lambda function uses. |
| Cognito | Check authentication, callbacks, and sign-out redirects. |
| HTTP API | Compare the [JWT test results](../5.7-api-gateway/5.7.2-authentication-cors/#jwt) for requests with and without a token. Check [CORS and preflight requests](../5.7-api-gateway/5.7.2-authentication-cors/#cors) from the Amplify origin. |
| WebSocket | If deployed, review [CUSTOM authorization on $connect](../5.7-api-gateway/5.7.2-authentication-cors/#connect) and the permissions required to receive notifications. |
| Source code | Check the code, logs, and screenshots for sensitive information. |

![Example Permissions tab for lostlink-api-lambda-role. For the review, select the execution role listed in Section 5.3.](image-34.png)

*Example Permissions tab for lostlink-api-lambda-role. For the review, select the execution role listed in Section 5.3.*

![Routes in lostlink-http-api for checking the HTTP method and path during JWT tests.](image-35.png)

*Routes in lostlink-http-api for checking the HTTP method and path during JWT tests.*

![User management routes in lost-link-admin-api. The route list alone does not establish access permissions.](image-36.png)

*User management routes in lost-link-admin-api. The route list alone does not establish access permissions.*

#### Test S3 Bucket Security {#s3-security}

The Amazon S3 security test verifies that images are inaccessible to the public. Access to objects should require either the appropriate IAM permissions or a valid presigned URL issued by the system.

Check **Block all public access** before testing both access methods. Record the name of the test object.

1. Open the S3 bucket you created in Section [5.2.1](../5.2-storage-and-database/5.2.1-s3-bucket/).

   ![Block all public access is on for the example bucket lostfound-dev-images-abc123.](image-37.png)

   *Block all public access is on for the example bucket lostfound-dev-images-abc123.*

2. Upload a test image.
3. Review the object details.
4. Copy the object URL.

   ![The Object URL field for vi-demo.jpg under reports/demo-A/R001/.](image-38.png)

   *The Object URL field for vi-demo.jpg under reports/demo-A/R001/.*

5. Open the object URL in a browser session without permission to access the object.
6. Verify that Amazon S3 returns `AccessDenied`.

   ![S3 returns AccessDenied when the object URL for vi-demo.jpg is opened directly in an InPrivate window.](image-39.png)

   *S3 returns AccessDenied when the object URL for vi-demo.jpg is opened directly in an InPrivate window.*

7. After creating the Lambda function in Section [5.5](../5.5-lambda/), test S3 access using the function's IAM execution role.
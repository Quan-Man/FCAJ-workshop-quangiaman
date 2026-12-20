---
title: "Create and Configure Lambda Functions"
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

### Deployment configuration

LostLink uses 20 Lambda functions in Asia Pacific (Sydney) (`ap-southeast-2`). All functions use the `x86_64` architecture and share a total of [16 IAM execution roles](../5.3-iam/).

#### Backend and business logic

| **Function name** | **Runtime** | **Memory (MB)** | **Timeout (s)** | **Execution Role** |
| --- | --- | ---: | ---: | --- |
| `lostlink-app-api` | Python 3.12 | 128 | 10 | `LostLinkAppRole-lostlink-app-api` |
| `lostlink-app-reports` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-reports` |
| `lostlink-app-report-images` | Python 3.13 | 512 | 20 | `LostLinkAppRole-lostlink-app-report-images` |
| `lostlink-app-claims` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-claims` |
| `lostlink-app-claim-actions` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-claim-actions` |
| `lostlink-app-close-report` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-close-report` |
| `lostlink-app-confirm-handover` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-confirm-handover` |
| `lostlink-app-me` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-me` |

#### Data synchronization, AI processing and search

| **Function name** | **Runtime** | **Memory (MB)** | **Timeout (s)** | **Execution Role** |
| --- | --- | ---: | ---: | --- |
| `lost-link-report-sync` | Python 3.13 | 512 | 60 | `LostLinkReportSyncRole` |
| `lost-link-processing-v2` | Python 3.13 | 512 | 150 | `PowerUser-lambda-1` |
| `lost-link-index-image` | Python 3.13 | 128 | 30 | `PowerUserRole` |
| `lost-link-search-text` | Python 3.13 | 256 | 25 | `PowerUser-lambda-2` |
| `lost-link-search-image` | Python 3.13 | 128 | 30 | `PowerUser-lambda-1` |
| `lost-link-automatic-matching` | Python 3.13 | 256 | 60 | `PowerUser-lambda-2` |
| `lost-link-ui-reports` | Python 3.13 | 256 | 25 | `PowerUser-lambda-2` |
| `lost-link-ui-matches` | Python 3.13 | 256 | 15 | `PowerUser-lambda-2` |

#### Connections and notifications

| **Function name** | **Runtime** | **Memory (MB)** | **Timeout (s)** | **Execution Role** |
| --- | --- | ---: | ---: | --- |
| `lost-link-ws-connections` | Python 3.13 | 256 | 30 | `LostLinkWsConnectionsRole` |
| `lost-link-ws-notification` | Python 3.15 | 256 | 30 | `LostLinkWsNotificationRole` |
| `lost-link-ws-ticket` | Python 3.13 | 256 | 15 | `LostLinkWsTicketLambdaRole` |
| `lost-link-notification-api` | Python 3.13 | 256 | 15 | `LostLinkNotificationApiRole` |

#### Deployment packages and handlers

All 20 Lambda functions use ZIP deployment packages without Lambda layers.

19 functions use the `lambda_function.lambda_handler` handler. Only `lostlink-app-report-images` uses `images.lambda_handler`.

### Create Lambda functions

1. Open AWS Lambda.
2. Choose **Functions → Create function**.
3. Select **Author from scratch**.
4. Enter the function name from the deployment tables.
5. Select the corresponding runtime.
6. Set **Architecture** to `x86_64`.
7. Under **Execution role**, select **Use an existing role** and choose the listed IAM execution role.
8. Choose **Create function**.
9. Under **Configuration → General configuration**, choose **Edit**.
10. Set memory and timeout according to the deployment tables.
11. Choose **Save**.
12. Repeat for the remaining functions.

### Update Lambda source code

Deploy the backend, AI processing and notification code from the LostLink repository.

1. Select the function to deploy.
2. Open the **Code** tab.
3. Prepare the source code and dependencies for this function.
4. Update the code directly or upload the ZIP package according to the function’s packaging method.
5. In **Runtime settings**, check the handler against the deployment configuration.
6. Deploy the code.
7. Verify the deployment result.
8. Repeat for the remaining functions.

For each Lambda function, check the source path, dependencies and packaging method. After deployment, compare the deployed code with the selected repository revision.

### Configure environment variables

Environment variables provide runtime configuration and connection details for AWS resources.

15 functions use environment variables. The remaining 5 have none configured.

#### Backend and business logic

| **Lambda Function** | **Key** | **Value** |
| --- | --- | --- |
| `lostlink-app-api` | `ACTIVITY_TABLE` | `lostfound-app-Activity` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |
| | `S3_BUCKET_NAME` | `lostfound-app-images-143795941068` |
| | `PRESIGNED_URL_EXPIRATION` | `300` |
| `lostlink-app-reports` | `ACTIVITY_TABLE` | `lostfound-app-Activity` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |
| `lostlink-app-report-images` | `ACTIVITY_TABLE` | `lostfound-app-Activity` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |
| | `IMAGES_BUCKET` | `lostfound-app-images-143795941068` |
| `lostlink-app-claims` and `lostlink-app-claim-actions` | `ACTIVITY_TABLE` | `lostfound-app-Activity` |
| | `CLAIMS_TABLE` | `lostfound-app-Claims` |
| | `MATCHES_TABLE` | `lostfound-app-Matches` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |
| `lostlink-app-close-report` | `REPORTS_TABLE` | `lostfound-app-Reports` |
| `lostlink-app-confirm-handover` | `CLAIMS_TABLE` | `lostfound-app-Claims` |
| | `MATCHES_TABLE` | `lostfound-app-Matches` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |
| `lostlink-app-me` | `ACTIVITY_TABLE` | `lostfound-app-Activity` |
| | `CLAIMS_TABLE` | `lostfound-app-Claims` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |

#### Data synchronization and AI processing

| **Lambda Function** | **Key** | **Value** |
| --- | --- | --- |
| `lost-link-report-sync` | `DRY_RUN` | `false` |
| | `SOURCE_ACCOUNT` | `143795941068` |
| | `SOURCE_BUCKET` | `lostfound-app-images-143795941068` |
| | `SOURCE_STREAM_ARN` | `arn:aws:dynamodb:ap-southeast-2:143795941068:table/lostfound-app-Reports/stream/2026-12-19T14:52:54.281` |
| | `TARGET_BUCKET` | `lost-link-data` |
| | `TARGET_TABLE` | `lost-link-ai-processing-lab` |
| `lost-link-search-text` | `AI_DEMO_ALLOWED_SUB` | User identifier (redacted) |
| | `MIN_IMAGE_SIMILARITY` | `0.65` |
| | `MIN_TEXT_SIMILARITY` | `0.30` |
| `lost-link-automatic-matching` | `MATCH_THRESHOLD` | `0.40` |
| `lost-link-ui-matches` and `lost-link-ui-reports` | `AI_DEMO_ALLOWED_SUB` | User identifier (redacted) |

#### Connections and notifications

| **Lambda Function** | **Key** | **Value** |
| --- | --- | --- |
| `lost-link-ws-notification` | `CALLBACK_URL` | `https://0697y83j2a.execute-api.ap-southeast-2.amazonaws.com/production` |
| | `CONNECTIONS_TABLE` | `lost-link-ws-connections-lab` |
| | `MATCHES_TABLE` | `lost-link-matches-lab` |
| | `NOTIFICATIONS_TABLE` | `lost-link-notifications` |
| | `REPORTS_TABLE` | `lost-link-ai-processing-lab` |
| `lost-link-notification-api` | `COGNITO_CLIENT_ID` | `3k3bvablebclrr59ht207qe8kq` |
| | `COGNITO_ISSUER` | `https://cognito-idp.ap-southeast-2.amazonaws.com/ap-southeast-2_QQNI6E8eK` |
| | `COGNITO_REGION` | `ap-southeast-2` |
| | `NOTIFICATIONS_TABLE` | `lost-link-notifications` |

#### Functions without environment variables

- `lost-link-search-image`
- `lost-link-processing-v2`
- `lost-link-index-image`
- `lost-link-ws-connections`
- `lost-link-ws-ticket`

#### Configuration steps

1. Select the function in AWS Lambda.
2. Choose **Configuration → Environment variables**.
3. Choose **Edit**.
4. Choose **Add environment variable**.
5. Enter the keys and values from the corresponding table.
6. Choose **Save**.
7. Review the saved environment variables.
8. Repeat for each remaining function that uses environment variables.

When redeploying, use the resource names, AWS account ID, ARNs, user pool ID, app client ID and endpoints from the new environment.

- Update `SOURCE_STREAM_ARN` after enabling DynamoDB Streams.
- Set `CALLBACK_URL` to the HTTPS endpoint after configuring the WebSocket API and stage in Amazon API Gateway.
- Use the user identifier required by the deployed code for `AI_DEMO_ALLOWED_SUB`. Keep this value private.

After configuration, [test the Lambda functions in section 5.9](../5.9-monitoring-and-testing/#lambda-tests).

### Deployment screenshots

#### Create a Lambda function

![Create a Lambda function](../../images/5-workshop/5.5/lambda-create-function.png)

#### Memory and timeout

![Memory and timeout](../../images/5-workshop/5.5/lambda-general-configuration.png)

#### Lambda source code

![Lambda source code](../../images/5-workshop/5.5/lambda-code-source.png)

#### Runtime and handler

![Runtime and handler](../../images/5-workshop/5.5/lambda-runtime-handler.png)

#### Environment variables

![Environment variables](../../images/5-workshop/5.5/lambda-environment-variables.png)

#### LostLink Lambda functions

![LostLink Lambda functions](../../images/5-workshop/5.5/lambda-functions-list.png)

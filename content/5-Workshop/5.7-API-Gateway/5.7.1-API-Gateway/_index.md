---
title: "Creating and Configuring API Gateway"
weight: 1
chapter: false
pre: "<b>5.7.1. </b>"
---

### 1. Select or create an HTTP API {#http-api}

1. Open **AWS Console → API Gateway → APIs** and select the Region. In Sydney, the API name is `lostlink-http-api`, the ID is `7xkx679s4k`, and the stage is `$default`.
2. If the LostLink HTTP API already exists, open it and review **Routes**, **Integrations**, and **Stages**. Keep the same endpoint so the frontend can continue using the deployed features.
3. Choose **Create API → HTTP API → Build**. Enter a name, such as `lostlink-http-api`. Choose **Add integration → Lambda** and select the function that retrieves reports (example name `lostlink-reports`) as your first integration.
4. In the wizard’s route settings, select the **GET** method and the **/reports** path so members can list reports. Check that the route suggested by the console matches the handler code. If you use a dedicated lab stage, you can turn off **Auto-deploy** and deploy for the first time after attaching the authorizer. Choose **Review and create → Create**.
5. On the API page, record the **API ID**, **Region**, and **Stage** you selected. You will copy the exact invoke URL from the stage in step 4 below.

### 2. Attach the Lambda integration {#integrations}

Open **Integrations → Manage integrations → Create**. Select **Lambda function**, the Region, and the actual function name. Use **payload format version 2.0** for the workshop handlers. This version provides the `routeKey`, `pathParameters`, and `requestContext.authorizer.jwt.claims` fields that the Lambda functions use.
For example, the following two actions use the same path but invoke different Lambda functions.

- **View reports.** Under **Integrations → Attach integrations to routes**, select `GET /reports`, choose the function that retrieves reports (example name `lostlink-reports`), and select **Attach integration**. This function also handles requests to view or edit a single report.
- **Report a lost or found item.** Select `POST /reports`, attach the function that creates reports (example name `lostlink-reports`), and save.

When the console offers to grant permission to invoke Lambda, allow it to add the permission. Under **Lambda → Configuration → Permissions → Resource-based policy**, check that API Gateway has `lambda:InvokeFunction` permission for the corresponding function.

![The POST /reports route is connected to the Lambda function that creates reports.](images/lien-ket-tao-bai.png)

*Figure 5.7-1. The POST /reports route is connected to the Lambda function that creates reports.*

### 3. Create routes {#routes}

Under **Routes → Create**, select the method and enter the path exactly as shown. Match the capitalization and parameter names inside braces, such as `{reportId}`. Select each route and attach its integration and [JWT authorizer](../5.7.2-authentication-cors/#jwt). The tables below group the 20 routes by user action. The last column gives the example Lambda function name to look up in the console. When writing the report, check the deployed routes under **Routes** for the correct API.

#### Report a lost or found item

| Action | Method | Path | Example Lambda function |
| --- | --- | --- | --- |
| A member creates a report for a lost item (LOST) or a found item (FOUND) | POST | `/reports` | `lostlink-reports` |

#### Attach and view report images

| Action | Method | Path | Example Lambda function |
| --- | --- | --- | --- |
| The report owner requests a URL to upload an image to Amazon S3 | POST | `/reports/{reportId}/uploads` | `lostlink-report-images` |
| The report owner confirms the upload to attach the image to the report | POST | `/reports/{reportId}/images/confirm` | `lostlink-report-images` |
| A member requests a temporary URL to view a report image | GET | `/reports/{reportId}/images/{imageId}/url` | `lostlink-report-images` |

#### Find and edit reports

| Action | Method | Path | Example Lambda function |
| --- | --- | --- | --- |
| A member lists reports by type: lost or found | GET | `/reports` | `lostlink-reports` |
| A member opens the details of a report | GET | `/reports/{reportId}` | `lostlink-reports` |
| The report owner updates the details while the report is open | PATCH | `/reports/{reportId}` | `lostlink-reports` |

#### Submit and view claims

| Action | Method | Path | Example Lambda function |
| --- | --- | --- | --- |
| A person claiming an item submits a claim with answers to the verification questions | POST | `/reports/{reportId}/claims` | `lostlink-claims` |
| The report owner views claims submitted for their report | GET | `/reports/{reportId}/claims` | `lostlink-claims` |
| The report owner or claimant views the claim details and verification answers | GET | `/claims/{claimId}` | `lostlink-claims` |

#### Accept, reject, or cancel a claim

| Action | Method | Path | Example Lambda function |
| --- | --- | --- | --- |
| The report owner accepts a claim so both parties can proceed with the handover | POST | `/claims/{claimId}/accept` | `lostlink-claim-actions` |
| The report owner rejects a claim | POST | `/claims/{claimId}/reject` | `lostlink-claim-actions` |
| The claimant cancels their own claim | POST | `/claims/{claimId}/cancel` | `lostlink-claim-actions` |

#### Confirm the handover on both sides

| Action | Method | Path | Example Lambda function |
| --- | --- | --- | --- |
| The report owner and the recipient each confirm their side of the handover | POST | `/matches/{matchId}/confirm` | `lostlink-confirm-handover` |

#### Close a report

| Action | Method | Path | Example Lambda function |
| --- | --- | --- | --- |
| The report owner closes an open report and records the reason | POST | `/reports/{reportId}/close` | `lostlink-close-report` |

#### Personal notifications, history, and content

| Action | Method | Path | Example Lambda function |
| --- | --- | --- | --- |
| A member views their notifications | GET | `/me/notifications` | `lostlink-me` |
| The recipient marks a notification as read | PATCH | `/me/notifications/{notificationId}` | `lostlink-me` |
| A member views their activity history | GET | `/me/history` | `lostlink-me` |
| A member views the reports they have posted | GET | `/me/reports` | `lostlink-me` |
| A member views the claims they have submitted | GET | `/me/claims` | `lostlink-me` |

Under **Routes**, enter `/reports`. When **calling the API** to list reports, add the query string `?type=FOUND` or `?type=LOST` to filter for found or lost items. For routes with a path parameter, replace `{reportId}` with the actual ID returned when the report was created. To attach an image, the frontend requests an upload URL through the HTTP API, sends the file directly to Amazon S3 using the presigned URL, and calls the confirmation route to attach the image to the report.

![All routes are connected to their respective Lambda functions](image-1.png)
![All routes are connected to their respective Lambda functions](image-2.png)

### 4. Deploy the stage and check the URL {#stage}

1. Finish [configuring authentication and CORS](../5.7.2-authentication-cors/) for the routes you are deploying.
2. Open **Stages** and select your team’s stage. If **Auto-deploy** is off, choose **Deploy** and select the correct stage. If it is on, check the deployment status after making changes.
3. Copy the **Invoke URL** into the Postman environment variable `baseUrl`. The `$default` stage uses the base URL, for example `https://<api-id>.execute-api.<region>.amazonaws.com`. A stage named `dev` uses a URL ending in `/dev`.
4. Create a **GET** request to `{{baseUrl}}/reports?type=FOUND`. Send it once with a token and once without, following the [test cases](../5.7.2-authentication-cors/#test). To test a member’s notification inbox, use their access token to call `GET {{baseUrl}}/me/notifications` after deploying the Lambda function that serves the signed-in account.

![The LostLink $default stage shows the invoke URL and automatic deployment status.](images/stage-mac-dinh.png)

*Figure 5.7-2. The LostLink $default stage shows the invoke URL and automatic deployment status.*

### Code Implementation · Handling report creation requests from API Gateway in Lambda {#code-tao-bai}

When a member reports a found item, the frontend sends `POST /reports`. API Gateway validates the access token for this route and forwards the event to the Lambda function selected in Figure 5.7-1. The two Python excerpts below come from the report creation function in the LostLink lab materials.

**Identify the route and the report owner.** With payload version 2.0, Lambda reads the method and path from `routeKey`, then retrieves the account identifier `sub` from the authentication claims forwarded by API Gateway.

```python
def lambda_handler(event, context):
    request_id = getattr(context, "aws_request_id", "unknown")
    if event.get("routeKey") != "POST /reports":
        return response(404, {"message": "Route chưa được triển khai trong mã mẫu."})
    claims = event.get("requestContext", {}).get("authorizer", {}).get("jwt", {}).get("claims", {})
    user_id = claims.get("sub")
    if not isinstance(user_id, str) or not user_id or claims.get("token_use") != "access":
        return response(401, {"message": "Yêu cầu Cognito access token hợp lệ."})
```

**Save the report and return the result.** The middle of the function reads JSON from `event["body"]`, validates the fields, generates a new `reportId`, and builds the `item` record. The `ownerId` field takes its value from `user_id` above. A new report has the status `OPEN`. The final part of the same function handles the write result as follows.

```python
    try:
        reports.put_item(Item=item, ConditionExpression="attribute_not_exists(reportId)")
    except ClientError as exc:
        error_code = exc.response.get("Error", {}).get("Code", "Unknown")
        logger.error("create_report_failed request_id=%s code=%s", request_id, error_code)
        return response(500, {"message": "Không thể tạo bài đăng.", "requestId": request_id})
    logger.info("report_created request_id=%s report_id=%s", request_id, report_id)
    return response(201, item)
```

The `response` function packages the HTTP status code and JSON body in the Lambda proxy response format. API Gateway uses `statusCode` as the HTTP status displayed in Postman.

```python
def response(status, body):
    return {
        "statusCode": status,
        "headers": {"Content-Type": "application/json; charset=utf-8"},
        "body": json.dumps(body, ensure_ascii=False),
    }
```

After DynamoDB saves the report, the caller receives `201 Created` and the `reportId`. If a request to a protected route is missing its token, API Gateway returns `401` before invoking Lambda. The `token_use` check handles the case where the event reaches Lambda but the account information is unsuitable. [Compare the two Postman responses](../5.7.2-authentication-cors/#ket-qua-tao-bai).

### 5. WebSocket notifications for matching results {#websocket}

Members can open their notification inbox over HTTP with `GET /me/notifications`. If you also need to push matching results to an open browser, prepare the connection and disconnection Lambda functions and the component that sends events before starting this section. The available records do not confirm that the WebSocket endpoint is running.

1. Under **API Gateway → Create API → WebSocket API → Build**, enter the API name. Choose a route selection expression that matches the frontend message format. For example, `$request.body.action` reads the JSON `action` field to select a custom route.
2. Create `$connect` and `$disconnect`. Attach the connection Lambda function to store the mapping between the authenticated user and `requestContext.connectionId`. Attach the disconnection Lambda function to remove the mapping.
3. Configure [authentication for $connect](../5.7.2-authentication-cors/#connect). Deploy the API to the WebSocket stage, then copy the **WebSocket URL** in the form `wss://<api-id>.execute-api.<region>.amazonaws.com/<stage>`.
4. When a match is found, the sending component looks up the recipient’s connection ID and calls `post_to_connection` through the API Gateway Management API using the stage’s HTTPS endpoint. Its role needs `execute-api:ManageConnections` permission for connections on that API and stage.
5. Connect with a test account, generate a matching event, and verify that the intended recipient’s client receives the message. Disconnect and check that the mapping has been removed. Record the connection and event delivery results separately.
---
title: "Configuring Authentication and CORS"
weight: 2
chapter: false
pre: "<b>5.7.2. </b>"
---

When React calls the API from a different origin, two checks take place. API Gateway uses a JWT authorizer to validate the signed-in user’s access token. The browser checks the CORS response to decide whether the frontend can read the returned data. You can test JWT authentication in Postman first, then test CORS from the React frontend.

### 1. Attach a Cognito JWT authorizer to HTTP routes {#jwt}

1. Open **Amazon Cognito → User pools** and select the pool the frontend uses for sign-in. Record the pool’s issuer (the `iss` value) and the application’s **App client ID**. The standard issuer URL has the form `https://cognito-idp.<region>.amazonaws.com/<user-pool-id>`. Use the Region of the **User Pool**. The Amplify sign-in domain or Cognito Hosted UI domain serves a different purpose.
2. Open **API Gateway → APIs → LostLink HTTP API → Authorization**. Under **Manage authorizers**, choose **Create** or open the existing JWT authorizer.
3. Fill in the fields below, save, and choose **Attach authorizers to routes**. Select each method and path in the [list of LostLink routes by feature](../5.7.1-api-gateway/#routes), attach the authorizer, and verify its name on the route.

| Field | Workshop value |
| --- | --- |
| Authorizer type | `JWT` |
| Name | For example, `lostlink-cognito-jwt` |
| Identity source | `$request.header.Authorization` |
| Issuer URL | The exact `iss` value for the user pool in use |
| Audience | For a standard Cognito access token without an `aud` claim, enter the app client ID that matches `client_id`. If the token contains `aud`, configure the audience to match that value |

4. Apply the changes to the [HTTP API stage](../5.7.1-api-gateway/#stage). In Postman, choose **Authorization → Bearer Token** and enter an unexpired **access token**. Postman adds the `Bearer` prefix automatically.
5. With Lambda proxy payload version 2.0, the authenticated account ID is available at `event["requestContext"]["authorizer"]["jwt"]["claims"]["sub"]`. When a member opens their activity history, the Lambda function uses `sub` to retrieve that account’s activities. When a member edits a report, the report handler compares `sub` with the report owner’s ID before applying the update. [AWS · How a JWT authorizer validates tokens and scopes](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)

![JWT authorizer configuration showing the token source, Cognito issuer, and audience.](images/cau-hinh-jwt.png)

*Figure 5.7-3. JWT authorizer configuration showing the token source, Cognito issuer, and audience.*

![The JWT authorizer is attached to the POST /reports route.](images/xac-thuc-tao-bai.png)

*Figure 5.7-4. The JWT authorizer is attached to the POST /reports route.*

![JWT authorizer attached to all routes, text view](image.png)
![JWT authorizer attached to all routes](image-1.png)

*Figure 5.7-5. The JWT authorizer is attached to all routes.*

### 2. Configure CORS for the browser {#cors}

1. Open the frontend and get its **origin** by running `window.location.origin` in the DevTools console. During development, use the origin Vite is actually serving, for example `http://localhost:5173`. For a hosted deployment, use the origin of the Amplify branch you are testing. Earlier records list `https://lostlink-frontend.amplify.app`. Check the address you are using before adding it.
2. Under **API Gateway → HTTP API → CORS → Configure**, enter the following values for the deployed routes.

| Field | Example setting |
| --- | --- |
| Allow origins | Enter each origin separately, including its scheme, hostname, and port if applicable. Omit the path and trailing `/` |
| Allow methods | `GET`, `POST`, `PATCH`, `OPTIONS` |
| Allow headers | `Authorization`, `Content-Type` |
| Allow credentials | Leave this off for the workshop flow, which sends a bearer token in a header |
| Max age | Optional. For the lab, you can use 300 seconds so the browser caches the preflight result |

3. Save the settings and apply them to the stage. An HTTP API with CORS configured handles preflight requests for explicitly defined routes. If the API also has a `$default` **route** with an authorizer, add `OPTIONS /{proxy+}` with an integration and set authorization to `NONE` so preflight requests reach the correct route. A **stage** named `$default` does not, by itself, require this additional step.
4. If attaching an image fails, open **DevTools → Network** to see which request failed. The request for an upload URL goes to API Gateway and uses the CORS settings you just configured. The request that uploads the image to Amazon S3 uses the settings under **S3 → Buckets → [image bucket] → Permissions → Cross-origin resource sharing (CORS)**.

### Code Implementation · Submitting a report from the React frontend {#code-gui-bai}

This JavaScript example implements the **Submit report** action. The frontend passes the stage’s invoke URL, the session’s access token, and the form data. The function returns the newly created report so the frontend can use `reportId` to open its details page.

```javascript
async function createReport(baseUrl, accessToken, report) {
  const url = baseUrl.replace(/\/$/, "") + "/reports";
  const response = await fetch(url, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${accessToken}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify(report)
  });
  const result = await response.json();
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${result.message ?? "Gửi bài thất bại"}`);
  }
  return result;
}
```

The form submits six fields: `type`, `title`, `description`, `category`, `location`, and `occurredAt`. When the page and the API have different origins, the browser checks whether CORS allows the `POST` method and the `Authorization` and `Content-Type` headers. You can see the `OPTIONS` request in **DevTools → Network** when the preflight result is not already cached.

### 3. Test and record the results {#test}

In Postman, set the `baseUrl` variable to the stage’s invoke URL and store the access token in a local variable. Use lab data. Compare your observations with the **expected results** below.

| Test case | Procedure | What to record |
| --- | --- | --- |
| 1 · Missing token | For `GET {{baseUrl}}/reports?type=FOUND`, select **No Auth** and remove any manually entered Authorization header | `401` on the route protected by the JWT authorizer |
| 2 · Valid token | Send the request to the same URL with **Bearer Token** selected | `200` and a list of reports. An empty list is valid if there are no matching reports |
| 3 · Preflight | Send an `OPTIONS` request as shown below, without a token | A 2xx response with headers allowing the requested origin, method, and headers |
| 4 · From React | Sign in from the correct origin, open **F12 → Network**, and open the list of FOUND reports | The GET request succeeds and the frontend can read the result. The browser may have cached the preflight result |
| 5 · Origin outside the allowlist | Repeat test 3 with an origin that has not been configured, such as `https://example.invalid` | No `Access-Control-Allow-Origin` value allows this origin. The browser blocks the frontend at that origin from reading the response |

#### Results of testing report creation {#ket-qua-tao-bai}

The following two screenshots show the same `POST /reports` route in the lab. Without a token, Postman received `401`. With a signed-in account and a valid found item report, the response included `201`, `type = FOUND`, `reportId`, and `status = OPEN`. To repeat the test, select **Body → raw → JSON** and use the example below with the date and time the item was found in your test case.

```json
{
  "type": "FOUND",
  "title": "Nhặt được ví tại thư viện",
  "description": "Nhặt được một chiếc ví ở quầy mượn sách.",
  "category": "WALLET",
  "location": "Thư viện khu A",
  "occurredAt": "2026-12-14T09:00:00+07:00"
}
```

![Postman receives 401 Unauthorized when POST /reports is sent without an access token.](images/tao-bai-401.png)

*Figure 5.7-5. Postman receives 401 Unauthorized when POST /reports is sent without an access token.*

![Postman receives 201 Created, the report ID, and the OPEN status when a found item is reported.](images/tao-bai-201.png)

*Figure 5.7-6. Postman receives 201 Created, the report ID, and the OPEN status when a found item is reported.*

**Test the preflight request with PowerShell on Windows.** Enter the actual stage URL and origin, then run the three lines below. Use `curl.exe` to display both the status and the headers.

```powershell
$baseUrl = "https://<api-id>.execute-api.<region>.amazonaws.com"
$origin = "http://localhost:5173"
curl.exe -i -X OPTIONS "$baseUrl/reports?type=FOUND" -H "Origin: $origin" -H "Access-Control-Request-Method: GET" -H "Access-Control-Request-Headers: authorization"
```

In the response, compare `Access-Control-Allow-Origin` with `$origin`. Check that `Access-Control-Allow-Methods` includes `GET` and that `Access-Control-Allow-Headers` includes `authorization`. Postman and curl show the raw headers. Testing in React confirms that the browser lets the application read the data.

| Symptom | What to check next |
| --- | --- |
| `401` even after sign-in | Check that the access token is still valid, Postman sends exactly one Bearer prefix, the issuer and audience match, and the updated route is deployed to the correct stage |
| `403` with a valid token | Check the scope required by the route and the user’s permissions for the action, such as the report owner’s permission to edit a report |
| `404` on the list route | Check the stage in the invoke URL and the deployed method and path. A named stage appears only once in the URL |
| `5xx` | Check that the integration points to the correct Lambda function, then check invoke permissions, payload version 2.0, and the Lambda logs for the time of the request |
| Postman returns `200` but the browser reports a CORS error | Compare the actual origin with the configured origin. In Network, open the OPTIONS request and check the method, headers, and destination hostname |

### 4. Authenticate WebSocket connections at $connect {#connect}

1. Open **WebSocket API → Authorizers** and select or create a **Lambda REQUEST authorizer**. Choose the Lambda function that verifies identity and an identity source that matches how the client sends credentials during the handshake. For a browser client, check what the frontend supports before selecting the identity source.
2. Under **Routes → $connect**, select **CUSTOM** authorization, attach the authorizer, and save. Also check the `$connect` integration so the connection Lambda function receives the authenticated identity and stores the connection ID. The WebSocket authorizer runs when the connection opens.
3. Deploy to the **WebSocket stage**. Open a new connection with a test client using valid credentials, then try a new connection without credentials. Record the successful first connection and the rejection of the second. Test event delivery using the [matching workflow](../5.7.1-api-gateway/#websocket) before concluding that real-time notifications work.

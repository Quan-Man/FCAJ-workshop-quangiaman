---
title: "Configure Amazon API Gateway"
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

In LostLink, when a member opens the list of found items, the frontend sends `GET /reports?type=FOUND`. Amazon API Gateway selects the `GET /reports` route, validates the token issued by Amazon Cognito, and forwards the request to the Lambda function that retrieves the reports. When a member posts a new report, the same `/reports` path with the `POST` method invokes the Lambda function that creates a lost or found item report. In this workshop, you will configure these two routes first, then apply the same steps to the remaining features.

### Prerequisites

| Component | Information you need |
| --- | --- |
| AWS Console | The Region of the backend and the HTTP API your team uses. Earlier lab records list Sydney (`ap-southeast-2`) |
| AWS Lambda | In **Lambda → Functions**, find the function that retrieves reports so you can test the list view. For the remaining features, match the function names to the tables in section 5.7.1 |
| Amazon Cognito | The user pool, the frontend app client, and a test account you can sign in with to obtain an access token |
| Frontend | The actual origin shown in the address bar for the Amplify app or on Vite’s **Local** line. You can test the HTTP API in Postman before starting React |

### Workshop steps

1. [Creating and Configuring API Gateway](5.7.1-api-gateway/) — identify the HTTP API, connect routes to Lambda functions, select a stage, and copy its invoke URL. The last section covers WebSocket connections if your team implements real-time notifications for matching results.
2. [Configuring Authentication and CORS](5.7.2-authentication-cors/) — attach the Cognito JWT authorizer, allow the frontend origin, and test in both Postman and the browser.

### Results to record

The HTTP portion is complete when the same route returns `401` without a token, returns data in the expected format for a valid account, and lets the frontend read the response from its own origin. Save screenshots of the route, stage, authorizer, and API responses as described on the two pages. For WebSocket, record the connection and event delivery results after testing that flow.

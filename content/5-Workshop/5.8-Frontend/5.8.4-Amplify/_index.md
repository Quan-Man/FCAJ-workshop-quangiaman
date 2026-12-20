---
title: "Deploy the frontend on AWS Amplify"
weight: 4
chapter: false
pre: "<b>5.8.4. </b>"
---

LostLink uses Amplify Gen 3 with GitHub and Deploy on push for `main`. The following steps describe the manual ZIP deployment used in the earlier example.

### 1. Create an Amplify application

1. Open AWS Amplify.
2. Create an Amplify application.
3. Choose manual deployment.
4. Enter the application name.
5. Upload the built ZIP file.
6. Deploy the application.
7. Verify deployment status.
8. Record the hosting URL.

For the GitHub deployment, check the branch, commit and deployment status in Amplify.

| Setting | Configuration |
| --- | --- |
| Application name | `lostlink-frontend` |
| Manual deployment example | ZIP upload |
| Hosting URL | https://lostlink-frontend.amplify.app/ |
| Branch / revision / current deploy status | For `main`, compare the commit and deployment status in Amplify with the revision you intend to publish. |

### 2. Apply the hosting URL {#hosting}

After obtaining the hosting URL, finalize Cognito, API Gateway and frontend settings, then redeploy.

1. Combine the current hosting URL with the paths from the source to determine the full callback and logout URLs. Update **Allowed callback URLs** and **Allowed sign-out URLs** on the [Cognito app client](../../5.4-cognito/5.4.4-callback-logout/).
2. Update **Allow origins** in [HTTP API CORS](../../5.7-api-gateway/5.7.2-authentication-cors/#cors). Use the site origin with its scheme, host and port if applicable. Omit callback and logout paths.
3. Update frontend redirect variables as required by the source. Recheck the HTTP API endpoint, JWT configuration and, if deployed, the WebSocket endpoint and `$connect` authorization.
4. For GitHub deployments, check the build for the connected branch. For manual deployments, [rebuild and package a new ZIP](../5.8.3-build/) and upload it to the intended Amplify app and branch. Check the deployment status and hosting URL.
5. Retest all connections in [section 5.9](../../5.9-monitoring-and-testing/#website).

After the site loads, test sign-in, redirects, API access and CORS with the real backend. Disable mock mode only after checking connectivity.

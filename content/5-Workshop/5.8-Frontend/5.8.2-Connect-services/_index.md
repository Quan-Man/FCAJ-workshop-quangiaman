---
title: "Configure Cognito and backend connections"
weight: 2
chapter: false
pre: "<b>5.8.2. </b>"
---

Connect the frontend to Cognito and the backend using the settings prepared in sections [5.4](../../5.4-cognito/) and [5.7](../../5.7-api-gateway/).

### 1. Environment Variables – Cognito

1. Prepare the frontend environment configuration file.
2. Configure the AWS Region.
3. Configure the Cognito user pool ID.
4. Configure the app client ID.
5. Configure the Cognito domain.

### 2. HTTP API & WebSocket

Read the invoke URL and WebSocket endpoint from the [corresponding API stages](../../5.7-api-gateway/5.7.1-api-gateway/#stage). Match variable names to the source before updating the environment file.

1. Configure the HTTP API endpoint.
2. Configure the WebSocket endpoint if deployed.
3. Check mock-data mode.
4. Test the backend connection.
5. Check how the frontend sends JWTs to protected HTTP routes and authenticates WebSocket connections against [section 5.7.2](../../5.7-api-gateway/5.7.2-authentication-cors/). Disable mock mode only after verifying the real backend.

Identify callback and logout paths in the source. Complete hosted URLs after [creating the Amplify application](../5.8.4-amplify/#hosting).

### Recorded deployment context

A value of `VITE_USE_MOCK=true` in `.env.example` applies to the example configuration. Check the environment settings used for the build. Keep secrets and tokens out of frontend code and redact them in screenshots.

### Deployment configuration to verify

| Setting | Configuration |
| --- | --- |
| Region / user pool ID / app client ID | Use the values from section [5.4](../../5.4-cognito/) for the active user pool and client |
| Cognito domain / HTTP endpoint | Use `VITE_COGNITO_DOMAIN` for the user pool domain and `VITE_MEMBER_API_BASE_URL` and `VITE_AI_API_BASE_URL` for the HTTP APIs. |
| WebSocket endpoint | Set `VITE_WS_URL` to the WebSocket stage URL, including the stage name. |
| Mock flag, env keys | Set `VITE_USE_MOCK=false` for live API requests. Match the keys in `src/config/env.ts`. |

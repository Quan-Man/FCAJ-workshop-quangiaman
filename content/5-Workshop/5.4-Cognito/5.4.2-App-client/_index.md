---
title: "Create an app client"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

An app client connects the frontend to its user pool. Its settings must match browser authentication code.

### Lab procedure

1. Open the created user pool.
2. Open App clients.
3. Create an app client.
4. Configure application type and authentication flows.
5. Review the client configuration.
6. Record the app client ID.

### Recorded deployment context

Use the app client ID generated for your user pool. Never embed a client secret in frontend code. Check the token lifetimes in the app client settings.

### Deployment configuration to verify

| Setting | Configuration |
| --- | --- |
| LostLink app client ID | `3k3bvablebclrr59ht207qe8kq` |
| Client name, app type | `lostlink-web-client`, single-page application (SPA) |
| Authentication flows, OAuth scopes | Authorization code grant with `openid` and `email`. Client secret disabled. |

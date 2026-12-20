---
title: "Configure callback and logout URLs"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

Callback and logout URLs determine redirects during authentication. Revisit this step after obtaining the real hosting URL.

### Lab procedure

1. Open the Cognito app client.
2. Open managed-login settings.

Check OAuth flows and scopes against the source and identify the application redirect paths. If the hosting URL is unavailable, complete the following steps during [Amplify deployment](../../5.8-frontend/5.8.4-amplify/#hosting).

1. Configure allowed callback URLs.
2. Configure allowed sign-out URLs.
3. Save the settings.

| Setting | Configuration |
| --- | --- |
| Recorded hosting URL | https://lostlink-frontend.amplify.app/ |
| Allowed callback URLs | `http://localhost:5173/`, `https://lostlink-frontend.amplify.app/`, `https://oauth.pstmn.io/v1/callback` |
| Allowed sign-out URLs | `http://localhost:5173/`, `https://lostlink-frontend.amplify.app/` |
| OAuth flows, scopes | Authorization code grant with `openid` and `email` |

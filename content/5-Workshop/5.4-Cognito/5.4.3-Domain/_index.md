---
title: "Configure the Cognito domain"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

The Cognito domain provides an address for managed login if used by the frontend.

### Lab procedure

1. Open the user pool.
2. Open domain settings.
3. Configure the Cognito domain.
4. Verify the domain.
5. Record it for frontend integration.

### Recorded deployment context

The LostLink user pool uses an Amazon Cognito domain with managed login (version 2). Copy the domain from the pool’s Branding settings.

### Deployment configuration to verify

| Setting | Configuration |
| --- | --- |
| Cognito domain / prefix | `ap-southeast-2qqni6e8ek.auth.ap-southeast-2.amazoncognito.com` / `ap-southeast-2qqni6e8ek` |

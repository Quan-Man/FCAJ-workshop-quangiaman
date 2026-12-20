---
title: "Create a Cognito user pool"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

Amazon Cognito manages LostLink user identities. A user pool provides sign-up, sign-in and tokens for protected API access.

### Lab procedure

1. Open Amazon Cognito.
2. Select User pools.
3. Start creating a user pool.
4. Configure sign-in options.
5. Configure registration attributes.
6. Configure password policy and account verification.
7. Enter the pool name.
8. Create the user pool.
9. Record the user pool ID.

### Recorded deployment context

AWS generates a new user pool ID when you recreate the pool. Use that ID in the application.

### Deployment configuration to verify

| Setting | Configuration |
| --- | --- |
| Region | `ap-southeast-2` |
| LostLink pool ID | `ap-southeast-2_QQNI6E8eK` |
| Pool name | `lostlink-user-pool` |
| Sign-in options, attributes, password policy | Email and password. Email is required. Passwords must contain at least 8 characters, including uppercase and lowercase letters, a number and a special character. |
| Verification, MFA | Email confirmation code. MFA is disabled. |

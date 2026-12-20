---
title: "Week 7 Worklog"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

- Protect the library API built in week 6.
- Focus on user authentication, token types and authorization at the individual record level.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | **Separating accounts from login sessions**<br>I kept using the library exercise from the previous week. I drew the reader, web application, user pool and API. Considering a reader signing out on a shared computer helped me identify where sessions are kept and how the API identifies each caller. I outlined the steps from account creation to the first request. | 09/11/2026 | 09/11/2026 | [User pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)<br>[Secure AWS API Gateway with Amazon Cognito](https://www.youtube.com/watch?v=cTF9nHk29EU) (YouTube · AWS with Jaymit) |
| Tuesday | **Choosing the correct token**<br>I compared redacted access and ID tokens from the same sign-in. I recorded the purpose of each and the relevant fields, including `token_use`, `iss`, `exp`, `client_id` or `aud`. My notes retain field names and synthetic examples only, so they can be shared safely. | 10/11/2026 | 10/11/2026 | [Access tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html)<br>[ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) |
| Wednesday | **Checking requests at API Gateway**<br>I attached a JWT authorizer to the loan-history route, using the user pool issuer and the appropriate app client audience. I traced the checks performed before Lambda runs. For an access-token-only route I added a token-purpose check in the handler and documented the required scope where the route uses one. | 11/11/2026 | 11/11/2026 | [JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)<br>[Verify JWTs](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) |
| Thursday | **Protecting another reader’s history**<br>I used two readers, A and B. A self-service history route derives the reader ID from the verified `sub`. A route that fetches an individual loan also needs a record-level authorization check. I wrote down the expected result if B supplies the identifier of A’s loan. | 12/11/2026 | 12/11/2026 | [JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)<br>[Access tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html) |
| Friday | **Distinguishing authentication from authorization failures**<br>I prepared cases for missing credentials, an expired token, valid credentials for the wrong resource and a fully authorized request. For each one I marked the layer that should stop processing and whether Lambda should run. This helps avoid extending a function’s IAM permissions when the caller’s token is the real issue. | 13/11/2026 | 13/11/2026 | [JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)<br>[Verify JWTs](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) |

### Week 7 Achievements:

- I assembled a failure map and a two-reader test set. Each case specifies the caller, resource, authorization decision and information that may be returned.
- Decoding a JWT makes the contents readable. Trusting an identity requires signature and claim checks. The application then needs to decide what the user may do with the record.

**Cases to distinguish on a protected route**

| Scenario | Check |
| --- | --- |
| Missing or expired token | Expect a 401 from the gateway before the handler runs. |
| B accesses A’s private loan | Under the lab contract, return 403 after verifying identity and checking permissions. |
| A reads A’s history | Return 200 and restrict the results to A’s identity. |

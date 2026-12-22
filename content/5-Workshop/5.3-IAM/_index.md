---
title: "Create and Configure IAM Execution Roles"
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

### Introduction

Each Lambda function assumes an IAM execution role to access AWS services. LostLink assigns a separate role to each backend function. Some AI functions share a role, so create each distinct role only once.

### Deployment configuration

| Component | Count |
| --- | --- |
| Lambda Functions | 20 |
| IAM Execution Roles | 16 |
| Distinct AWS managed policies | 2 |
| Distinct inline policy names | 13 |
| Inline policy instances across roles | 20 |

Count an inline policy once for each role that contains it. The backend has 9 instances, AI has 3, and synchronization and notifications have 8.

#### AWS Managed Policies

| AWS Managed Policy | Purpose |
| --- | --- |
| `AWSLambdaBasicExecutionRole` | Write Lambda logs to CloudWatch Logs. |
| `PowerUserAccess` | Grant broad access to AI processing roles. |

The AI roles still use `PowerUserAccess`, so the system does not fully implement least privilege.

#### Inline Policies

| Inline Policy | Purpose |
| --- | --- |
| `LostLinkAppDataAccess` | Access DynamoDB and S3 for each function’s business operations. |
| `LostLinkClaimHandoverRead` | Read match information. |
| `LostLinkReportSyncDataAccess` | Synchronize images and data. |
| `LostLinkCrossAccountStreamRead` | Read DynamoDB Streams for `lostfound-app-Reports`. |
| `LostLinkDynamoDBStreamAccess` | Read DynamoDB Streams for `lost-link-ai-processing-lab`. |
| `LostLinkProcessingAccess` | Read images, invoke Bedrock, write vectors and update DynamoDB. |
| `LostLinkIndexImageAccess` | Generate and store image embeddings. |
| `LostLinkNotificationApiAccess` | Query and update notifications. |
| `LostLinkWebSocketConnectionAccess` | Manage WebSocket connections. |
| `LostLinkWsNotificationAccess` | Read match results and send notifications. |
| `LostLinkNotificationsWrite` | Write notification history. |
| `LostLinkNotificationsWriteV1` | Write notification history. |
| `CreateWebSocketTicket` | Create a WebSocket ticket. |

- The `Resource` scope of `LostLinkAppDataAccess` varies by role.
- `LostLinkNotificationsWrite` and `LostLinkNotificationsWriteV1` contain identical JSON and count as two inline policies.
- `LostLinkCrossAccountStreamRead` currently references resources in the same AWS account.

#### Backend

All 8 roles use `AWSLambdaBasicExecutionRole` and `LostLinkAppDataAccess`. Role names follow the pattern `LostLinkAppRole-<FunctionName>`.

| Lambda Function | Execution Role | Additional inline policy |
| --- | --- | --- |
| `lostlink-app-api` | `LostLinkAppRole-lostlink-app-api` | — |
| `lostlink-app-claim-actions` | `LostLinkAppRole-lostlink-app-claim-actions` | — |
| `lostlink-app-claims` | `LostLinkAppRole-lostlink-app-claims` | `LostLinkClaimHandoverRead` |
| `lostlink-app-close-report` | `LostLinkAppRole-lostlink-app-close-report` | — |
| `lostlink-app-confirm-handover` | `LostLinkAppRole-lostlink-app-confirm-handover` | — |
| `lostlink-app-me` | `LostLinkAppRole-lostlink-app-me` | — |
| `lostlink-app-report-images` | `LostLinkAppRole-lostlink-app-report-images` | — |
| `lostlink-app-reports` | `LostLinkAppRole-lostlink-app-reports` | — |

#### AI

All roles in this group use `PowerUserAccess`.

| Execution Role | Lambda Functions | Inline Policies |
| --- | --- | --- |
| `PowerUser-lambda-1` | `lost-link-processing-v2`, `lost-link-search-image` | `LostLinkDynamoDBStreamAccess`, `LostLinkProcessingAccess` |
| `PowerUser-lambda-2` | `lost-link-search-text`, `lost-link-automatic-matching`, `lost-link-ui-matches`, `lost-link-ui-reports` | None |
| `PowerUserRole` | `lost-link-index-image` | `LostLinkIndexImageAccess` |

#### Synchronization and notifications

All roles in this group use `AWSLambdaBasicExecutionRole`.

| Execution Role | Lambda Functions | Inline Policies |
| --- | --- | --- |
| `LostLinkReportSyncRole` | `lost-link-report-sync` | `LostLinkCrossAccountStreamRead`, `LostLinkReportSyncDataAccess` |
| `LostLinkNotificationApiRole` | `lost-link-notification-api` | `LostLinkNotificationApiAccess` |
| `LostLinkWsConnectionsRole` | `lost-link-ws-connections` | `LostLinkWebSocketConnectionAccess` |
| `LostLinkWsNotificationRole` | `lost-link-ws-notification` | `LostLinkNotificationsWrite`, `LostLinkNotificationsWriteV1`, `LostLinkWsNotificationAccess` |
| `LostLinkWsTicketLambdaRole` | `lost-link-ws-ticket` | `CreateWebSocketTicket` |

### Deployment steps

1. Open **IAM → Roles → Create role**.
2. Select **AWS service** as the **Trusted entity type** and **Lambda** as the **Use case**.
3. Attach the AWS managed policy specified for the role’s group.
4. Enter the **Role name** exactly as listed in the mapping table.
5. Review the settings and choose **Create role**.
6. Open the new role. For `PowerUser-lambda-2`, go directly to step 9 because it has no inline policies.
7. On the **Permissions** tab, choose **Add permissions → Create inline policy**.
8. Select **JSON**, enter the policy document verified for this role, review the permissions, enter the listed policy name and choose **Create policy**. Repeat steps 7-8 for each inline policy on the role.
9. In **Permissions**, compare the managed and inline policies with the configuration tables. Check **Trust relationships** to confirm that Lambda can assume the role.
10. Repeat for the remaining roles. For a shared role, check all Lambda functions listed in the same row.

Check the trust policy and each inline policy document in IAM, including `Action`, `Resource` and any `Condition`. Matching policy names alone do not establish that the same JSON applies to different roles.

### Deployment screenshots

#### Selecting Lambda when creating an execution role

![Selecting Lambda when creating an execution role](../../images/5-Workshop/5.3/iam-create-role.png)

#### Inline policy JSON with sensitive values redacted

![Inline policy JSON with sensitive values redacted](../../images/5-Workshop/5.3/iam-inline-policy-json.png)

#### Permissions attached to the execution role

![Permissions attached to the execution role](../../images/5-Workshop/5.3/iam-role-permissions.png)

#### LostLink IAM execution roles

![LostLink IAM execution roles](../../images/5-Workshop/5.3/iam-roles-list.png)

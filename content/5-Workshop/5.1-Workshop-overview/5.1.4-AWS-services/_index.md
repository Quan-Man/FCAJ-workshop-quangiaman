---
title: "AWS services"
weight: 4
chapter: false
pre: "<b>5.1.4. </b>"
---

| Service | LostLink design | Deployment notes |
| --- | --- | --- |
| IAM | User and Lambda permissions through roles and policies | API execution role created |
| S3 | Two buckets for report images and AI input | Public access tested |
| DynamoDB | Reports, matches, notifications, connections and claims | Match each key schema to the access pattern |
| DynamoDB Streams | Trigger synchronization, AI, matching and notifications | Select the stream view type for each source table |
| Cognito | Registration, sign-in and JWTs | Pool, client and domain created |
| Lambda | Backend, synchronization, AI, search and notifications | `lostlink-api` tested |
| API Gateway HTTP API | Route frontend requests to Lambda | Check route integrations, JWT authorization and CORS on the deployed API |
| API Gateway WebSocket API | Manage connections and deliver match notifications | Test connection handling and delivery if enabled |
| Bedrock | Nova Lite for images and Nova Multimodal Embeddings for vectors | Models checked in Sydney |
| S3 Vectors | Search and match using 1024-dimensional embeddings in the design | Use a vector bucket and index |
| Amplify Hosting | Serve the React and TypeScript frontend | Sample ZIP deployed |
| CloudWatch | Logs, metrics and troubleshooting | Execution logs recorded |
| AWS Budgets | Monthly budget with actual and forecast alerts | Set thresholds for actual and forecast costs |

### Access configuration

1. Open AWS IAM.
2. Check the current account identity and permissions.
3. Check access to relevant AWS services.
4. Review SCP restrictions.
5. Identify the required permissions for each team member.

#### Deployment account role

| Setting | Recorded value |
| --- | --- |
| IAM role | `AccountFullAccessRole` |
| Managed policy | `AdministratorAccess` |
| Inline policies | None |
| Access method | Assume Role |
| Maximum session duration | 12 hours |

![IAM role permissions](/fcj-workshop-quangiaman/static/images/5-workshop/5.1.4/evidence-02.png)

The deployment account and [Lambda execution roles](../../5.3-iam/) have separate permissions. LostLink uses the `Admin` and `User` groups in Amazon Cognito to manage application user permissions.

---
title: "Solution architecture"
weight: 2
chapter: false
pre: "<b>5.1.2. </b>"
---

![LostLink target architecture on AWS](../../../images/2-Proposal/lostlink-architecture.png)

[Download editable Draw.io diagram](../../../images/5-Workshop/5.1.2/LostLink_AWS_Architecture.drawio)

### Target architecture

In the LostLink serverless design, the React frontend calls the HTTP API. Lambda uses an execution role to access storage. DynamoDB Streams triggers image analysis and matching with Amazon Bedrock and S3 Vectors. Matches are stored in DynamoDB. The design uses WebSocket for real-time notifications.

See [service roles](../5.1.4-aws-services/) and [report workflows](../5.1.3-workflow/).

### Deployment Regions

- **Asia Pacific (Sydney) - `ap-southeast-2`** is the main Region for S3, DynamoDB, Lambda, Cognito, API Gateway, S3 Vectors, Amplify and CloudWatch in the design.
- **US East (N. Virginia) - `us-east-1`** is the Bedrock endpoint in the design for Nova Lite and Nova Multimodal Embeddings.

IAM is global and AWS Budgets operates at account level. The model access check alone does not establish which endpoint was deployed.

Sign in to the AWS Management Console. Select **Asia Pacific (Sydney)** in the Region selector and confirm `ap-southeast-2`.

![Sydney Region selection](../../../images/5-Workshop/5.1.2/evidence-01.png)

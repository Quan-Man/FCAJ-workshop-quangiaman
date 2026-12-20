---
title: "Resource cleanup"
date: 2026-12-14
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

### Resource cleanup

Congratulations on completing the LostLink - Intelligent Lost & Found System workshop!

In this workshop, you built an intelligent lost-and-found platform using AWS Serverless architecture and multimodal artificial intelligence.

Throughout the workshop, you learned how to:

- Implement user authentication and Admin/User authorization using Amazon Cognito.
- Develop backend APIs using Amazon API Gateway and AWS Lambda.
- Manage reports, claims, matches, and notifications using Amazon DynamoDB.
- Store item images using Amazon S3.
- Integrate Amazon Bedrock for image analysis and vector embedding generation.
- Implement similarity search using Amazon S3 Vectors.
- Automate AI Processing and Automatic Matching using DynamoDB Streams.
- Implement Persistent Notification and Realtime Notification using API Gateway WebSocket.
- Deploy a web application using AWS Amplify Hosting.

After completing the workshop, follow the steps below to remove unused resources and minimize unnecessary AWS charges.

{{% notice warning %}}
Deleting resources may permanently remove application data. Back up important data and ensure that the application is no longer required before proceeding.

Only remove resources created specifically for the LostLink workshop. Do not delete shared resources or resources belonging to other projects.
{{% /notice %}}

### 1. Delete the AWS Amplify application

- Open the AWS Amplify Console.
- Select the deployed LostLink application.
- Navigate to App settings → General settings.

  ![Amplify app settings](../../images/5-Workshop/5.10-Resource-cleanup/AmplifyScreen.png)

- Choose Delete app.

  ![Delete the Amplify app](../../images/5-Workshop/5.10-Resource-cleanup/DeleteAmplify.png)

- Confirm the deletion.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2018-59-20.png)

### 2. Delete Amazon API Gateway resources

- Open the Amazon API Gateway Console.
- Identify the APIs created for LostLink:
  - Business HTTP API.
  - AI HTTP API.
  - Admin HTTP API.
  - Notification WebSocket API.

  ![LostLink APIs in the API Gateway console](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-01-41.png)

- Select each workshop-specific API.
- Choose Actions → Delete.

  ![API Gateway delete action](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-01-41.png)

- Confirm the deletion.

  ![API Gateway deletion confirmation](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-02-09.png)

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-03-15.png)

### 3. Remove triggers and event source mappings

- Open the AWS Lambda Console.
- Select the following Lambda functions:
  - lost-link-report-sync
  - lost-link-processing-v2
  - lost-link-automatic-matching
  - lost-link-ws-notification
- Navigate to Configuration → Triggers.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-05-34.png)

- Remove the DynamoDB Stream triggers associated with these functions.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-05-54.png)

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-06-10.png)

- Review and remove workshop-specific S3 Event Notifications.

### 4. Delete AWS Lambda functions

- Open the AWS Lambda Console.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-14-32.png)

- Identify Lambda functions associated with LostLink.

These functions are responsible for:

- Report and image management.
- User management and authorization.
- Claim and handover management.
- Report synchronization.
- AI Processing.
- Multimodal Search.
- Automatic Matching.
- Persistent Notification.
- Realtime Notification.

- Select workshop-specific Lambda functions using the lost-link- and lostlink-app- naming prefixes.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-15-23.png)

- Choose Actions → Delete.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-15-43.png)

- Confirm the deletion.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-16-26.png)

### 5. Delete Amazon DynamoDB tables

- Open the Amazon DynamoDB Console.
- Navigate to Tables.
- Identify the tables created for LostLink:

| Table name | Purpose |
| --- | --- |
| lostfound-app-Reports | Stores lost-and-found reports |
| lostfound-app-Claims | Stores item claim requests |
| lostfound-app-Matches | Stores handover confirmation records |
| lostfound-app-Activity | Stores activity history |
| lost-link-reports-lab | Stores experimental report data |
| lost-link-ai-processing-lab | Stores AI processing results |
| lost-link-matches-lab | Stores AI matching results |
| lost-link-notifications | Stores persistent notifications |
| lost-link-ws-connections-lab | Manages WebSocket connections |

- Select each table that is no longer required.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-18-10.png)

- Choose Delete table.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-18-58.png)

- Confirm the deletion.

### 6. Delete Amazon S3 Vector indexes and vector buckets

- Open the Amazon S3 Console.
- Navigate to Vector buckets.
- Select the lost-link-vectors vector bucket.
- Review the vector indexes created during the workshop.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-20-48.png)

- Delete unused indexes associated with experiments and multimodal similarity search.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-21-20.png)

- After removing all indexes, delete the vector bucket if it is dedicated exclusively to LostLink.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-24-02.png)

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-25-22.png)

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-25-53.png)

### 7. Delete Amazon S3 buckets

- Open the Amazon S3 Console.
- Identify the buckets used for image storage and AI processing:
  - lost-link-data
  - lostfound-app-images-143795941068
- Select each bucket that is no longer required.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-26-50.png)

- Choose Empty to remove its contents, including object versions if Versioning is enabled.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-27-10.png)

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-27-22.png)

- Once the bucket is empty, choose Delete.
- Enter the bucket name to confirm the deletion.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-27-58.png)

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-28-16.png)

### 8. Delete Amazon Cognito resources

- Open the Amazon Cognito Console.
- Navigate to User pools.
- Select lostlink-user-pool.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-33-10.png)

- Review the App Clients, User Groups, and Lambda Triggers associated with LostLink.
- Remove workshop-specific domain and Lambda Trigger configurations if necessary.
- Delete the User Pool only after confirming that it is no longer used by other applications or team members.
- Disable Deletion protection if it is enabled and deletion has been authorized.
- Confirm the deletion.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-33-56.png)

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-34-00.png)

### 9. Delete AWS IAM roles and policies

- Open the AWS Identity and Access Management Console.
- Navigate to Roles.
- Identify dedicated IAM roles created for Lambda functions, API Gateway, data synchronization, and CI/CD.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-34-17.png)

- Verify that the roles are no longer associated with active resources.
- Delete unused roles and customer-managed policies created for the workshop.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-36-01.png)

- Do not delete AWS-managed policies or shared IAM roles.

### 10. Delete Amazon CloudWatch Logs

- Open the Amazon CloudWatch Console.
- Navigate to Logs → Log groups.
- Identify the LostLink-related log groups, such as:
  - /aws/lambda/lost-link-processing-v2
  - /aws/lambda/lost-link-automatic-matching
  - /aws/lambda/lost-link-report-sync
  - /aws/lambda/lost-link-ws-notification
  - /aws/lambda/lostlink-app-api

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-38-57.png)

- Preserve any logs required for reporting and evaluation.
- Choose Action → Delete log group.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-39-19.png)

- Remove workshop-specific log groups, alarms, and dashboards that are no longer required.

  ![](../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-39-46.png)

### 11. Verify remaining resources and costs

- Open AWS Billing and Cost Management.
- Use Cost Explorer to review charges associated with each AWS service.
- Verify remaining resources across all AWS accounts involved in the deployment.
- Review remaining DynamoDB backups, S3 objects, vector indexes, and CloudWatch Logs.
- Check for additional Amazon Bedrock resources created during experimentation.

After completing these steps, unused LostLink resources will be removed, helping minimize ongoing storage and operational costs after the workshop.


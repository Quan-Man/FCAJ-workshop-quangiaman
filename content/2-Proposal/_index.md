---
title: "Proposal"
date: 2026-12-07
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LostLink: A Lost and Found System

## A Serverless Solution on AWS with Text and Image-Based Search

### 1. Executive Summary

LostLink enables users within a university campus to report lost items (LOST), report found items (FOUND), and search for potentially related posts. Users can search using text descriptions, uploaded images, or a combination of both. When a suitable LOST-FOUND match is identified, the system sends in-app notifications so that both parties can contact each other and verify the match.

The proposed solution is a serverless application on AWS designed for a university environment. It covers user authentication, post and image storage, embedding generation, vector search, automated matching, and real-time notifications via WebSocket.

### 2. Problem Statement

#### The Problem

Lost and found notices are often scattered across multiple chat groups and social media platforms. The person who lost an item and the person who found it may describe the same object differently, such as "white wireless earbuds" and "white AirPods". Traditional keyword-based searches can easily miss these matches. Manually reviewing individual posts is also time-consuming, especially when users provide only an image or a brief description.

#### The Solution

LostLink centralizes lost and found posts in a single application. The system processes images, descriptions, and other user-provided information to support semantic search. During automated matching, the system searches for candidates in either direction, LOST (lost items) → FOUND (found items) or FOUND → LOST, combining visual and textual similarity with contextual information such as location and time. Only matches that meet the required criteria are recorded. If no suitable match is found, the application can return an empty result set to avoid suggesting unrelated items.

#### Benefits and Return on Investment

Users have a centralized platform to create, track, and search for relevant posts without having to browse multiple groups. The similarity-based matching system prioritizes relevant posts, even when different descriptions refer to the same item. The team evaluates the benefits based on the system's ability to retrieve correct matches, filter out irrelevant results, and reduce the time between posting and receiving a suggestion. Actual usage data is currently insufficient to quantify the return on investment (ROI) or payback period.

### 3. Solution Architecture

![LostLink System Architecture on AWS](/fcj-workshop-quangiaman/static/images/2-Proposal/lostlink-architecture.png)

The system's services are deployed in **Asia Pacific (Sydney), `ap-southeast-2`**. Requests for embedding generation and AI model inference are sent to Amazon Bedrock in **US East (N. Virginia), `us-east-1`**.

#### AWS Services Used

| Service | Role in LostLink |
| --- | --- |
| AWS Amplify Hosting | Deploys and hosts the React + TypeScript frontend. |
| Amazon Cognito | Handles user authentication and issues JWTs. |
| Amazon API Gateway HTTP API | Receives application and search requests, authenticates requests to protected routes, and forwards them to Lambda. |
| AWS Lambda | Handles post management, image analysis, search, matching, and notification delivery. |
| Amazon DynamoDB and DynamoDB Streams | Store application data, matching results, notification history, and connection information, and generate events when data changes. |
| Amazon S3 and S3 Vectors | S3 stores item images, while S3 Vectors stores and queries 1,024-dimensional vectors. |
| Amazon Bedrock | Nova Lite generates image descriptions and classifies images, while Nova 2 Multimodal Embeddings generates vectors from text and images. |
| AWS IAM and Amazon CloudWatch | Enforce role-based permissions and monitor logs, errors, and processing times. |

#### Core Workflow Design

1. **Post Creation:** Users sign in, select a post type (LOST or FOUND), enter item details, and optionally upload images. The application API stores post data in DynamoDB, while images are stored in S3.
2. **AI Processing:** Data changes trigger the processing workflow through DynamoDB Streams. Lambda retrieves the post content and images, invokes Nova Lite when an image is available, generates embeddings using Nova 2 Multimodal Embeddings, and stores the resulting vectors in S3 Vectors. The processing status follows `PENDING → PROCESSING → READY`, or transitions to `FAILED` if processing is unsuccessful.
3. **Search and Matching:** On-demand search supports text, images, or a combination of both. Automated matching searches for posts of the opposite type, filters out posts that are closed or not yet ready, and ranks the remaining candidates. Similarity thresholds help eliminate weak matches, while location and time provide additional context.
4. **Notifications:** When a suitable match is recorded, the notification workflow stores the notification history in DynamoDB and sends updates to active sessions through **API Gateway WebSocket**. Offline users can access their notification history when they reopen the application.

### 4. Technical Implementation

#### Implementation Phases

1. **Foundation Setup:** Design the APIs, post data model, and access permissions. Configure Cognito, DynamoDB, and S3, and deploy the frontend using Amplify.
2. **AI Integration:** Test image classification and embedding generation, integrate the Processing Lambda into the event-driven workflow, and connect the search API to the frontend.
3. **Matching and Notification Implementation:** Implement filtering based on post type, status, and similarity thresholds. Store successful matches and notification history, and deliver real-time updates via WebSocket.
4. **Testing and Workshop Preparation:** Conduct end-to-end testing from post creation to search and notification delivery, compare application logs with frontend behavior, update the cost estimates, and prepare demonstration scenarios.

#### Technical Requirements

- An AWS account with access to the required services. Verify permissions to invoke the required Bedrock models in `us-east-1` before the workshop.
- A React + TypeScript frontend with authentication and authorization enforced at the API level. Users can only edit or close their own posts.
- An IAM role with least-privilege permissions for each Lambda function. Deployment workflows using GitHub Actions must use OIDC to obtain AWS credentials without storing long-term access keys.
- Event filtering and status validation to prevent duplicate vector generation or notifications when Lambda receives the same event multiple times. Monitor errors and processing times through CloudWatch.

### 5. Project Timeline and Milestones

| Milestone | Key Activities | Expected Deliverables |
| --- | --- | --- |
| Week 8 | Finalize the project topic, use cases, architecture, preliminary cost estimates, and task assignments. | Architecture diagram and workshop scope. |
| Week 9 | Explore AWS services and set up the development environment for each assigned task. | Development environment, initial configurations, and individual component tests. |
| Week 10 | Review the design based on feedback, migrate CI/CD workflows to GitHub Actions, and integrate the core workflows. | Testable frontend, application APIs, and AI processing workflow. |
| Week 11 | Conduct integration testing, finalize demonstration scenarios, and complete the documentation. | LostLink demo, workshop guide, architecture diagram, and cost estimates. |

### 6. Budget Estimation

Detailed cost estimates are available on the [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=1f38ed74715abaa498c9fa6958c5e8660f3b7f75).

#### Infrastructure Costs

*The following usage values are based on the team's own estimates for calculating the overall system costs.*

| Item | Configuration | USD/month |
| --- | --- | ---: |
| AWS Amplify | 10 build minutes, 10 GB of data transfer | 1.60 |
| AWS Lambda | 150,000 requests/month | 0.55 |
| Amazon Bedrock | Nova Lite, Geo Cross-Region Inference | 0.22 |
| Amazon Bedrock | Nova 2 Multimodal Embeddings, 1,000 images and 200,000 tokens/month | 0.09 |
| Amazon CloudWatch | 0.3 GB of logs/month | 0.20 |
| Amazon API Gateway | 100,000 HTTP requests, 10,000 WebSocket messages/month | 0.19 |
| Amazon S3 and S3 Vectors | 2 GB of storage, 1 vector index, 11,000 queries/month | 0.11 |
| Amazon DynamoDB | Standard table, average item size of 1 KB | 0.04 |
| Amazon Cognito | 1,000 monthly active users | 0.00 |
| **Total** | | **3.00** |

**Total estimated cost:** 3.00 USD/month, equivalent to 36.00 USD/year (excluding taxes).

*Note: The cost of Nova 2 Multimodal Embeddings is calculated separately based on the [official Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) for `us-east-1`. The Nova Lite cost in the AWS Pricing Calculator has not yet been updated to reflect the actual deployment region.*

### 7. Risk Assessment

#### Risk Matrix and Mitigation Strategies

| Risk | Likelihood | Impact | Mitigation Strategy |
| --- | --- | --- | --- |
| Incorrect matches between items with similar appearances or descriptions | Medium | High | Apply similarity thresholds, cross-check location and time, allow empty results, and let users verify potential matches. |
| Duplicate event delivery or processing | Medium | Medium | Filter events, validate processing status, and use idempotency keys to prevent duplicate matches and notifications. |
| Bedrock access restrictions or service quota limitations | Medium | High | Verify model availability, region, and permissions before the demo. Log errors and limit retry attempts. |
| WebSocket disconnection | Medium | Medium | Store notification history before delivery and retrieve it through the API when users reopen the application. |
| Increased costs due to builds, logs, or AI model invocations | Medium | Medium | Monitor resource usage, configure budget alerts, and review unused lab resources. |

#### Contingency Plan

If Amazon Bedrock becomes temporarily unavailable, users can continue creating and browsing posts while the application displays a notice that AI features are under maintenance. If WebSocket notification delivery fails, notifications remain available in the notification history for users to review later.

### 8. Expected Outcomes

#### Technical Outcomes

- Users can sign in, create LOST/FOUND posts, upload images, and search for posts through the frontend hosted on Amplify.
- The search functionality retrieves relevant posts when text and images describe the same item and can return empty results for unrelated queries.
- The automated matching workflow supports both directions. Successful matches generate notifications that are stored in the notification history and delivered to active sessions in real time.
- The workshop provides clear testing criteria, including creating new posts, verifying processing statuses, testing relevant and unrelated queries, checking notifications between two accounts, and reprocessing events to detect duplicate operations.

#### Long-Term Value

LostLink provides a reusable system architecture for image-text search and event-driven processing on AWS. Future improvements may include expanding the evaluation dataset, measuring the retrieval success rate within the Top-K results, and fine-tuning similarity thresholds based on experimental results before expanding the user base.
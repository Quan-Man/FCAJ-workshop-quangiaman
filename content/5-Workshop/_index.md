---
title: "Workshop"
weight: 5
chapter: false
pre: "<b>5. </b>"
---

## LostLink – Intelligent Lost & Found Network using Multimodal AI on AWS

### Overview

Traditional methods of finding lost items often face challenges due to information being scattered across multiple sources, differences in item descriptions, and limited connectivity between people who lose items and those who find them.

This workshop guides participants through building LostLink – an intelligent lost and found system on AWS that combines Multimodal AI with a serverless architecture. The system is designed to support LOST/FOUND postings, text-based and image-based searches, automatic matching, and notifications when relevant matches are found.

### Objectives

- Prepare the AWS environment in the Sydney Region and manage costs.
- Configure S3, DynamoDB, IAM, and Cognito.
- Deploy Lambda, HTTP APIs, and backend functionalities.
- Integrate the Multimodal AI pipeline, search capabilities, and automatic matching.
- Integrate WebSocket to deliver real-time notifications to users when relevant matches are detected.
- Deploy the frontend on Amplify, test and monitor the system, and clean up resources.

### Contents

1. [System overview](5.1-workshop-overview/)
2. [Set up storage and database resources](5.2-storage-and-database/)
3. [Create and configure IAM Execution Roles](5.3-iam/)
4. [Configure authentication with Amazon Cognito](5.4-cognito/)
5. [Create and configure Lambda Functions](5.5-lambda/)
6. [Build the Multimodal AI system](5.6-multimodal-ai/)
7. [Configure Amazon API Gateway](5.7-api-gateway/)
8. [Build and deploy the frontend](5.8-frontend/)
9. [Monitor and test the system](5.9-monitoring-and-testing/)
10. [Resource cleanup](5.10-cleanup/)
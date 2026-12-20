---
title: "Week 1 Worklog"
date: 2026-10-05
weight: 1
chapter: false
pre: " 1.1. "
---

### Week 1 Objectives

- Use the AWS console and CLI with one lab account.
- Before creating resources, I want to identify the active principal, deployment Region and where to track expenses.
- Read a simple IAM policy, test individual permissions and establish a cleanup routine after each lab.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Setting up the lab account | 05/10/2026 | 05/10/2026 | [AWS infrastructure](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/global-infrastructure.html) · [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [Learn AWS IAM in less than 10 minutes](https://www.youtube.com/watch?v=9Pk2J_5qnlk) (YouTube · AWS Developers) · [AWS Free Tier 2026](https://000001.awsfcaj.com/)|
| Tuesday | Checking the command line before a lab | 06/10/2026 | 06/10/2026 | [Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) · [Caller identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) · [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html) |
| Wednesday | Setting up a named CLI profile | 07/10/2026 | 07/10/2026 | [AWS CLI configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) |
| Thursday | Reading an IAM policy against a specific request | 08/10/2026 | 08/10/2026 | [IAM policy elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html) · [Policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html) |
| Friday | Reviewing costs after a lab | 09/10/2026 | 09/10/2026 | [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) · [Cost Management with AWS Budget](https://000007.awsfcaj.com/)|

#### Monday · 05/10 · Setting up the lab account

I used a server in Singapore to work out where each resource lives. I selected a Region in the console, looked up its Availability Zones and marked the subnet and instance on a sketch. I then reviewed MFA, everyday sign-in and the billing dashboard. For each service I noted which actions could start generating charges.

#### Tuesday · 06/10 · Checking the command line before a lab

On Windows I opened a fresh PowerShell session after installing the CLI and checked which executable it picked up. I compared the session ARN with the expected role and checked where the CLI obtained its Region. To prepare for longer labs, I chose a budget alert threshold and recorded where to look for active resources before signing out.

#### Wednesday · 07/10 · Setting up a named CLI profile

I kept lab settings in a named `lab` profile and compared the output of `aws configure list` with and without `--profile lab`. I then checked the account and ARN using `aws sts get-caller-identity --profile lab`. If the console and CLI show different inventories, I can compare identities and Regions before creating anything again.

#### Thursday · 08/10 · Reading an IAM policy against a specific request

I considered a user who needs to list files without downloading their contents. I separated `s3:ListBucket` from `s3:GetObject`, identified the bucket and object ARNs and predicted the decision for each action. I compared my predictions with the policy simulator and noted what would still need checking in the lab environment.

#### Friday · 09/10 · Reviewing costs after a lab

I made a resource log with the service, Region, creation time, owner and cleanup procedure. I reviewed service filters in Cost Explorer, compared spending with the budget target and scheduled another check once usage data was available. I added a check for dependent resources such as storage volumes left over after an instance lab.

### Week 1 Achievements

- My pre-lab checklist covers identity, Region and budget. STS shows which account and identity I am using. I check the Region separately with `aws configure list`.
- Budget alerts help me spot unexpected costs. I still need to review and clean up resources at the end of each lab.
- I use the same inventory for subsequent labs. Each entry identifies the account, Region, purpose and cleanup check. When I revisit a lab, I can tell which settings I need to recreate.

---
title: "Week 1 Worklog"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

- Use the AWS console and CLI with one lab account.
- Before creating resources, I want to identify the active principal, deployment Region and where to track expenses.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Thursday | **Setting up the lab account**<br>I used a server in Singapore to work out where each resource lives. I selected a Region in the console, looked up its Availability Zones and marked the subnet and instance on a sketch. I then reviewed MFA, everyday sign-in and the billing dashboard. For each service I noted which actions could start generating charges. | 01/10/2026 | 01/10/2026 | [AWS infrastructure](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/global-infrastructure.html)<br>[IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[Learn AWS IAM in less than 10 minutes](https://www.youtube.com/watch?v=9Pk2J_5qnlk) (YouTube · AWS Developers) |
| Friday | **Checking the command line before a lab**<br>On Windows I opened a fresh PowerShell session after installing the CLI and checked which executable it picked up. I compared the session ARN with the expected role and checked where the CLI obtained its Region. To prepare for longer labs, I chose a budget alert threshold and recorded where to look for active resources before signing out. | 02/10/2026 | 02/10/2026 | [Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)<br>[Caller identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)<br>[AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html) |

### Week 1 Achievements:

- My pre-lab checklist covers identity, Region and budget. STS shows which account and identity I am using. I check the Region separately with `aws configure list`.
- Budget alerts help me spot unexpected costs. I still need to review and clean up resources at the end of each lab.

**Three questions before creating resources**

| Scenario | Check |
| --- | --- |
| Which identity is running the command? | `aws sts get-caller-identity` returns the account and ARN to compare with the intended session. |
| Where will the resource be created? | `aws configure list` shows the Region and its configuration source. Also check for a per-command override. |
| When should I review spending? | Review the budget before the lab, inventory resources afterwards and revisit billing once usage appears. |

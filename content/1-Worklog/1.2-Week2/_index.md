---
title: "Week 2 Worklog"
date: 2026-10-12
weight: 2
chapter: false
pre: " 1.2. "
---

### Week 2 Objectives

- Draw the path from my workstation to EC2.
- Explain the roles of subnets, route tables, IP addresses and security groups by isolating possible causes of SSH failure.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Allocating address ranges to subnets | 12/10/2026 | 12/10/2026 | [VPC concepts](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)· [Amazon VPC and AWS Site-to-Site VPN Workshop](https://000003.awsfcaj.com/) · [AWS VPC Beginner to Pro](https://www.youtube.com/watch?v=g2JOHLHh4rI) (YouTube · freeCodeCamp.org) |
| Tuesday | Following a packet | 13/10/2026 | 13/10/2026 | [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) · [VPC concepts](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| Wednesday | Choosing the SSH source | 14/10/2026 | 14/10/2026 | [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) |
| Thursday | Connecting to the intended host | 15/10/2026 | 15/10/2026 | [EC2 tutorial](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) · [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) |
| Friday | Classifying failures and closing the lab | 16/10/2026 | 16/10/2026 | [EC2 tutorial](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) · [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |

#### Monday · 12/10 · Allocating address ranges to subnets

I drew a sample VPC using `10.0.0.0/16`, then placed `10.0.1.0/24` and `10.0.2.0/24` in different Availability Zones. I chose a host address for each range and checked which subnet would contain it. This exercise let me identify overlapping address ranges on paper before provisioning anything.

#### Tuesday · 13/10 · Following a packet

I chose one destination inside the VPC and one on the internet. For each, I checked the route table associated with the subnet and selected the most specific matching route. I also considered an instance with a route to an internet gateway but no public IPv4 address. This showed why a route alone cannot establish direct inbound IPv4 connectivity.

#### Wednesday · 14/10 · Choosing the SSH source

I compared the Windows machine’s private address with its public egress IP. For inbound SSH I used TCP port 22 and the corresponding IPv4 `/32` source. I wrote down what to recheck after switching networks so a failed connection would not lead me to expose the port to every address.

#### Thursday · 15/10 · Connecting to the intended host

I recorded the AMI, default username and key pair for the Linux instance. Once it was ready, I compared the public IP in the SSH command with the instance details. Inside the session, `hostname` and `whoami` provide a quick check of the remote host and account.

#### Friday · 16/10 · Classifying failures and closing the lab

I started a new connection after changing just the source rule, holding other settings constant. I distinguished a host that never responded from one that answered but rejected the key. At cleanup I checked the instance state, retained EBS volumes and any separately allocated Elastic IP address.

### Week 2 Achievements

- I mapped the network path and made a checklist covering the destination address, route, security group, username and SSH key.
- For an SSH timeout, I check network reachability first. If the host returns `Permission denied (publickey)`, I check the username and key pair.
- I included the case of switching from Wi-Fi to a phone hotspot. If the source address changes, I will compare it with the SSH rule and keep the permitted source range as narrow as possible.

**Diagnosing connection symptoms**

| Scenario | Check |
| --- | --- |
| Connection timeout | Check instance state, target IP, routing, source allowed on port 22 and the current network. |
| Host rejects the key | Check the AMI username, key pair and local key file permissions. |
| Failure after switching networks | Compare the new public IP with the source rule before adjusting the configuration. |

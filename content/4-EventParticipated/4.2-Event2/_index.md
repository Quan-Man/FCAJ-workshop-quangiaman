---
title: "Event 2"
date: 2026-09-29
weight: 2
chapter: false
pre: " 4.2. "
---

# Summary Report “AWS Cloud & AI Day Hanoi 2026 – Watch Party Ho Chi Minh City”

**Event name:** AWS Cloud & AI Day Hanoi 2026 – Watch Party Ho Chi Minh City.

**Attendance:** 08:00 – 17:00, 29 September 2026.

**Venue:** AWS Vietnam Office, Bitexco Financial Tower, 2 Hai Trieu Street, Ho Chi Minh City.

**Organizer:** Amazon Web Services (AWS), with support from AWS Study Group at the Ho Chi Minh City watch party.

**Role:** Attendee.

### Event Objectives

I attended **AWS Cloud & AI Day Hanoi 2026** at the Ho Chi Minh City watch party. Of all the topics on the program, one question stood out to me as a data engineering student. When a company has thousands of documents scattered across different systems, how can employees find information that is current and know whether they are allowed to use it?

The program brought together data platforms, infrastructure modernization, software development and enterprise AI. The watch party gave attendees in Ho Chi Minh City a way to follow sessions from Hanoi and discuss them with the local community.

### Speakers

The following selection distinguishes speakers and sessions in the wider Hanoi program from the content specifically listed for the Ho Chi Minh City watch party.

- **Hoàng Minh**, Deputy Minister of Science and Technology, spoke in Hanoi about digital infrastructure, computing capacity and putting AI to practical use in Vietnam.
- **The AWS team** presented DVT205 on building software with agentic AI. The official agenda identifies it as a session for the HCMC Watch Party.
- **Nguyễn Hữu Toàn**, Solution Architect at SoftwareOne, presented a Hanoi session on using generative AI to put enterprise knowledge to work.
- **Katalon and AWS representatives** led AIM201 on the challenges of deploying AI agents in practice.

### Key Highlights

#### The Ho Chi Minh City watch party and Builders × AI

At 11:00, the agenda listed a dedicated session code for the Ho Chi Minh City audience. DVT205 placed AI agents in the software development process. From a backend perspective, I broke the work into three steps to assess AI assistance. Specify the requirement, review the proposed change and verify its behavior with tests.

#### Data foundations and enterprise knowledge

I explored two further topics from the Hanoi program. ANT202 focused on preparing a data foundation for AI. SoftwareOne’s session addressed fragmented documents, source attribution and access controls. Together they raised a point that is easy to overlook. A document can be entirely accurate and still be inappropriate to include in an answer for a particular user.

#### From prototype to production

AIM201 in the main program gave me another way to assess a prototype. Imagine an assistant authorized to update a request. If the destination saves the change but the response arrives late, the assistant might assume the operation failed and try again. The important question is whether the system recognizes both calls as attempts to perform the same operation.

### Key Takeaways

I came away with three checks to perform before making data available to a search tool or AI application.

- **Provenance.** Can a reviewer trace the displayed result to the exact record or document the system used?
- **Freshness.** If a user has just changed a status, could the search service still return an outdated result?
- **Access boundaries.** Does permission to read a public report also give the reader access to every related document?

I also learned to define what a modernization effort should achieve. To reduce waiting time, I need to locate the step where users wait. To reduce cost, I need to identify the most frequent operation and how much data each execution reads. Those goals can lead to different design choices.

### Applying to Work

In **LostLink**, I used the example of a found wallet and a subsequent ownership claim to separate data by purpose.

| User need | Required data | Design or proposed check |
| --- | --- | --- |
| Browse found items | Report type, status and creation time | Query `ByFeed` with `FOUND#OPEN` and check whether a reserved report still appears. |
| Review incoming claims | Report ID and claim keys | Look up `ByReport` and check authorization before returning verification details. |
| Review my submissions | Verified identity and claim identifiers | Query `ByClaimant` for the signed-in user and check isolation with a second account. |

I chose `KEYS_ONLY` for the two indexes on `Claims` to limit duplication of verification details. The API still needs to authorize each detail request. If we add a lost-item assistant later, I would restrict retrieval to fields the user may see and link back to the original report so they can confirm its latest status.

### Event Experience

#### Following the program from Ho Chi Minh City

The watch party gave me two experiences in one day. I could follow material broadcast from Hanoi and speak with people studying and working with AWS in Ho Chi Minh City. What stayed with me was the difference in scale between the enterprise examples and our student project. A company might manage many document repositories, while we had a handful of tables. Both still needed a precise answer to who could see which data.

#### Connecting the event to data engineering

Revisiting my notes on Enterprise Knowledge Hub, Amazon QuickSight and Kiro, I asked what form of data each user needed. An analyst needs consistently defined metrics. Someone searching for guidance needs the current document. A developer needs the business rules before asking AI to suggest code. This is why I want to study what happens to data after it leaves a pipeline.

### Lessons Learned

For each new feature, I want a test in which a legitimately signed-in user requests someone else’s private data. For an AI system, I would inspect both the citations and the summary to check whether the answer inadvertently discloses private information.

### Some Event Photos

![AWS Cloud & AI Day Hanoi 2026 – Evidence 1](../../images/report/image12.png)

![AWS Cloud & AI Day Hanoi 2026 – Evidence 2](../../images/report/image13.png)

![AWS Cloud & AI Day Hanoi 2026 – Evidence 3](../../images/report/29_09_2026.jpg)

*AWS Cloud & AI Day Hanoi 2026 at the Ho Chi Minh City watch party.*

### References

- [AWS – Hanoi event overview](https://aws.amazon.com/events/cloud-day-hanoi/)
- [AWS – Agenda and HCMC Watch Party session DVT205](https://aws.amazon.com/events/cloud-day-hanoi/agenda/)
- [AWS Builder Center – Ho Chi Minh City watch party announcement](https://builder.aws.com/post/3JPC5pe2ZdvsCp134Z1ntLhF3fp_p/aws-cloud-and-ai-day-vietnam-2026-watch-party-in-ho-chi-minh-city-sep-29)
- [Vietnam Ministry of Science and Technology – Remarks by Deputy Minister Hoàng Minh](https://mst.gov.vn/ai-viet-nam-tu-mo-rong-ha-tang-den-bai-toan-bien-cong-nghe-thanh-gia-tri-19726093007364899.htm)
- [SoftwareOne Vietnam – Recap of Nguyễn Hữu Toàn’s talk](https://vn.linkedin.com/posts/softwareone-vietnam_softwareone-aws-awscloudaiday-activity-7511018338488078336-eg8G)

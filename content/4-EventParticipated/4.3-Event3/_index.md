---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " 4.3. "
---

# Summary Report “Fireside Chat with Dr. Werner Vogels – Navigating the Future of Cloud & AI in Vietnam”

**Event name:** Fireside Chat with Dr. Werner Vogels – Navigating the Future of Cloud & AI in Vietnam.

**Attendance:** 08:30 – 12:00, 2 October 2026.

**Venue:** 26th Floor, Bitexco Financial Tower, Ho Chi Minh City.

**Organizer:** AWS First Cloud AI Journey (FCAJ), in collaboration with Amazon.

**Role:** Attendee.

### Event Objectives

A piece of AI-generated code might work perfectly on the first try. If it returns private information to the wrong person tomorrow, who has to explain what happened? I came away from the conversation with **Dr. Werner Vogels**, Amazon’s Chief Technology Officer, thinking about that question. It relates directly to my work on APIs and user data.

The fireside chat brought students and engineers together to explore how large systems are built and operated, and what cloud computing and AI mean for the future of software engineering. I was interested in how engineers choose technology, explain decisions to teammates and remain accountable once people start using their work.

### Speakers

- **Dr. Werner Vogels** – Chief Technology Officer (CTO), Amazon. He was the featured guest on the event page.
- **My Nguyen** – Senior Prototyping Architect, AWS Vietnam, as listed in my notes from the session.

### Key Highlights

#### Choosing a database by studying access patterns

An account on AWS Builder Center describes how Amazon engineers revisited their most frequent operations when the system encountered scaling limits. Retrieving a shopping cart by ID makes the point concrete. When the key is known and the caller needs one object, the access path can be much simpler than an analytical query that combines several sources.

I connected this to my database coursework. An entity diagram tells me which report a claim belongs to. To choose a key, I also need to know whether a user opening a screen already has a report ID, a claim ID or only their signed-in identity. One relationship can require several different queries.

#### Reliability from the perspective of someone waiting

I paid particular attention to slow requests and preparing for failure. A service can be fast for most people while a student standing at the security desk trying to identify a wallet gets one of the slow requests. The daily average tells that student very little. I need to know which services handled that request and where it spent time.

#### AI, verification and engineering responsibility

My notes on rapid prototyping with AI led me to vary the depth of review with the risk involved. For date formatting, a few examples might be a useful start. For code granting access to ownership evidence, I need to inspect identity, denial conditions and the response to incomplete records. The discussion of automated reasoning and formal verification also made me curious about expressing critical rules in a form a machine can check.

#### Working in a small team

Two ideas I noted were *Two-Pizza Teams* and *Disagree and Commit*. For a student team, I took these as a reminder to identify owners, invite objections while options are open and record the final decision. Once the frontend and backend agree on how an error should be handled, both can write tests against the same contract.

### Key Takeaways

I gained a clearer understanding of T-shaped expertise. I want depth in data and backend engineering, supported by a working knowledge of user communication, frontend requests, authentication, monitoring and operating costs. A user sees one problem when a photo fails to appear. I need enough breadth to tell whether the failure occurred during upload, confirmation or retrieval.

As an aspiring data engineer, I also reconsidered when a pipeline is complete. I want to know whether the data arrived on time, whether a rerun created duplicates and whether the result still meets the needs of downstream reports or machine learning models.

### Applying to Work

I applied this way of thinking about failure to the **LostLink** image workflow. The report API returns a `reportId`. The photo is uploaded to S3, then the backend confirms it and updates `imageKeys` in DynamoDB. If someone tells me “I posted the report, but I can’t see the photo,” I would investigate the following points.

| Scenario | Evidence to inspect | Expected behavior |
| --- | --- | --- |
| The upload stops after report creation | Report ID and S3 object state | Keep the existing report available for an upload retry. |
| S3 receives the image before confirmation | Object key and the `imageKeys` list | Allow viewing through the API only after the attachment is confirmed. |
| A user confirms the same image again | Key count and `version` | An open report retains a single reference with no further version increase for the retry. |

I also connected the latency discussion to [my article on AWS Lambda cold starts](https://www.facebook.com/share/p/1AEvyYcxEB/). I separated initialization time from invocation time so readers could decide where to investigate first. The article’s sample numbers illustrate how to read a log. Evaluating LostLink’s performance requires separate measurements.

### Event Experience

#### Hearing the context behind an engineering decision

I was struck by how a database story could lead to questions about customers, cost and team organization. When reading documentation, I usually start with a service’s feature list. After the conversation, I wanted to start with a shorter question. If this step fails, what will the user have to do again?

#### A perspective on my future work

The discussion about AI made me reflect on what to practice as a student. I can use a tool to generate test data quickly, but I still need to explain why those examples would expose a defect. Alongside writing code, I want to practice finding a counterexample that breaks my first solution.

### Lessons Learned

The habit I want to keep is taking responsibility through the last step. For each feature I own, I will document the success condition, one interruption and how to verify the data after a retry. In a lost-and-found application, the benefit is easy to understand. Someone who has just lost an item should not have to describe it all over again because the connection dropped while they were uploading a photo.

### Some Event Photos

![Fireside Chat with Dr. Werner Vogels – Evidence 1](../../images/report/image14.png)

*Figure 1. Fireside chat with Dr. Werner Vogels, CTO of Amazon.*

![Fireside Chat with Dr. Werner Vogels – Evidence 2](../../images/report/image15.png)

*Figure 2. Dr. Werner Vogels discusses AI and the future of software engineering.*

![Fireside Chat with Dr. Werner Vogels – Evidence 3](../../images/report/image16.png)

![Fireside Chat with Dr. Werner Vogels – Evidence 4](../../images/report/02_10.jpg)

### References

- [Luma – Fireside chat overview and featured guest](https://luma.com/j4y481jz)
- [AWS Builder Center – A participant’s recap](https://builder.aws.com/content/3KBSLeKsdkk6uMUPq7d9Xxa5jbS/the-invariable-lessons-of-tech-and-humanity-key-takeaways-from-amazon-cto-werner-vogels)

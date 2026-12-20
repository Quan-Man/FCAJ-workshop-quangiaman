---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " 4.1. "
---

# Summary Report “Buildrathon Kickoff: Code the Future with CMC Global”

**Event name:** Buildrathon Kickoff: Code the Future with CMC Global – Advancing Your Career in the Cloud and Generative AI Era.

**Attendance:** 09:00 – 12:00, 26 September 2026.

**Venue:** 26th Floor, Bitexco Financial Tower, Ho Chi Minh City.

**Organizer:** AWS Study Group – FCAJ, in partnership with CMC Global.

**Role:** Attendee.

### Event Objectives

Suppose an AI assistant confidently tells me someone found my wallet in the library. How much should I trust it? After the Buildrathon kickoff, the first thing I would want to see is the report the assistant used as evidence. That question sums up what I took away about the relationship between data, retrieval and answer quality.

The kickoff introduced the Buildrathon challenge, its objectives and the judging criteria. It also explored how teams build AI applications on AWS. The networking activity, career panel and short challenge gave students a chance to consider the same problem from the perspectives of learners, product developers and users.

### Speakers

My event notes identify the following speakers and program representatives.

- **Thiện Lữ** – Program Manager, FCAJ.
- **Trường Bùi** – Tech Lead, CMC Global.
- **Phong Phạm** – Program Manager, FCAJ.

### Key Highlights

#### Turning a challenge brief into a testable idea

The Luma agenda scheduled the challenge briefing and judging criteria for 09:00. An icebreaker followed at 09:30, ahead of the 09:45 career panel. That sequence suggested a practical way to start a team project. Each person can explain how they understand the problem and what they can contribute before the group starts writing code.

#### Career panel and Q&A

The *Building a Career in Cloud & AI* panel covered industry needs and career paths in cloud computing and AI. The Q&A followed at 10:30. I was particularly interested in how a project can demonstrate a candidate’s skills. As an aspiring data engineer, I want to explain where the data came from, how it was processed and how a user could check the results.

#### The AI Agent Challenge

The 10:45–11:15 hands-on session covered prompting, knowledge bases, retrieval-augmented generation (RAG) and AI agents. I used the wallet example to distinguish their roles. A knowledge base supplies the source material, retrieval finds relevant reports and the prompt guides the model in summarizing and citing them. If an agent can call a tool to check a report’s current status, the tool’s permissions also become a design decision.

### Key Takeaways

I learned to trace a wrong answer through the pipeline. If the right report never entered the dataset, I need to inspect ingestion. If the report exists but never appears in search results, I need to examine how it is represented and retrieved. If the system finds the right report but gives the wrong location, I can compare the model’s input with its answer.

This gave me a clearer sense of the data engineer’s role. A missing timestamp, a duplicate or an outdated record can produce an answer that sounds plausible but is no longer useful. I want each result to retain a source identifier so I can trace it back to the underlying record.

### Applying to Work

While working on the **LostLink** backend and database, I applied this reasoning to report creation. I distinguished the time of the incident from the time the report was posted. A wallet might be found on Monday morning but only reported on Tuesday afternoon. Those timestamps serve different purposes when people search for an item or browse recent posts.

For a future natural-language search feature, I would start with these three tests.

| Scenario | Expected result |
| --- | --- |
| One relevant open report | Show a short description with a link to the original report. |
| Two wallets with similar descriptions | Offer both possibilities and ask for a time or location. |
| No report provides enough evidence | Explain that no suitable match was found and avoid guessing ownership. |

### Event Experience

#### Learning from speakers and mentors

I liked being able to connect new terminology to everyday work during the career discussion. On the same AI application, a data engineer has to consider source reliability, a backend developer has to control service calls and a frontend developer has to help users understand why a result was suggested.

#### Technical experience and networking

The icebreaker and short challenge made me think about scoping a problem under time pressure. Given half an hour to demonstrate an idea, I would choose one question, a handful of records and a case in which the system has to acknowledge missing information. That would let me explain exactly what I was testing to another participant.

### Lessons Learned

I came away wanting to build a set of evaluation questions while preparing the data. After a retrieval or prompt change, I could rerun those questions and see which answers improved, which became worse and which sources were used. For me, that is the first step toward making an AI demonstration measurable.

### Some Event Photos

![Buildrathon Kickoff – Evidence 1](../../images/report/image10.png)

![Buildrathon Kickoff – Evidence 2](../../images/report/image11.jpg)

![Buildrathon Kickoff – Evidence 3](../../images/report/26_9_2026.jpg)

### References

- [Luma – Kickoff agenda and AI Agent Challenge](https://luma.com/8fe9vvps)
- [AllAI Events – Date, time and location](https://allai.events/event/buildrathon-kickoff-code-the-future-with-cmc-global)

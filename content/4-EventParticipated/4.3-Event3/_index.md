---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " 4.3. "
---

# Event Report – Fireside Chat with Dr. Werner Vogels – Navigating the Future of Cloud & AI in Vietnam

**Event:** Fireside Chat with Dr. Werner Vogels – Navigating the Future of Cloud & AI in Vietnam

**Date and time:** 2 October 2026, 08:30–12:00

**Venue:** 26th floor, Bitexco Financial Tower, Ho Chi Minh City

**Organizers:** AWS First Cloud AI Journey (FCAJ) in collaboration with Amazon

**My role:** Attendee

### Event Objectives

A piece of AI-generated code might work perfectly on the first try. If it sends information to the wrong person tomorrow, who has to explain what happened? That question stayed with me after the fireside chat with **Dr. Werner Vogels**, Amazon’s Chief Technology Officer. It speaks directly to my responsibilities when building APIs and managing user data.

The fireside chat gave students and engineers an opportunity to explore how large-scale systems are built and operated, and to discuss the future of cloud computing, AI and software engineering. I was particularly interested in how engineers choose technologies, explain their decisions to teammates and take responsibility for a product once people start using it.

### Speakers

- **Dr. Werner Vogels** – Chief Technology Officer (CTO), Amazon. The event page introduced him as the featured guest.
- **My Nguyen** – Senior Prototyping Architect, AWS Vietnam.

### Event Highlights

#### Choosing a Database Based on How People Use the Data

One story that stood out to me was how Amazon’s engineers revisited the operations their system performed most often when it began to struggle with demand. Retrieving a shopping cart by its ID is an easy example to picture. When the key is known and the application needs a single object, retrieving it can be much simpler than running an analytical query that combines several data sources.

I connected this with what I had learned in my database courses. An entity-relationship diagram can tell me which lost-and-found post a claim belongs to. To choose a suitable key, I also need to know what information is available when the user opens the screen. Does the application already have the post ID, the claim ID or only the signed-in user’s identity? The same relationship may call for different queries.

#### Reliability from the Perspective of Someone Waiting

A system might respond quickly most of the time, yet the person standing at the security desk trying to verify that a wallet is theirs could be the one who gets a slow response. The daily average means very little to that person. I need to know which services handled that particular request and where it spent the most time.

#### AI, Verification and Engineering Responsibility

I decide how thoroughly to check a piece of code based on the consequences of an error. For a date formatter, I can start with a few sample inputs. For code that grants access to evidence supporting an ownership claim, I need to examine how the application establishes the caller’s identity, when it denies access and how it responds if information is missing. The discussion of automated reasoning and formal verification also made me curious about expressing important rules in a form a computer can check.

#### Working in Small Teams

Two ideas I wrote down were *Two-Pizza Teams* and *Disagree and Commit*. For a student team, my takeaway was to make responsibilities clear, invite disagreement while options are still open and record the final decision. Once the frontend and backend developers agree on how to handle an error, both can write tests based on the same expectations.

### What I Learned

I gained a clearer understanding of what it means to develop T-shaped skills. I want to specialize in data and backend engineering. I also need a working knowledge of user communication, how the frontend sends requests, authentication, monitoring and operating costs. When a photo fails to appear, the user sees a single problem. I need enough knowledge across the system to determine whether the failure occurred during the upload, the confirmation step or the subsequent retrieval.

As someone pursuing data engineering, I also reconsidered what it means for a pipeline to finish successfully. Once the job completes, I still want to know whether the data arrived on time, whether rerunning the job introduced duplicates and whether the output still meets the needs of the reports or machine learning models that depend on it.

### Practical Applications

While writing [my article on AWS Lambda cold starts](https://www.facebook.com/share/p/1AEvyYcxEB/), I saw the value of breaking a delay down into stages. When reviewing the logs for a slow invocation, I would examine initialization time and function execution time separately before deciding where to focus my optimization efforts.

### My Experience at the Event

#### Understanding the Context Behind an Engineering Decision

I was struck by how a story about databases could lead to questions about customers, costs and team organization. When I read documentation, I usually start with a service’s feature list. After the conversation, I want to try starting with a simpler question. If this step fails, what will the user have to do all over again?

#### Reflecting on My Career

The discussion about AI made me think about the skills I need to develop while I am still a student. I can use a tool to generate test data quickly, but I need to explain why that dataset is sufficient to expose a particular defect. Alongside writing code, I want to practice finding examples that reveal where my first solution breaks down.

### Lessons Learned

The habit I want to take away from this conversation is to follow through on the work I own. For each feature I am responsible for, I will document what success looks like, describe one way the process could be interrupted and explain how to check the data after a retry. In a lost-and-found application, the benefit is easy to see. Someone who has just lost a personal belonging should not have to tell the whole story again because their connection dropped while they were uploading a photo.

### Event Photos

![Fireside chat with Dr. Werner Vogels](fireside.jpg)

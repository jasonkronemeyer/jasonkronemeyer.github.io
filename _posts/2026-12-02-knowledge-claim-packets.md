---
layout: post
status: brainstorming 
title: "Knowledge Claim Packets: Connecting What We Know to Why We Believe It"
date: 2026-12-02
author: Jason Kronemeyer
categories:
  - Connected Data Intelligence
  - Knowledge Infrastructure
  - Data
tags:
  - Knowledge Claim Packet
  - KCP
  - provenance
  - evidence
  - knowledge graphs
  - Connected Data Intelligence
  - DOIN
excerpt: "The proposed Knowledge Claim Packet is a way of keeping a claim connected to the evidence, source, context, and provenance needed to understand and evaluate it. Rather than simply telling us what a system knows, a KCP helps us inspect why we think we know it."
---

![Knowledge Claim Packet Image](/assets/images/2630D2D8-0BCF-46BC-B04C-6D0FCAA23FF6.png)

Information systems are very good at storing facts. They are less good at preserving the chain of evidence, interpretation, and context that caused something to be treated as a fact in the first place. By the time information has moved from a source document into a dataset, from a dataset into an analysis, and from an analysis into a dashboard, knowledge graph, artificial intelligence system, policy recommendation, or grant application, much of that context can be lost.

I propose the **Knowledge Claim Packet (KCP)** as a way to address that problem. A KCP is a portable unit of knowledge that connects a claim to the evidence, sources, context, and provenance necessary to understand and evaluate it.

The simplest explanation is:

> **A Knowledge Claim Packet does not just tell us what we know. It lets us inspect why we think we know it.**

The Knowledge Claim Packet should be understood as a **proposed conceptual framework**, not as an established standard, specification, or universally recognized data model. The purpose of proposing it is to create a practical way of thinking about evidence-backed knowledge, particularly as information increasingly moves among people, databases, analytical systems, knowledge graphs, and artificial intelligence.

## Start With a Claim

Consider a straightforward statement about broadband:

> **Broadband adoption in Community A is lower than the statewide average.**

It sounds like a fact, and it may ultimately prove to be a well-supported claim. Before using it to make a policy, funding, or program decision, however, we should ask several questions.

What do we mean by broadband adoption? Where did the numbers come from? What time period do they represent? Are the community and statewide populations comparable? Were the measurements collected using the same methodology? Is the community figure measured directly or estimated? How much uncertainty is associated with the measurements?

A conventional information system might store only the resulting values or conclusion. A Knowledge Claim Packet attempts to keep the important supporting information connected to the claim.

## Unpacking the Broadband Example

Suppose, purely for illustration, that Community A has a broadband adoption rate of **68 percent**, while the statewide rate is **82 percent**. Those figures by themselves allow us to calculate a difference, but they do not necessarily justify the broader claim.

A KCP would begin with the **claim**: broadband adoption in Community A is lower than the statewide average.

The **evidence** might include the 68 percent community observation and the 82 percent statewide observation. The **source** identifies the datasets or records from which those observations originated. **Context** establishes what population, geography, reporting period, and definition of broadband adoption apply. The **method** explains how the rates were calculated and compared. **Provenance** records where the underlying information originated, when it was obtained, which version was used, and who or what performed the analysis.

The packet might also document **uncertainty and limitations**. Perhaps the community estimate has a significant margin of error. Perhaps one figure comes from a survey while another comes from administrative records. Perhaps more recent local evidence has become available.

The illustrative 68 percent and 82 percent figures are not intended to describe an actual community. Their purpose is to demonstrate how a KCP would distinguish a numerical observation from an evidence-backed knowledge claim.

## A KCP Is Not a Certificate of Truth

This distinction is fundamental to the proposed model. A Knowledge Claim Packet does not certify that a statement is objectively or universally true. Instead, it records what is being claimed and preserves enough information for someone else to inspect why that claim was made.

Consider two seemingly conflicting claims:

> **Community A has adequate broadband availability.**

and

> **Community A continues to experience significant broadband access problems.**

Both claims could potentially be supported by credible evidence. The first might be derived from infrastructure or service-availability data showing that broadband is technically available to most households. The second might be supported by adoption data, affordability measures, household surveys, performance measurements, device availability, or other evidence concerning people's practical ability to use broadband.

The important insight is that **availability, adoption, affordability, performance, and effective access are not necessarily the same thing**.

An information system that tries to reduce those observations to a single true-or-false field risks destroying useful knowledge. A system using Knowledge Claim Packets could instead preserve both claims, their definitions, their supporting evidence, and their provenance. The apparent disagreement can then become something to investigate rather than something the database must hide.

## More Than a Citation

A KCP is also more than a citation. A citation primarily answers the question, **"Where did this information come from?"** That is crucial, but it is only one part of the knowledge problem.

A Knowledge Claim Packet attempts to answer a larger series of questions: What exactly are we claiming? What evidence supports the claim? Where did that evidence originate? How was the conclusion produced? Under what circumstances does the claim apply? What uncertainty or limitations exist? Has the claim subsequently been reviewed, challenged, revised, or superseded?

Conceptually, we can think of this as a chain:

**Source → Evidence → Method → Claim → Interpretation → Action**

Context and provenance accompany that chain.

This creates an important distinction between a conventional database record and the proposed Knowledge Claim Packet. The conventional record helps answer **what does the system know?** The KCP asks the more demanding question: **what does the system claim to know, and what justifies that claim?**

## The Minimum Viable Knowledge Claim Packet

A useful KCP should not require an elaborate knowledge-engineering exercise every time someone records a piece of information. I therefore propose that the minimum viable packet contain five elements:

1. **Claim**: What are we saying?
2. **Evidence**: What observations support the statement?
3. **Source**: Where did the evidence originate?
4. **Context**: Where, when, and under what definitions or circumstances does the statement apply?
5. **Provenance**: How did the information move from its source to this claim?

Richer implementations could add methodology, confidence, uncertainty, authority, geography, time, relationships to other claims, review status, version history, and governance decisions. Those extensions may become important as the concept develops, but they should build upon rather than obscure the simple underlying idea.

## Why Call It a Packet?

The word *packet* emphasizes portability.

Return to our broadband example. The initial observations might begin in public datasets. An analyst could compare them and generate a claim. That claim might subsequently appear in a knowledge graph, a Digital Opportunities Compass assessment, an artificial intelligence response, a funding proposal, or a community-development strategy.

At each step, there is a danger that the claim becomes progressively separated from the evidence and qualifications that originally gave it meaning.

A Knowledge Claim Packet proposes that the important context travel with the claim.

Instead of allowing:

**68% → "This community has a broadband problem"**

to become an unsupported transformation, we preserve the path:

**Source → Observation → Comparison → Claim → Interpretation → Recommendation**

That means when a person eventually encounters the recommendation, they should be able to move backward through the chain.

## The "Why Do You Say That?" Test

This becomes particularly important with artificial intelligence.

Imagine an AI-assisted Digital Opportunities Compass tells a community leader:

> "Broadband adoption appears to be an important digital-opportunity challenge in your community."

The community leader should be able to ask a remarkably simple question:

> **Why do you say that?**

A trustworthy knowledge system should be able to answer.

It should be able to identify the claim underlying its conclusion, show the evidence that supported the claim, explain the method used to interpret that evidence, identify the original sources, establish the relevant geographic and temporal context, and disclose important uncertainty or limitations.

The KCP provides a proposed structure for making that possible.

This is markedly different from asking an artificial intelligence system to manufacture an explanation after it has generated an answer. The evidence chain should already exist as part of the underlying knowledge infrastructure.

## From Data to Connected Data Intelligence

This is where the Knowledge Claim Packet fits naturally within the larger idea of **Connected Data Intelligence (CDI)**.

Connected Data Intelligence is concerned not simply with possessing information, but with making relationships, meaning, context, and provenance visible and usable. A number stored in isolation is data. A number associated with a community and a broadband indicator provides additional information. A comparison may produce a meaningful observation. Connecting that observation to evidence, context, provenance, related claims, and potential consequences begins to turn it into something we can responsibly use for understanding and action.

The KCP provides one potential mechanism for preserving those connections.

Within the proposed **Digital Opportunities Intelligence Network (DOIN)**, Knowledge Claim Packets could eventually connect source evidence to observations, entities, relationships, community indicators, analyses, recommendations, and decisions. A knowledge graph could represent how those things relate, while the KCP would help preserve why particular assertions exist within that graph.

This distinction is important. The graph itself does not make something true. Neither does putting a number in a database, displaying it on a map, or allowing an AI system to retrieve it. Trustworthy knowledge depends on our ability to understand where an assertion came from and why it deserves consideration.

## Provenance as Part of the Knowledge

The larger idea behind the proposed Knowledge Claim Packet is therefore not particularly complicated.

We should stop treating provenance as documentation that we add after creating knowledge.

Instead, **provenance should be part of the knowledge itself**.

That principle becomes increasingly important as information moves through automated analytical pipelines and AI systems. An assertion may travel much farther from its original source than it once did. It may be recombined with other information and used in contexts that its original creator never anticipated.

Knowledge Claim Packets offer a proposed way to maintain the connection between an assertion and the evidence that gives it meaning throughout that journey.

The ultimate goal is not to create more metadata for its own sake. It is to make knowledge more **inspectable, contestable, reusable, and trustworthy**.

When a system tells us something consequential about a community, an organization, an investment, or a policy choice, we should be able to ask:

> **Why do you say that?**

And the knowledge infrastructure should be designed to answer.

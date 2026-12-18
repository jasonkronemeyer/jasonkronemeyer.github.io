---
layout: post
title: "From Software 2.0 to Governed Knowledge: A Research Note on Karpathy, CDI, and DOIN"
date: 2026-12-18
author: Jason Kronemeyer
categories: [research-notes, artificial-intelligence, connected-data-intelligence]
tags: [software-2-0, software-3-0, andrej-karpathy, CDI, DOIN, provenance, knowledge-governance]
status: working-note
revision: cited-edition
---

# From Software 2.0 to Governed Knowledge

## Research question

What does Andrej Karpathy's progression from Software 1.0 to Software 2.0 and Software 3.0 imply for the design of Connected Data Intelligence (CDI) and the proposed Digital Opportunities Intelligence Network (DOIN)? In particular, how should systems distinguish learned or prompted behavior from persistent, authoritative, governed knowledge?

## Background: three programming paradigms

Karpathy's **Software 2.0** thesis describes a transition from programs expressed as human-authored instructions to programs whose behavior is encoded in neural-network parameters learned through optimization. In the conventional **Software 1.0** model, developers write explicit algorithms. In **Software 2.0**, developers increasingly specify training objectives, assemble and curate datasets, select architectures, and evaluate resulting model behavior. The resulting weights implement behavior that cannot always be read as a conventional source-code listing. [1, 2]

Karpathy's later framing of **Software 3.0** extends this argument to large language models, where natural-language prompts become a means of directing general-purpose models. This is a useful conceptual distinction, not a claim that the three paradigms are mutually exclusive or that prompting replaces traditional engineering. Production systems combine conventional software, trained models, prompts, tools, retrieval, tests, and operational controls. Karpathy describes the three programming modes in his 2025 keynote. [3]

A third-party upload described as a Stanford lecture discusses Software 2.0, large language models, prompting as programming, Software 3.0, and the need for external memory; its chapter listing places external memory at approximately 24:02. Because the original Stanford event metadata has not been independently established here, this upload is treated as a contextual source rather than definitive provenance. [4] A separate 2018 Databricks presentation, *Building the Software 2.0 Stack*, provides a more focused statement of the earlier thesis. [2] The independently identifiable 2025 Y Combinator keynote is the stronger primary source for the Software 3.0 framing. [3]

## Central observation

**A model's ability to generate a useful answer is not the same thing as a system's ability to maintain an authoritative, verifiable body of knowledge.** Model weights and prompts can produce or guide behavior, but they do not, by themselves, establish the provenance, permissions, temporal validity, institutional accountability, or durable identity of claims. The RAG literature explicitly identifies provenance and knowledge updating as research challenges, while W3C PROV-O offers a standard representation for provenance metadata. [5, 6]

This distinction motivates a potential role for CDI and DOIN. Rather than treating an AI model as the sole repository of organizational knowledge, a CDI-oriented architecture would preserve claims, evidence, relationships, context, and governance in systems that can be independently inspected and maintained. Agents could then use that governed knowledge to support reasoning and action without becoming its authoritative owner. This is the note’s proposed CDI/DOIN interpretation, not an assertion made by Karpathy.

## Working architectural interpretation

| Layer or paradigm | Primary role | What it does not guarantee on its own |
|---|---|---|
| Software 1.0 | Deterministic rules, workflows, validation, interfaces, and controls | That the encoded rules or underlying facts are correct |
| Software 2.0 | Learned representations and pattern-based inference | Explainable evidence provenance or institutional authority |
| Software 3.0 | Natural-language direction of models and agent workflows | Durable memory, consistent permissions, or claim-level traceability |
| CDI | Proposed approach to connected meaning, relationships, context, and provenance | A particular implementation, model, database, or industry standard |
| DOIN | Proposed interoperable, community-governed knowledge infrastructure applying CDI | That a prototype or governance arrangement is already validated or deployed |

The first three rows summarize Karpathy’s framing. [1, 3] The last two rows are **this research note's interpretation of Jason Kronemeyer's developing concepts**, not categories proposed by Karpathy. They should not be described as “Software 4.0” without a separate argument and careful attribution.

## External memory is necessary but not sufficient

The lecture's discussion of external memory provides a bridge to the CDI/DOIN agenda. Retrieval-augmented generation (RAG), document stores, and long-term agent memory can extend what a model can access. Yet storing more information does not automatically resolve which source is authoritative, whether a statement remains current, who may access it, or what evidence supports a generated conclusion. Lewis and colleagues’ RAG work motivates the distinction between model parameters and retrievable external information, but does not establish that retrieval alone provides institutional governance. [5]

A governed knowledge layer would need to distinguish at least five concerns:

1. **Identity and meaning:** Stable identifiers for entities, claims, concepts, and their relationships, with definitions that can be interpreted across systems.
2. **Evidence and provenance:** Links from claims to source records, transformations, authorship or attribution, and applicable uncertainty. W3C PROV-O is a relevant existing interoperability reference. [6]
3. **Temporal context:** When a fact was observed, asserted, valid, revised, or superseded.
4. **Authority and access:** Who may assert, approve, contest, disclose, or reuse knowledge, including community and Tribal data-governance requirements where applicable. The CARE Principles are an existing Indigenous-led framework; their authority should not be attributed to CDI or DOIN. [7, 8]
5. **Interoperability and portability:** Open representations and interfaces that avoid making one model provider, cloud, graph database, or agent framework the permanent owner of knowledge.

These are proposed design requirements, not demonstrated capabilities of DOIN today.

## Implications for a CDI/DOIN prototype

A practical prototype should test a narrow workflow rather than attempt to create a universal knowledge system immediately. One candidate is a community-infrastructure question requiring an agent to combine a project description, a dated public source, a technical standard, and a local governance decision. The system should return both an answer and a traceable explanation of which claims were used and under what access conditions.

As a proposed study design, rather than a result established by the cited literature, a small evaluation could compare three configurations: (A) an LLM using prompts alone; (B) an LLM with ordinary document retrieval; and (C) an LLM retrieving governed claim records with explicit provenance and policy metadata. Use the same questions and source corpus for each. Measure factual accuracy, correct citation-to-claim alignment, stale-fact detection, access-policy compliance, ability to identify conflicting claims, and portability between at least two model providers. Include adversarial tests with contradictory documents and revoked access permissions.

The proposed Knowledge Claim Packet (KCP) could be examined as a portable packaging mechanism for a claim, its evidence, context, uncertainty, and governance conditions. **KCP is a proposed concept, not an established standard.** Any prototype should compare it with relevant existing approaches, including W3C PROV-O for provenance representation [6], before adopting a new format, and should keep canonical knowledge independent of the specific packet serialization.

## Open research questions

- Which claim-level metadata are essential for trustworthy agent retrieval, and which impose unnecessary overhead?
- How should contradictory claims coexist until an authorized process resolves them?
- Can a model-independent knowledge layer materially improve answer traceability and policy compliance over conventional RAG?
- What is the minimum viable governance model for community-maintained knowledge, including delegated authority and correction rights?
- How can semantic interoperability be tested without assuming that a single ontology or graph representation is universal?
- Which results should be measured at the knowledge layer, rather than conflated with the performance of a particular LLM?

## Provisional conclusion

Karpathy's progression clarifies how the **mechanism of programming** is changing: explicit code, learned parameters, and natural-language direction each provide different ways to specify behavior. The CDI/DOIN research agenda addresses a related but distinct question: **how can the knowledge on which intelligent systems rely remain trustworthy, contextual, portable, and accountable to the people and institutions that steward it?**

This is a promising architectural hypothesis, not yet an empirical finding. The strongest next step is a comparative prototype that tests whether explicit claim provenance and governance improve measurable outcomes relative to ordinary retrieval-based AI systems.

## References

1. Karpathy, Andrej. (2017, November 11). **Software 2.0.** *Medium*. [Original essay](https://karpathy.medium.com/software-2-0-a64152b37c35). Primary source for the distinction between explicit code and neural-network weights.
2. Karpathy, Andrej. (2018). **Building the Software 2.0 Stack.** *Databricks* [recorded presentation]. [Watch](https://www.youtube.com/watch?v=y57wwucbXR8). Primary presentation on datasets, optimization, and tooling.
3. Karpathy, Andrej. (2025, June 17). **Software Is Changing (Again).** *Y Combinator AI Startup School* [keynote]. [Watch on Y Combinator's channel](https://www.youtube.com/watch?v=LCEmiRjPEtQ). Primary presentation for Software 3.0 and programming in natural language.
4. **Andrej Karpathy: “Delete Everything, Keep Attention” | Stanford Lecture.** (n.d.; third-party upload). [Watch](https://www.youtube.com/watch?v=rxv6B7JODTY). Chapter listing identifies Software 2.0 (4:49), Software 3.0 (20:25), and external memory (24:02). **Source caveat:** original event date and Stanford provenance have not been independently verified; do not treat the upload's title or attribution notice as institutional confirmation.
5. Lewis, Patrick, et al. (2020). **Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.** *Advances in Neural Information Processing Systems*, 33, 9459–9474. [Paper](https://arxiv.org/abs/2005.11401). Establishes the parametric/non-parametric memory distinction and identifies provenance and updating challenges.
6. Lebo, Timothy, Sahoo, Satya, and McGuinness, Deborah (eds.). (2013, April 30). **PROV-O: The PROV Ontology.** *World Wide Web Consortium (W3C) Recommendation*. [Specification](https://www.w3.org/TR/prov-o/). Established provenance representation standard, not a CDI-specific invention.
7. Global Indigenous Data Alliance. **CARE Principles for Indigenous Data Governance.** [Official principles](https://www.gida-global.org/careprinciples). Indigenous-led guidance emphasizing Collective Benefit, Authority to Control, Responsibility, and Ethics.
8. Carroll, Stephanie Russo, et al. (2020). **The CARE Principles for Indigenous Data Governance.** *Data Science Journal*, 19, Article 43. [https://doi.org/10.5334/dsj-2020-043](https://doi.org/10.5334/dsj-2020-043). Scholarly account of the principles and their intellectual lineage.

## Attribution and evidence boundaries

- **Karpathy's contributions:** Software 2.0 as learned-weight programming, and his Software 3.0 framing of natural-language programming, are attributed to his own published work and talks [1–3].
- **Prior technical scholarship and standards:** RAG, W3C PROV-O, and the Indigenous-led CARE Principles are cited as existing work [5–8]. None is presented as originating with CDI or DOIN.
- **Jason Kronemeyer's developing concepts:** CDI, DOIN, and the proposed KCP are discussed as developing research ideas. Their placement alongside Karpathy's paradigms, the governance-layer hypothesis, and the suggested evaluation design are interpretive proposals, not claims by Karpathy or validated findings.
- **Source limitation:** This note synthesizes identified published sources and video descriptions; it does not claim a full transcript audit of the Stanford-labeled upload [4].

*Research status: conceptual synthesis and proposed evaluation framework. This note is not a transcript-based analysis or a peer-reviewed validation.*

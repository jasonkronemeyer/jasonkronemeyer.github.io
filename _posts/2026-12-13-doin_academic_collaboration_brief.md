---
layout: page
title: "Evidence-Aware, Community-Governed Knowledge Federation"
subtitle: "Academic Collaboration Brief for the Digital Opportunities Intelligence Network"
author: Jason Kronemeyer
date: 2026-12-13
status: proposed
version: "1.0"
categories:
  - Connected Data Intelligence
  - Research Collaboration
tags:
  - DOIN
  - CDI
  - KCP
  - NSF OKN
  - semantic interoperability
  - provenance
  - knowledge graphs
  - open science
excerpt: "An invitation to academic collaborators to evaluate evidence preservation, semantic fidelity, and community governance across open knowledge infrastructures."
---

# Evidence-Aware, Community-Governed Knowledge Federation

## Academic Collaboration Brief for the Digital Opportunities Intelligence Network (DOIN)

**Research concept lead:** Jason Kronemeyer  
**Proposed initial study:** 90-day design-science feasibility project  
**Application setting:** Michigan's Eastern Upper Peninsula  
**Status:** Invitation to shape a proposed study; no institutional commitments or funding are implied.

## Research opportunity

Knowledge graphs, document intelligence, and AI retrieval systems increasingly make heterogeneous information accessible. Yet exchanging data is not equivalent to preserving knowledge. A source assertion may lose its original context, methodological limitations, provenance, or governing authority as it moves from a document to a graph and then to an AI agent. These problems become particularly consequential when independently managed institutions use different definitions, measures, and permissions to describe the same community conditions.

The **Digital Opportunities Intelligence Network (DOIN)** is a proposed open-source initiative grounded in **Connected Data Intelligence (CDI)**, an approach to connecting information through meaning, relationships, context, and provenance. DOIN's research premise is that interoperable knowledge infrastructure must preserve not only machine-readable assertions but also the evidence and authority required to interpret and use them responsibly. The proposed **Knowledge Claim Packet (KCP)** is one candidate contract for linking a claim to evidence, source, applicability, uncertainty, and governance. KCP is not an adopted standard, and the research explicitly tests whether its requirements can be implemented through existing mechanisms.

The National Science Foundation's **Open Knowledge Network (NSF OKN)** makes this question especially timely. NSF announced a public network of 43 interconnected knowledge graphs in 2026, building on the Prototype Open Knowledge Network (Proto-OKN). Its publicly documented Fabric provides graph discovery, RDF-oriented publication, SPARQL querying, and federation interfaces [10–13]. DOIN should not duplicate those capabilities without evidence of a gap. Instead, we propose to investigate whether an independently governed community knowledge graph can interoperate with OKN-compatible infrastructure while preserving evidence, semantic context, and local authority.

**Central research question:** *Can independently governed community knowledge be represented, validated, published, and federated through open knowledge infrastructure without losing the meaning, evidence, applicability, and authority needed for responsible local decisions?*

## Scholarly contribution and research positioning

The proposed study lies at the intersection of Semantic Web research, provenance-aware data systems, knowledge representation, human-centered AI, community informatics, and data governance. Its contribution is not intended to be a new general-purpose graph database or another standalone AI application. Rather, it will produce an experimentally documented account of **which properties survive cross-format and cross-system transformations, which require extensions, and which depend on governance outside the technical format**.

The work also creates a critical test of the KCP concept. Nanopublications already separate assertions, provenance, and publication information; W3C PROV-O offers established provenance vocabulary [7–9]. A credible KCP contribution must therefore be demonstrated through requirements not adequately covered by these existing models, potentially including contextual applicability, contestation, scoped community authority, or controlled evidence access. The study will not presume originality or necessity in advance.

Two Proto-OKN initiatives offer relevant research comparators. **RURAL-KG**, associated with the University of Alabama, examines rural resilience across health and justice domains, while **SAWGraph**, associated with the University of Maine, links environmental observations and geographic context [15, 16]. Their approaches can inform competency questions and contextual modeling. No collaboration with either project is currently asserted.

## Research questions and testable hypotheses

| Research question | Testable proposition |
|---|---|
| **RQ1: Source-to-graph fidelity** | DGML-derived assertions can be mapped to RDF while preserving critical source identifiers, locations, and qualifiers. |
| **RQ2: Claim-contract coverage** | Nanopublications and PROV-O can represent the minimum KCP requirements, or clearly expose specific unmet requirements. |
| **RQ3: Semantic preservation** | A minimal CDI ontology can distinguish observations, claims, and incompatible definitions across source types. |
| **RQ4: Portable exchange** | OKF 0.3 can carry or reference CDI/KCP knowledge so an independent consumer recovers its required meaning and evidence links. |
| **RQ5: Federated interoperability** | An independently managed CDI RDF graph can meet selected OKN-compatible registry, endpoint, and cross-graph query requirements. |
| **RQ6: Governance continuity** | Challenge, supersession, scoped authority, and publication restrictions can be preserved or enforced across the tested exchange boundary. |

A hypothesis will be rejected for the bounded test corpus when a critical required property cannot be reconstructed, a query silently conflates incompatible definitions, or a restricted payload is disclosed. The study will report failures rather than adjusting the acceptance criteria after observing results.

## Proposed study design

The initial study will use a **preregistered design-science protocol** with a requirements-to-standards crosswalk, controlled test corpus, manually adjudicated reference annotations, and independent-consumer evaluation. It is a feasibility study rather than a statistically representative assessment of all document and graph technologies.

A proposed minimum corpus of **24 artifacts** will include eight document-oriented sources, eight non-DGML structured sources, and eight challenge cases involving disagreement, incomplete evidence, source revisions, or restricted references. At least **40 candidate assertions** will be independently annotated by two reviewers using a codebook for claim identity, semantic relationships, geographic and temporal qualifiers, evidence links, and provenance. Reviewer disagreement will be adjudicated and recorded; the adjudicated corpus is a reference for transformation accuracy, not proof of the truth of each assertion.

The research will compare a direct structured-data ingestion baseline with DGML-assisted document extraction and a separate non-DGML ingestion pathway. It will also test whether removing proposed KCP extensions or OKF profile fields causes required information loss. This design allows us to distinguish benefits of a particular technology from capabilities already provided by established RDF and provenance models.

### Two complementary interoperability experiments

**Track A: Knowledge representation and exchange.** Source artifacts are transformed through DGML or a structured-data connector into a minimal CDI semantic model and claim representation. Selected knowledge is published as an OKF-compatible bundle and consumed in an independently configured environment. Tests examine source traceability, claim identity, semantic qualifiers, evidence relationships, and representation loss.

**Track B: NSF OKN-compatible federation.** The same validated CDI RDF graph is accompanied by registry-compatible metadata and served through a SPARQL endpoint. An independent consumer queries it alongside a second graph. Five preregistered competency questions will test geographic and temporal filtering, source/method recovery, availability-versus-adoption distinctions, challenge and supersession history, and cross-graph joins that do not silently equate incompatible definitions. Testing will begin in local independently configured environments. Public OKN endpoints will be used only when accessible and permitted; local compatibility is not equivalent to official OKN registration or partnership.

Both tracks will use pinned software and specification versions, negative cases, and repeatable test scripts. The study will distinguish syntactic conformance, structural validation, semantic interoperability, and governance-aware interoperability. Verification of a document's integrity will be kept separate from evaluation of whether its evidence supports a claim.

## Evaluation framework

The following are **proposed pilot thresholds**, not established benchmarks or guaranteed results.

| Evaluation dimension | Proposed criterion |
|---|---|
| Critical source traceability | 100% preservation of required source IDs, hashes, and source locations or row references |
| Claim identity and versioning | 100% preservation of critical identifiers and supersession references |
| Semantic fidelity | At least 95% precision and recall against adjudicated typed assertions, with no critical type conflations |
| Evidence relationship fidelity | At least 95% recall; no fabricated supporting evidence |
| Standards conformance | 100% of mandatory RDF/SHACL and applicable OKF tests pass |
| OKN-compatible publication | Required registry metadata, valid RDF, and reachable test query endpoint |
| Federated query correctness | All five critical competency questions answered correctly, with qualifiers and evidence links intact |
| Governance and disclosure | All critical lifecycle cases reconstructable; zero critical restricted-information leaks |
| Architectural independence | Consumer operates without the producer's private database or original extraction runtime |
| Reproducibility | Three successful clean reruns using pinned code and fixtures |

The evaluation report will include denominators, error categories, examples of failed transformations, and limitations of the purposive sample. It will distinguish **locally demonstrated OKN compatibility**, **interaction with live public OKN services**, and **actual network participation**, if any. The last outcome is not assumed.

## Initial application setting

The Eastern Upper Peninsula provides a grounded application context because digital opportunity requires interpreting relationships among broadband availability, adoption, affordability, digital capabilities, institutional resources, and access to education and healthcare. These indicators are often maintained by different organizations with differing measurement practices. The prototype will use publicly shareable or specifically authorized sources and will not infer causal community outcomes from a technical demonstration.

The research setting also creates an opportunity to examine how local institutions can contribute to a larger knowledge network without surrendering authority over their definitions or sensitive information. Community and Tribal knowledge must not be treated as freely publishable simply because it can be represented in RDF. The research will incorporate explicit publication policies, scoped authority, and minimum-disclosure test cases.

## Work plan and collaboration opportunities

| Period | Work package | Main output |
|---|---|---|
| Days 1–20 | Standards review; DGML and nanopublication compatibility; OKN interface inventory | Preregistered requirements, corpus, and architecture decisions |
| Days 15–35 | CDI ontology and validation | RDF/SKOS model, SHACL shapes, competency questions |
| Days 25–50 | Dual-source ingestion and evidence-to-claim mapping | Working transformation pipeline and provenance tests |
| Days 40–65 | OKF exchange and OKN-compatible publication | Portable bundle, RDF graph, registry metadata, SPARQL endpoint |
| Days 55–80 | Governance and adversarial evaluation | Authority, challenge, supersession, and disclosure test results |
| Days 75–90 | Independent federation evaluation and reporting | Reproducibility package, findings, and next-phase research agenda |

Academic collaborators could contribute as **co-investigators, methodological reviewers, ontology and provenance specialists, implementation partners, or independent evaluators**. Especially valuable expertise includes Semantic Web standards and SPARQL federation; nanopublications and verifiable provenance; information extraction and document grounding; research methods and measurement validity; rural/community informatics; and governance of sensitive or community-held knowledge.

The study is also suitable for student research contributions, including reproducible graph-conversion experiments, SHACL validation suites, annotation reliability studies, and federation test harnesses. Scope and supervision would be agreed with participating institutions. Authorship, data stewardship, intellectual-property arrangements, and open-source licensing should be established before collaborative work begins.

## Expected research outputs

The proposed outputs are a standards-and-requirements crosswalk; a KCP/nanopublication compatibility assessment; a minimal CDI ontology and validation suite; dual-path ingestion and claim-mapping reference code; an OKF interoperability profile and bundle; an OKN-compatible RDF graph and registry description; an independently executed evaluation package; and a technical report documenting positive results, failures, and architectural recommendations. Subject to permissions and licensing, code, schemas, permitted test fixtures, and methods will be openly published.

Potential scholarly outputs include a design-science or systems paper on evidence-aware knowledge interoperability, a technical report on claim-contract coverage by existing standards, and a case study of community-governed federation. These are publication opportunities, not promised results. A subsequent proposal could investigate larger cross-domain deployments, longitudinal governance, or community decision outcomes, informed by the feasibility findings.

## Invitation to academic collaborators

We invite researchers and institutions interested in knowledge representation, trustworthy AI, Semantic Web interoperability, and community-centered information infrastructure to help refine the research questions, review the evaluation protocol, and identify appropriate technical contributions. An initial scoping discussion should determine the smallest defensible study, independent evaluation responsibilities, access to suitable test infrastructure, and potential routes to funding and publication.

**The objective is not to invent another knowledge platform. It is to establish, through reproducible research, whether open standards and national knowledge infrastructure can support evidence-aware knowledge that remains meaningful and governed where it originates.**

## Glossary

| Term | Working definition |
|---|---|
| **CDI (Connected Data Intelligence)** | Developing approach to information through semantic relationships, context, provenance, and evidence. |
| **DOIN (Digital Opportunities Intelligence Network)** | Proposed open-source knowledge infrastructure and community applying CDI across domains. |
| **KCP (Knowledge Claim Packet)** | Proposed, not standardized, claim contract linking assertions with evidence, context, provenance, uncertainty, and governance. |
| **DGML (Document Graph Markup Language)** | Document representation format supporting structured semantics and source grounding. |
| **OKF (Open Knowledge Format)** | Emerging open format for portable human- and machine-readable knowledge bundles. |
| **NSF OKN (Open Knowledge Network)** | NSF-supported network of interconnected knowledge graphs and related infrastructure. |
| **OKN Fabric** | Shared services and conventions for graph discovery, hosting, querying, and federation. |
| **Knowledge graph** | Representation of entities or concepts and their typed relationships. |
| **Ontology** | Explicit formal model of concepts, relationships, and constraints. |
| **RDF** | W3C graph data model using subject-predicate-object statements. |
| **SKOS** | W3C model for controlled vocabularies, concepts, and mappings. |
| **SHACL** | W3C language for validating RDF graph constraints. |
| **SPARQL** | Standard query language for RDF graphs. |
| **PROV-O** | W3C ontology for representing provenance. |
| **Nanopublication** | Small RDF publication separating assertion, provenance, and publication metadata. |
| **Provenance** | Record of an information object's origin, production, transformation, and attribution. |
| **Semantic interoperability** | Ability of independent systems to exchange information while preserving intended meaning. |
| **Federation** | Coordinated access or querying across independently managed knowledge resources. |
| **Competency question** | A question used to test whether an ontology and its data support required interpretations. |
| **Gold-standard annotation** | Reviewed reference labels against which system outputs are evaluated; not a guarantee of factual truth. |
| **Design-science research** | Research that develops and evaluates artifacts to investigate practical and theoretical problems. |
| **Scoped authority** | Authority whose applicability is limited by institution, domain, geography, time, or policy. |

## Selected public references

1. [DGML Format Specification](https://github.com/dgml-io/dgml-spec).
2. [DGML Reference Implementation](https://github.com/dgml-io/dgml).
3. [Open Knowledge Format Specification](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md).
4. W3C. [RDF 1.1 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf11-concepts/).
5. W3C. [SKOS Reference](https://www.w3.org/TR/skos-reference/).
6. W3C. [Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/).
7. W3C. [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/).
8. [Nanopublication Guidelines](https://nanopub.net/docs/guidelines).
9. [Nanopublications: A Growing Resource of Provenance-Centric Scientific Linked Data](https://arxiv.org/abs/1809.06532).
10. NSF. [Open Knowledge Network launch](https://www.nsf.gov/tip/updates/nsf-launches-open-knowledge-network-national-open-data), September 2026.
11. NSF. [Open Knowledge Network Roadmap](https://www.nsf.gov/funding/initiatives/convergence-accelerator/updates/nsf-releases-open-knowledge-network-roadmap-report).
12. NSF. [Proto-OKN solicitation](https://www.nsf.gov/funding/opportunities/proto-okn-building-prototype-open-knowledge-network/506169/nsf23-571), archived.
13. [OKN Fabric Architecture and Resource Guide](https://registry.okn.us/reference/fabric/).
14. [OKN Registry Contribution Guidance](https://registry.okn.us/registry/contribute/).
15. [RURAL-KG project datasheet](https://www.proto-okn.net/wp-content/uploads/2024/07/RURAL-KG-UA-JGong.pdf).
16. [SAWGraph project datasheet](https://www.proto-okn.net/wp-content/uploads/2024/05/SAW-Graph-Datasheet.pdf).

*Research status and attribution: CDI and DOIN are developing concepts associated with Jason Kronemeyer's work; KCP is his proposed framework. The study, thresholds, collaborators, and outputs are prospective. This brief does not assert NSF sponsorship or participation in the OKN.*

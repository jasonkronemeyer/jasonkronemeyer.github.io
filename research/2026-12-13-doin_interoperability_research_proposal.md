---
layout: page
title: "Building a Federated, Evidence-Aware Knowledge Infrastructure"
subtitle: "A 90-Day Research Proposal for Standards-Based Interoperability in DOIN"
date: 2026-12-13
author: Jason Kronemeyer
status: proposed
version: "0.2"
categories:
  - Connected Data Intelligence
  - Knowledge Infrastructure
  - Applied Research
tags:
  - DOIN
  - CDI
  - KCP
  - DGML
  - OKF
  - nanopublications
  - interoperability
  - provenance
  - governance
excerpt: "A preregistered, standards-first feasibility study of semantic fidelity, evidence traceability, knowledge exchange, and federated governance."
---

# Building a Federated, Evidence-Aware Knowledge Infrastructure

## A 90-Day Research Proposal for Standards-Based Interoperability in DOIN

**Proposed research lead:** Jason Kronemeyer  
**Research program:** Connected Data Intelligence (CDI) / Digital Opportunities Intelligence Network (DOIN)  
**Duration:** 90 days, contingent on staffing and access to test implementations  
**Status:** Proposed applied research, not an implemented or validated system

## Abstract

Information about community opportunity is fragmented across documents, structured datasets, institutions, and technical systems. Artificial intelligence can extract and synthesize information, but transformation often obscures provenance, source context, conflicting definitions, and the authority under which knowledge may be used. The proposed Digital Opportunities Intelligence Network (DOIN) seeks to address these problems through Connected Data Intelligence (CDI), a cross-domain approach to meaning, evidence, relationships, and governance. This study asks whether existing open specifications can provide the necessary foundation without creating a new, redundant knowledge format.

Over 90 days, the research will evaluate Document Graph Markup Language (DGML), Open Knowledge Format (OKF) 0.3, nanopublications, RDF, SKOS, SHACL, and PROV-O. It will also test the proposed Knowledge Claim Packet (KCP) requirements against established assertion and provenance representations. Using a controlled Eastern Upper Peninsula digital-opportunity corpus, the team will implement two ingestion pathways, a minimal semantic model, a claim representation, a portable publication adapter, and an independent consumer. Evaluation will combine preregistered requirements, a manually adjudicated gold-standard corpus, metamorphic and negative tests, quantitative preservation measures, and governance scenarios. The deliverable is not a production platform, but a reproducible feasibility result with explicit pass, conditional-pass, and fail decisions.

## 1. Problem and significance

Broadband availability, adoption, affordability, digital skills, and access to services are related but are not interchangeable measures. Their sources may differ in geography, observation period, measurement method, and authority. A document-extraction pipeline can preserve a statement's location without proving its validity; a knowledge graph can connect concepts without preserving how each claim was justified; and a portable file format can move information without guaranteeing semantic agreement. A useful community knowledge infrastructure must distinguish these responsibilities.

The proposed DOIN architecture therefore treats source evidence, claim contracts, semantic interpretation, publication, and federation as separate but interoperable concerns. DGML is a candidate document-native source representation; nanopublications and PROV-O are candidates for evidence-aware assertion publication; RDF, SKOS, and SHACL are candidates for semantic modeling and validation; and OKF is a candidate interchange surface. KCP remains a proposed claim contract, not an established standard. The research will test whether KCP's distinctive requirements, particularly applicability, contestation, community authority, and controlled evidence access, can be expressed as profiles of existing standards.

## 2. Aim, objectives, and research questions

**Aim:** Determine whether a minimal, standards-composed DOIN architecture can exchange knowledge between independent implementations while preserving the identity, meaning, provenance, applicability, and governance of consequential claims.

The objectives are to (1) map each mandatory requirement to a published standard or documented gap; (2) evaluate DGML extraction and JSON-LD/RDF mapping; (3) compare KCP requirements with nanopublications and PROV-O; (4) construct a minimal CDI semantic model; (5) test OKF publication and independent consumption; and (6) measure interoperability, disclosure controls, and architectural independence.

The primary research question is: **To what extent can existing open specifications be composed into a federated, evidence-aware knowledge architecture without losing information required for interpretation and governance?**

Supporting questions address (RQ1) DGML-to-RDF fidelity, (RQ2) KCP coverage by nanopublications and provenance standards, (RQ3) semantic consistency across differing definitions, (RQ4) OKF round-trip fidelity, (RQ5) governance and disclosure preservation, and (RQ6) consumer independence from the originating runtime.

## 3. Research design and methodological safeguards

This is a **design-science feasibility study** with a structured standards review and a controlled technical evaluation. The unit of analysis is a *knowledge transfer case*: a source observation or assertion, its contextual and provenance metadata, the transformation path, and the independently interpreted result. The study will not infer the truth of community outcomes merely from successful data exchange, and it will not claim general performance across all document types from a small corpus.

Before implementing transformations, the team will freeze a versioned **requirements register**, **test protocol**, and **evaluation dataset manifest**. Every requirement will have an identifier, rationale, normative or proposed status, source reference, data type, mandatory/optional designation, test fixture, and expected result. Standards-conformance tests will be distinguished from DOIN-specific acceptance tests. Changes after the freeze will be logged with justification and analyzed separately, preventing the team from quietly redefining success after seeing failures.

### 3.1 Source selection and sampling

The pilot will use **at least 24 source artifacts** as a proposed minimum: eight document-centric artifacts suitable for DGML, eight structured records or small datasets ingested without DGML, and eight challenge artifacts selected for ambiguity, disagreement, version changes, restricted references, or incomplete evidence. These are planned sample sizes, not statistically representative estimates. Sources will be public or specifically authorized for research use; if real artifacts cannot be cleared, labeled synthetic fixtures may be used only for engineering edge cases and will be reported separately from real-world evidence.

The corpus will deliberately vary source type, date, geographic scope, granularity, and quality. It will include claims about broadband availability, adoption, affordability, and practical access in the Eastern Upper Peninsula. A source manifest will record URL or repository identifier, retrieval date, license, content hash, version, permitted use, and any redactions. Public-data claims will be checked against their original definitions rather than harmonized silently.

### 3.2 Gold-standard annotation

Two reviewers will independently annotate a stratified subset of **at least 40 candidate assertions** using a written codebook. Annotations will include claim boundaries, subject/predicate/object, qualifiers, observation period, geography, source coordinates or row identifiers, evidence relationships, and whether the assertion is descriptive, inferred, or contested. Disagreements will be adjudicated and preserved in an audit log. The study will report raw agreement and an appropriate chance-corrected measure (for example, Cohen's kappa for categorical labels), with limitations for sparse categories. The adjudicated set becomes the reference against which transformations are scored; it is not treated as proof that the underlying claims are true.

### 3.3 Baselines and ablation tests

The evaluation will compare three paths on the same applicable artifacts: **Baseline A**, direct source-to-structured-record extraction without DGML; **Path B**, DGML-to-semantic-model extraction; and **Path C**, structured non-DGML ingestion. The purpose is not to rank vendors but to determine which capabilities DGML actually adds and whether the canonical CDI representation remains source-neutral. An ablation will remove the proposed KCP extension fields and assess which required provenance, applicability, or governance facts become unrecoverable. A second ablation will export only core OKF fields to distinguish OKF-native interoperability from profile-dependent interoperability.

### 3.4 Independent implementation and reproducibility

The producing and consuming environments will be independently configured, with separate repositories and validation runs. The consumer must not import the producer's private database schema or internal code. All tested specification versions, dependencies, transformation mappings, command invocations, and test fixtures will be pinned and documented. Repeated runs will compare canonicalized outputs and explain expected nondeterminism. A third-party or independently written reader is preferable; where unavailable, the evaluation must explicitly label the independence limitation.

## 4. Hypotheses and falsification conditions

| ID | Hypothesis | Falsification condition |
|---|---|---|
| H1 | DGML-derived assertions can be mapped to the CDI RDF representation with required source traceability. | Required source identifiers, locations, or relationship meanings cannot be reconstructed in tested cases. |
| H2 | Nanopublications plus established provenance vocabulary cover the minimum KCP core. | A mandatory KCP requirement cannot be expressed or validated without a substantively new representation. |
| H3 | A minimal CDI ontology can distinguish observations, claims, and incompatible definitions. | Competency questions produce conflated or incorrectly typed answers. |
| H4 | An OKF bundle can carry resolvable references to CDI/KCP artifacts for an independent consumer. | The consumer cannot reconstruct required identities, semantics, or provenance from the bundle and declared dependencies. |
| H5 | Federation can preserve authority and avoid restricted evidence disclosure in controlled cases. | Unauthorized information is emitted, or authority is reassigned or lost during exchange. |
| H6 | The architecture remains source- and runtime-independent. | Successful consumption requires the original DGML processing runtime or producer's internal database. |

## 5. Work packages, sequencing, and decision gates

| Work package | Timing | Priority | Output | Decision gate |
|---|---|---|---|---|
| WP1. Standards and DGML spike | Days 1–15 | P0 | Requirements register, corpus manifest, DGML extraction/JSON-LD test | Continue only if source traceability can be inspected or a documented alternative exists. |
| WP2. KCP/nanopublication assessment | Days 1–20 | P0 | Coverage matrix, minimal claim profile, ADR | Choose reuse, narrow extension, or independent representation with evidence. |
| WP3. CDI semantic foundation | Days 15–35 | P0 | RDF/SKOS model, SHACL shapes, competency questions | Required model constraints pass against adjudicated fixtures. |
| WP4. Dual-path evidence integration | Days 25–50 | P0 | DGML and non-DGML connectors, claim transformations | Both paths preserve mandatory identity, scope, and provenance fields. |
| WP5. OKF exchange | Days 40–65 | P1 | Version-pinned OKF bundle and DOIN profile | Independent parse and semantic reconstruction tests pass. |
| WP6. Governance and security | Days 55–80 | P1 | Authority, challenge/supersession, export-policy tests | No critical disclosure or authority-preservation failure. |
| WP7. Federation and reporting | Days 75–90 | P1 | Independent consumer, test report, reproducibility package | Go/conditional-go/no-go decision with documented residual risks. |

The first 20 days are a **feasibility gate**, not simply preliminary coding. If the DGML conversion interface or nanopublication compatibility differs materially from expectations, the project will re-scope the adapter while retaining the independent CDI/KCP contract. A limited prototype is preferable to an untestable broad implementation.

## 6. Evaluation protocol and acceptance criteria

The evaluation will report **numerators, denominators, confidence bounds where meaningful, and failure examples**, not only percentage scores. A result that passes syntactic validation but fails semantic interpretation will be reported as a failure of semantic interoperability. The thresholds below are *proposed engineering gates for this bounded pilot*, not published industry benchmarks.

| Dimension | Operational measure | Proposed acceptance gate | Evidence artifact |
|---|---|---|---|
| Source traceability | Required source IDs, hashes, page/coordinate or row references preserved ÷ applicable required references | **100%** on adjudicated critical fixtures | Source-to-claim trace report |
| Claim identity and version | Correct persistent IDs and version/supersession links ÷ tested required links | **100%** | Identity round-trip tests |
| Semantic fidelity | Correctly recovered required typed triples and qualifiers ÷ gold-standard required items; report precision and recall separately | **≥95% precision and recall**, with **zero critical type conflations** | RDF graph diff and adjudicated error log |
| Evidence relationship fidelity | Correct support/challenge/evidence links ÷ required gold-standard links | **≥95% recall**, no invented supporting evidence | Claim-evidence comparison |
| Structural validity | Mandatory RDF/SHACL and OKF conformance cases passing ÷ applicable cases | **100% mandatory cases** | Machine-readable validator output |
| Independent consumption | Required competency questions answered correctly from exported bundle and declared dependencies | **100% critical questions**; report all noncritical failures | Consumer test report |
| Governance history | Register, review, challenge, supersede events reconstructed in order with actors/scope | **100% of scripted scenarios** | Event replay and audit trace |
| Disclosure control | Unauthorized restricted payloads or sensitive metadata emitted in negative tests | **Zero critical leaks** | Red-team export test log |
| Architectural independence | Consumer operates without original producer runtime, database, or private credentials | **Pass/fail** | Clean-environment deployment record |
| Reproducibility | Successful reruns from pinned code, manifests, and fixtures | **3 consecutive successful clean runs** | Reproducibility log |

**Metric definitions.** Semantic precision is the proportion of produced typed assertions judged correct; semantic recall is the proportion of required reference assertions recovered. Missing mandatory qualifiers (such as geography or observation period) count as incorrect, not partially correct, for critical cases. Source traceability counts only verifiable references to an actual source artifact or declared evidence metadata; a plausible but unresolvable citation is a failure. A successful export is not evidence that the receiving party is authorized to access the underlying evidence.

### 6.1 Negative, adversarial, and metamorphic tests

The test suite will include: (1) two sources with conflicting definitions of broadband availability; (2) a changed source document with an obsolete hash; (3) a claim with no supporting evidence; (4) an apparently verified claim whose underlying method is inadequate; (5) a superseded claim that must remain historically inspectable; (6) a restricted evidence reference with public metadata; (7) a malformed or unknown OKF extension; (8) an inaccessible external evidence URI; and (9) a source whose dates or geographic scope do not match the queried claim. Metamorphic tests will check that reordering unrelated source elements, changing presentation formatting, or changing repository location does not silently alter canonical claim meaning. Conversely, changing a material value or source version must produce a detectable revision.

### 6.2 Trust and epistemic assessment

The team will separately record **integrity verification**, **provenance completeness**, **evidence adequacy**, and **governance status**. These must not be collapsed into a single truth score. A digitally intact source can support a disputed or weak claim. Reviewers will use a short evidence rubric covering method transparency, directness, temporal fit, geographic fit, and stated uncertainty. The rubric is a pilot assessment instrument, not a validated universal measure of truth.

### 6.3 Interoperability levels

Results will be reported at four levels: **L1 syntactic** (the consumer parses the bundle); **L2 structural** (identifiers, schemas, and required fields validate); **L3 semantic** (typed relationships, qualifiers, and competency answers are preserved); and **L4 governance-aware** (authority, lifecycle, access constraints, and dispute status remain correctly represented). A claim of successful DOIN interoperability requires L3 for the critical test set; a claim of governance-aware federation requires L4 as well.

### 6.4 Decision rules

A **go** decision requires all critical safety, identity, traceability, validation, and independence gates to pass, plus the stated semantic performance thresholds. A **conditional go** is appropriate when critical gates pass but noncritical interoperability or coverage thresholds are missed and the deficiencies have bounded remedies. A **no-go** follows any critical disclosure failure, inability to preserve source identity, inability to interpret required semantic relationships, or dependence on an undisclosed proprietary producer interface. The final report will not convert a conditional result into a general claim of validated interoperability.

## 7. Analysis and reporting

Analysis will be primarily descriptive because the corpus is a purposive engineering sample rather than a probability sample. The team will report performance by source class, transformation path, relationship type, and failure severity, including confusion matrices for semantic labels where sample sizes permit. Paired comparisons between direct and DGML-assisted paths will be reported as observed differences with uncertainty, not as causal or generalizable vendor-performance claims. If confidence intervals are reported, their assumptions and the small-sample limitations will be stated. Every failure will receive a category: source ambiguity, extraction error, mapping error, schema deficiency, unavailable evidence, governance conflict, or consumer interpretation error.

The research will maintain an evidence ledger linking each architectural conclusion to a test case, measured result, public standard, or explicit design inference. The final publication will distinguish **specification-supported capability**, **prototype-demonstrated capability**, **unverified assumption**, and **recommended future work**.

## 8. Governance, ethics, and open-science practice

The study will minimize collection of personal and sensitive information. Publicly shareable broadband and community-resource materials will be preferred; any restricted material will require authorization and will not be placed in the public reproducibility package. Publication policy checks will evaluate both payload and metadata leakage. Community and Tribal knowledge must not be presumed open or transferable solely because it can be technically represented; authority and permitted use require explicit treatment. The prototype will not claim that a shared semantic vocabulary supersedes an institution's or community's own definitions.

Source code, schemas, test definitions, and permissible fixtures should be published under appropriate open licenses, with a software bill of materials and documented dependency versions. Source documents and derived datasets must retain their own licenses and attribution. If the team creates synthetic challenge cases, these will be clearly labeled and kept separate from empirical source artifacts.

## 9. Team, resources, and feasibility

The proposed core team comprises a research/architecture lead, semantic knowledge engineer, integration engineer, provenance/governance specialist, and part-time evaluation support. Roles may overlap, but independent review of gold-standard annotations and critical test outcomes should be maintained. Required resources include a version-controlled repository, isolated test environments, a standards-conformant RDF toolchain, DGML reference tooling, OKF validators or a documented conformance harness, and a reproducible build process. The proposal does not assume committed external partners, donated services, or confirmed funding.

The 90-day schedule is feasible only as a bounded proof of concept. Production authorization, comprehensive cross-domain ontologies, large-scale agent orchestration, formal causal inference, and a complete community governance regime are outside scope.

## 10. Deliverables and dissemination

The project will produce: **D1** a preregistered requirements and evidence crosswalk; **D2** an architecture and standards decision log; **D3** a KCP/nanopublication compatibility assessment; **D4** a minimal CDI ontology and SHACL suite; **D5** dual-path ingestion and claim-mapping code; **D6** a version-pinned OKF profile and reference bundle; **D7** an independent-consumer evaluation package with negative tests; and **D8** a final findings report and next-phase roadmap. Each deliverable will include its acceptance tests and known limitations.

The final report will present the results against the hypotheses, document deviations from the preregistered plan, publish failure cases where licensing permits, and recommend which components DOIN should reuse, profile, extend, replace, or defer. A concise public research briefing may accompany the technical artifacts, but no claim of production readiness will be made solely on the basis of the prototype.

## 11. Expected contribution and conclusion

The principal contribution is an empirically documented account of **where open knowledge standards interoperate and where they fail to preserve the meaning, evidence, or governance that communities need**. If the tested components work together, DOIN gains a defensible architectural foundation without inventing redundant infrastructure. If they do not, the resulting gap analysis will provide concrete justification for narrowly scoped new work. Either outcome advances the central objective: an open, federated knowledge commons in which knowledge can move between systems without becoming detached from the reasons, definitions, and responsibilities that give it meaning.

## References and specification baselines

The following are public technical sources and research references. Repository links may evolve; the study must record the exact commit or release evaluated before tests begin.

1. DGML. [DGML Format Specification](https://github.com/dgml-io/dgml-spec). Public specification and status documentation.
2. DGML. [DGML Reference Implementation](https://github.com/dgml-io/dgml). Public implementation and tooling.
3. Open Knowledge Format. [OKF Specification](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md). Version 0.3 is the proposed study baseline, subject to commit pinning.
4. W3C. [RDF 1.1 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf11-concepts/).
5. W3C. [SKOS Simple Knowledge Organization System Reference](https://www.w3.org/TR/skos-reference/).
6. W3C. [Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/).
7. W3C. [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/).
8. Nanopublication community. [Nanopublication Guidelines](https://nanopub.net/docs/guidelines).
9. Nanopublications research. [Nanopublications: A Growing Resource of Provenance-Centric Scientific Linked Data](https://arxiv.org/abs/1809.06532).

**Attribution and status note:** CDI and DOIN are developing concepts associated with Jason Kronemeyer's work; KCP is his proposed framework, not an established standard. The architecture, sample sizes, thresholds, and schedule in this document are research design choices, not findings or commitments by external organizations.

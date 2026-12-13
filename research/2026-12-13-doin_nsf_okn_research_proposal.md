---
layout: page
title: "Building a Federated, Evidence-Aware Knowledge Infrastructure"
subtitle: "A 90-Day DOIN Research Proposal Incorporating NSF Open Knowledge Network Interoperability"
author: Jason Kronemeyer
date: 2026-12-13
status: proposed
version: "0.3"
categories:
  - Connected Data Intelligence
  - Applied Research
tags:
  - DOIN
  - CDI
  - KCP
  - DGML
  - OKF
  - NSF OKN
  - interoperability
  - provenance
  - community governance
excerpt: "A standards-first feasibility study of evidence-aware knowledge representation and federation with NSF OKN-compatible infrastructure."
---

# Building a Federated, Evidence-Aware Knowledge Infrastructure

## A 90-Day DOIN Research Proposal Incorporating NSF Open Knowledge Network Interoperability

**Proposed research lead:** Jason Kronemeyer  
**Research program:** Connected Data Intelligence (CDI) / Digital Opportunities Intelligence Network (DOIN)  
**Duration:** 90 days, contingent on staffing and technical access  
**Status:** Proposed research; no NSF affiliation, funding, or OKN participation is implied.

## Abstract

Information about community opportunity is fragmented across documents, datasets, organizations, and technical systems. Artificial intelligence can extract and combine information, but its transformations may obscure source evidence, contextual definitions, uncertainty, and the authority governing a claim. The proposed Digital Opportunities Intelligence Network (DOIN), grounded in Connected Data Intelligence (CDI), seeks to preserve those relationships while enabling communities to learn from and act upon shared knowledge.

This 90-day design-science feasibility study evaluates whether existing open standards can provide a practical foundation. It examines Document Graph Markup Language (DGML) for document-grounded extraction; nanopublications and W3C PROV-O for claim provenance; RDF, SKOS, and SHACL for semantic representation and validation; and Open Knowledge Format (OKF) 0.3 for portable exchange. It tests the proposed Knowledge Claim Packet (KCP) against these established mechanisms rather than presuming a new serialization is needed.

The study additionally investigates interoperability with the National Science Foundation's Open Knowledge Network (NSF OKN). The public OKN Fabric already provides graph discovery, hosting, SPARQL query, and federation capabilities [10, 13]. The research will therefore distinguish **representation portability** from **network interoperability** and evaluate both through controlled experiments. Expected outputs include a requirements-to-standards crosswalk, minimal CDI ontology, claim profile, dual-source pipeline, OKF bundle, OKN-compatible RDF graph, independent-consumer tests, and a reproducible evaluation report. The aim is to establish what DOIN can reuse, what it must extend, and what remains unproven.

## 1. Background and significance

Broadband availability, household adoption, affordability, digital capabilities, and access to services are connected community concerns but not interchangeable measurements. Sources differ in geography, observation period, methods, definitions, and institutional authority. A document extraction system may preserve the location of a statement without demonstrating its validity. A knowledge graph may connect concepts without preserving how a particular assertion was justified. A portable bundle may move information without ensuring that another institution interprets it correctly. A community knowledge infrastructure must address these distinctions rather than treating data movement as equivalent to knowledge interoperability.

The proposed DOIN architecture separates source evidence, claims, semantic interpretation, publication, and federation. DGML offers a candidate document-native representation and grounding mechanism [1, 2]. Nanopublications and PROV-O offer established patterns for assertion publication and provenance [7–9]. RDF, SKOS, and SHACL provide interoperable graph representation, vocabulary mapping, and validation [4–6]. OKF offers an emerging portable knowledge interchange format [3]. KCP is a proposed claim-centered contract connecting evidence, context, uncertainty, provenance, and governance; its novelty and technical necessity remain research questions.

### 1.1 Connection to NSF OKN

NSF announced the public launch of its Open Knowledge Network in September 2026, describing 43 interconnected knowledge graphs [10]. Its earlier Proto-OKN program supported domain-specific graphs and an interconnecting fabric [11, 12]. The published OKN Fabric guide describes a registry, RDF graph deployment, SPARQL and Triple Pattern Fragments endpoints, federated querying, versioned graph repositories, and agent-oriented access [13]. These are precisely the infrastructure capabilities DOIN should evaluate before proposing its own federation services.

**The proposed relationship is interoperability, not dependency or institutional affiliation.** DOIN should retain authority over its canonical semantics, evidence contracts, access policies, and community governance while testing OKN-compatible publication and query interfaces. The Fabric documentation is a working draft and identifies both implemented and planned capabilities. This study will verify actual behavior rather than assume every documented interface is operational. A locally compatible graph is not automatically an accepted NSF OKN node.

RURAL-KG, led by researchers at the University of Alabama, addresses cross-domain rural resilience through health and justice data [15]. SAWGraph, led by researchers at the University of Maine, links environmental observations, geographic context, and exposure questions [16]. Both offer relevant methodological comparators for DOIN's Eastern Upper Peninsula use case. Neither is represented here as an established partner.

## 2. Aim, objectives, and research questions

**Primary aim:** Determine whether an independently governed community knowledge network can contribute to and benefit from standards-based national knowledge federation while preserving meaning, provenance, applicability, and authority.

The objectives are to (1) map mandatory DOIN requirements to existing standards and documented gaps; (2) evaluate DGML-to-RDF fidelity; (3) compare KCP with nanopublications and PROV-O; (4) develop a minimal CDI semantic model; (5) test OKF portable exchange; (6) test NSF OKN-compatible graph publication and federation; and (7) quantify semantic, evidentiary, governance, and security outcomes.

The primary research question is: **Can open standards be composed into a federated, evidence-aware knowledge architecture that preserves the information necessary for local interpretation and governance?**

Supporting questions examine: **RQ1**, document-to-graph traceability; **RQ2**, KCP coverage by existing claim/provenance standards; **RQ3**, semantic alignment without conflating incompatible definitions; **RQ4**, OKF round-trip fidelity; **RQ5**, governance and access preservation; **RQ6**, independence from originating runtimes; and **RQ7**, OKN-compatible discovery, SPARQL querying, and cross-graph evidence recovery.

## 3. Research design and methodology

The study uses an applied design-science approach, combining standards analysis, prototype construction, controlled technical tests, and independent evaluation. The unit of analysis is a *knowledge transfer case*: an observation or claim, its source and qualifiers, its transformation path, and the interpretation recovered by an independent consumer. Technical interoperability will not be treated as proof that a substantive community claim is true.

### 3.1 Preregistration and requirements traceability

Before coding transformations, the team will freeze a versioned requirements register, test protocol, and dataset manifest. Every requirement will carry an identifier, normative or proposed status, source reference, expected data type, mandatory/optional classification, test fixture, and expected result. Standards-conformance tests will be reported separately from DOIN-specific requirements. Subsequent changes will be logged with rationale and evaluated separately to prevent post hoc redefinition of success.

### 3.2 Corpus and gold-standard annotations

The proposed corpus contains at least **24 source artifacts**: eight document-oriented artifacts suitable for DGML, eight structured sources ingested without DGML, and eight challenge artifacts covering disagreement, missing evidence, version changes, and restricted references. These purposive counts support feasibility testing, not statistical representativeness. Sources will be public or specifically authorized. Synthetic edge-case fixtures, if used, will be explicitly labeled and evaluated separately.

Two reviewers will independently annotate a stratified subset of at least **40 candidate assertions**. The annotation codebook will define claim boundaries, subject/predicate/object, qualifiers, observation period, geography, source location or row identifier, evidence links, and contestation status. Disagreements will be adjudicated and logged. The report will provide raw agreement and an appropriate chance-corrected agreement measure where meaningful. The adjudicated annotations will be the reference for transformation fidelity, not a declaration that the source claims are factually correct.

### 3.3 Baselines and ablation tests

The same applicable artifacts will be tested through direct structured extraction, DGML-assisted document extraction, and a separate non-DGML structured-data connector. An independent RDF/SPARQL endpoint will serve as a baseline for OKN-compatible federation, preventing graph-model correctness from being mistaken for Fabric-specific performance. Ablations will remove KCP extension fields and then OKF-specific extensions to measure which essential properties are lost without them.

### 3.4 Two independently scored interoperability tracks

**Track A: Representation portability.** Source documents and datasets are converted to CDI/KCP representations, published through OKF, and consumed by an independent reader. The experiment measures identifier stability, source traceability, semantic fidelity, context preservation, and profile-dependent information loss.

**Track B: Network federation.** The same validated CDI RDF graph is described with OKN-compatible registry metadata, hosted through an independent SPARQL endpoint, and queried jointly with a second graph. The experiment measures graph discoverability, endpoint conformance, federated query correctness, evidence-link recovery, governance context, and freshness. The study will first use independently configured local environments. Public OKN endpoints will be tested only where permitted and available. Results will distinguish local compatibility, public endpoint interaction, and actual OKN registry participation, if any [13, 14].

Five preregistered SPARQL competency questions will ask the consumer to: retrieve claims for a specified geography and period; recover each claim's source and method; distinguish broadband availability from adoption; retrieve challenge and supersession history; and join information across graphs without equating incompatible definitions. Where a suitable public OKN graph is unavailable, an independently hosted public-data reference graph will be used and the limitation disclosed.

### 3.5 Reproducibility and negative testing

The team will pin specification versions, repository commits, dependency versions, mapping rules, source manifests, and validation tools. Three clean reruns will test reproducibility. Negative and metamorphic cases will include changed document hashes, missing evidence, inconsistent geography, stale observation periods, conflicting definitions, superseded claims, inaccessible evidence URIs, malformed extensions, and attempted restricted-data disclosure. Formatting-only changes must not silently alter claim meaning; material source changes must produce a detectable revision.

## 4. Hypotheses and falsification

| ID | Hypothesis | Falsification condition |
|---|---|---|
| H1 | DGML-derived assertions can be mapped to CDI RDF with required source traceability. | Critical source identifiers, locations, or relationship meanings cannot be recovered. |
| H2 | Nanopublications and PROV-O can express the minimum KCP core. | A mandatory KCP property requires a substantively new incompatible representation. |
| H3 | A minimal CDI ontology distinguishes observations, claims, and differing definitions. | Critical competency queries conflate entities or qualifiers. |
| H4 | OKF can exchange references to CDI/KCP artifacts without semantic loss. | An independent consumer cannot reconstruct required identities, evidence, or relationships. |
| H5 | Federation can preserve scoped authority and prevent unauthorized disclosure. | Required authority history is lost or a critical restricted payload is exposed. |
| H6 | The consumer can operate independently of the producer's runtime and database. | Consumption requires the originating DGML runtime or private schema. |
| H7 | DOIN knowledge can satisfy OKN-compatible discovery and federated query conventions. | Mandatory metadata or endpoint tests fail, or cross-graph queries lose required context or evidence links. |

## 5. Work packages and 90-day plan

| Work package | Timing | Priority | Deliverable and decision gate |
|---|---|---|---|
| WP1. Standards and OKN/DGML assessment | Days 1–15 | P0 | Requirements crosswalk, OKN interface inventory, DGML extraction and JSON-LD spike; proceed only with inspectable source traceability. |
| WP2. KCP versus nanopublications | Days 1–20 | P0 | Compatibility matrix and representation ADR; choose reuse, profile, or documented new extension. |
| WP3. CDI semantic foundation | Days 15–35 | P0 | RDF/SKOS ontology, SHACL shapes, adjudicated competency questions. |
| WP4. Dual-path evidence integration | Days 25–50 | P0 | DGML and non-DGML connectors, claim transformations, provenance tests. |
| WP5. OKF and OKN-compatible publication | Days 40–65 | P1 | OKF bundle, DOIN profile, RDF graph, registry metadata, SPARQL endpoint. |
| WP6. Governance and security | Days 55–80 | P1 | REGISTER, REVIEW, CHALLENGE, SUPERSEDE events; policy-controlled export tests. |
| WP7. Federation and evaluation | Days 75–90 | P1 | Independent consumer, cross-graph SPARQL results, final test report and roadmap. |

The first 20 days are a decision gate. If DGML interfaces or nanopublication compatibility differ materially from expectations, the project will narrow or replace the relevant adapter without compromising the independent CDI/KCP model. The 90-day duration is a proposed bounded feasibility period, not a validated engineering estimate.

## 6. Evaluation criteria and acceptance thresholds

The study will report numerators, denominators, observed failure examples, and uncertainty where appropriate. The following thresholds are **proposed pilot acceptance gates**, not externally validated industry benchmarks.

| Dimension | Measure | Proposed gate |
|---|---|---|
| Source traceability | Required source IDs, hashes, page/coordinate or row references recovered | **100%** of critical fixtures |
| Claim identity | Persistent IDs, versions, and supersession links preserved | **100%** |
| Semantic fidelity | Gold-standard typed triples and required qualifiers; precision and recall reported separately | **≥95%** precision and recall; zero critical type conflations |
| Evidence fidelity | Correct support, challenge, and evidence relationships | **≥95%** recall; no invented support |
| Structural validity | Mandatory RDF/SHACL and OKF conformance cases | **100%** mandatory tests |
| OKN-compatible publication | Valid RDF, mandatory registry metadata, reachable test SPARQL endpoint | **100%** mandatory checks |
| Federated query correctness | Gold-standard answers to five preregistered SPARQL questions | **100%** critical queries |
| Federated provenance | Required claim-evidence-authority links recovered after federation | **100%** critical links |
| Governance history | Actor, scope, and event order recovered in scripted lifecycle tests | **100%** critical scenarios |
| Disclosure controls | Restricted payload or sensitive metadata exposed by exports or graph endpoints | **Zero** critical leaks |
| Architectural independence | Consumer runs without producer runtime, database, or private credentials | Pass/fail |
| Reproducibility | Clean reruns from pinned code and fixtures | **Three** successful runs |

Semantic precision is the proportion of produced typed assertions judged correct; recall is the proportion of required reference assertions recovered. Missing mandatory geography or time qualifiers counts as an incorrect critical assertion. A plausible but unresolvable citation fails source traceability. Successful cryptographic integrity verification is recorded separately from the adequacy of evidence supporting the claim.

Interoperability will be classified at four levels: **L1 syntactic**, the consumer parses the representation; **L2 structural**, required schemas and identifiers validate; **L3 semantic**, relationships and competency answers retain meaning; and **L4 governance-aware**, authority, lifecycle, and policy context remain correctly represented. Track A and Track B will be scored independently. The project will not claim full DOIN interoperability unless the critical L3 tests pass, or governance-aware federation unless L4 also passes.

A **go** recommendation requires all critical source identity, structural validity, semantic, disclosure, and independence gates to pass. **Conditional go** applies where critical gates pass but bounded noncritical gaps remain. **No-go** follows critical disclosure, unrecoverable source identity, semantic conflation, or unavoidable proprietary producer dependence. A local OKN-compatible demonstration alone cannot justify a claim of official NSF OKN integration.

## 7. Analysis, governance, and ethics

The study is a purposive technical feasibility evaluation, not a statistically representative performance trial. Results will be stratified by source class, transformation path, relationship type, and failure severity. The report will identify source ambiguity, extraction error, semantic mapping error, missing schema support, unavailable evidence, governance conflict, and consumer interpretation error separately. It will maintain an evidence ledger distinguishing specification-supported capabilities, prototype-demonstrated findings, unverified assumptions, and design recommendations.

The prototype will prefer publicly shareable EUP digital-opportunity sources and minimize collection of personal or sensitive information. Restricted information must not enter public OKF bundles or RDF endpoints. Community and Tribal knowledge will not be presumed freely transferable simply because it can be represented in RDF. Authority, permitted use, and local definitions must remain explicit. Any synthetic engineering cases will be labeled and excluded from empirical claims. Code, schemas, permitted fixtures, and validation rules should be openly published with appropriate licenses and dependency documentation.

## 8. Team and deliverables

The proposed team includes a research/architecture lead, semantic knowledge engineer, integration engineer, provenance/governance specialist, and part-time independent evaluation support. Roles may overlap, but critical annotations and test judgments should receive independent review. No external institutional partnership or funding is assumed.

Eight principal deliverables are planned: **D1**, preregistered standards and requirements crosswalk; **D2**, architecture and decision log; **D3**, KCP/nanopublication assessment; **D4**, CDI ontology and SHACL suite; **D5**, dual-source ingestion and claim-mapping prototype; **D6**, OKF profile and OKN-compatible graph/registry artifacts; **D7**, independent-consumer and federated-query evaluation package; and **D8**, final research findings, NSF OKN compatibility assessment, and next-phase roadmap.

The project will not attempt production-scale federation, autonomous agent orchestration, comprehensive ontologies, causal evaluation of broadband interventions, or a complete community governance regime. Its goal is to produce evidence that can justify or reject the next engineering investment.

## 9. Expected contribution and conclusion

The strongest potential contribution is not another knowledge graph. It is a reproducible account of whether **source evidence, contextual meaning, claim identity, and community authority survive publication and federation across independently managed systems**. NSF OKN already offers substantial national graph infrastructure; DOIN can focus its research on the knowledge contracts and governance needed for communities to participate without surrendering local control. If the proposed standards compose successfully, the project can reuse existing infrastructure. If they fail, the documented gaps can justify narrow, evidence-based extensions rather than a new competing platform.

The central proposition is therefore: **Can an independently governed community knowledge network interoperate with a national Open Knowledge Network while retaining the evidence, meaning, and authority that make its knowledge useful locally?** The 90-day study will answer that question within a defined corpus and set of testable technical conditions, while clearly identifying what remains for subsequent research.

## References

1. DGML. [DGML Format Specification](https://github.com/dgml-io/dgml-spec).
2. DGML. [DGML Reference Implementation](https://github.com/dgml-io/dgml).
3. Open Knowledge Format. [OKF Specification](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md). Version 0.3 is the proposed baseline, subject to commit pinning.
4. W3C. [RDF 1.1 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf11-concepts/).
5. W3C. [SKOS Reference](https://www.w3.org/TR/skos-reference/).
6. W3C. [Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/).
7. W3C. [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/).
8. Nanopublication community. [Nanopublication Guidelines](https://nanopub.net/docs/guidelines).
9. Nanopublications research. [Nanopublications: A Growing Resource of Provenance-Centric Scientific Linked Data](https://arxiv.org/abs/1809.06532).
10. U.S. National Science Foundation. [NSF launches the Open Knowledge Network](https://www.nsf.gov/tip/updates/nsf-launches-open-knowledge-network-national-open-data), September 25, 2026.
11. U.S. National Science Foundation. [Open Knowledge Network Roadmap](https://www.nsf.gov/funding/initiatives/convergence-accelerator/updates/nsf-releases-open-knowledge-network-roadmap-report), 2022.
12. U.S. National Science Foundation. [Building the Prototype Open Knowledge Network](https://www.nsf.gov/funding/opportunities/proto-okn-building-prototype-open-knowledge-network/506169/nsf23-571), archived solicitation.
13. NSF OKN. [OKN Fabric Architecture and Resource Guide](https://registry.okn.us/reference/fabric/), working draft.
14. NSF OKN. [Contribute to the Registry](https://registry.okn.us/registry/contribute/).
15. Proto-OKN. [RURAL-KG datasheet](https://www.proto-okn.net/wp-content/uploads/2024/07/RURAL-KG-UA-JGong.pdf).
16. Proto-OKN. [SAWGraph datasheet](https://www.proto-okn.net/wp-content/uploads/2024/05/SAW-Graph-Datasheet.pdf).

**Attribution and status:** CDI and DOIN are developing concepts associated with Jason Kronemeyer's work. KCP is his proposed framework, not an established standard. All schedules, thresholds, integrations, and institutional relationships described as proposed remain unvalidated until tested or formally agreed.

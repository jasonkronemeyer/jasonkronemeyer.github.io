---
layout: post
title: "Evidence-Aware, Community-Governed Knowledge Federation"
subtitle: "Academic Collaboration Brief for the Digital Opportunities Intelligence Network"
author: Jason Kronemeyer
date: 2026-12-13
status: proposed
version: "1.1"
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
  - Tribal Data Sovereignty
  - FAIR and CARE
  - data governance
excerpt: "An invitation to academic collaborators to evaluate evidence preservation, semantic fidelity, and community and sovereign governance across open knowledge infrastructures."
---

## Academic Collaboration Brief for the Digital Opportunities Intelligence Network (DOIN)

**Research concept lead:** Jason Kronemeyer  
**Proposed initial study:** 90-day design-science feasibility project  
**Application setting:** Michigan's Eastern Upper Peninsula  
**Status:** Invitation to shape a proposed study; no institutional commitments or funding are implied.

## Research opportunity

Knowledge graphs, document intelligence, and AI retrieval systems increasingly make heterogeneous information accessible. Yet exchanging data is not equivalent to preserving knowledge. A source assertion may lose its original context, methodological limitations, provenance, or governing authority as it moves from a document to a graph and then to an AI agent. These problems become particularly consequential when independently managed institutions use different definitions, measures, and permissions to describe the same community conditions.

They are more consequential still when the governing authority is a sovereign Tribal Nation. Indigenous-led scholarship holds that Indigenous Peoples have inherent rights to govern data about their peoples, lands, and resources, and that open-data and data-sharing practices have not always accounted for those rights [1–3]. Whether federated knowledge infrastructure can respect such authority in practice, rather than only in policy statements, is an open technical and sociotechnical question that this proposal treats as a research dimension.

The **Digital Opportunities Intelligence Network (DOIN)** is a proposed open-source initiative grounded in **Connected Data Intelligence (CDI)**, an approach to connecting information through meaning, relationships, context, and provenance. DOIN's research premise is that interoperable knowledge infrastructure must preserve not only machine-readable assertions but also the evidence and authority required to interpret and use them responsibly. The proposed **Knowledge Claim Packet (KCP)** is one candidate contract for linking a claim to evidence, source, applicability, uncertainty, and governance. KCP is not an adopted standard, and the research explicitly tests whether its requirements can be implemented through existing mechanisms.

The National Science Foundation's **Open Knowledge Network (NSF OKN)** makes this question especially timely. NSF announced a public network of 43 interconnected knowledge graphs in 2026, building on the Prototype Open Knowledge Network (Proto-OKN). Its publicly documented Fabric provides graph discovery, RDF-oriented publication, SPARQL querying, and federation interfaces [4–7]. DOIN should not duplicate those capabilities without evidence of a gap. Instead, we propose to investigate whether an independently governed community knowledge graph can interoperate with OKN-compatible infrastructure while preserving evidence, semantic context, and local authority.

**Central research question:** *Can independently governed community and sovereign knowledge be represented, validated, exchanged, and federated through open knowledge infrastructure without losing the meaning, evidence, applicability, and governing authority necessary for responsible use?*

Community governance and Tribal sovereignty are related but distinct. Community governance may arise through organizational policies, collaborative agreements, and participatory processes. Tribal Data Sovereignty concerns the inherent authority of Indigenous Peoples and sovereign Tribal Nations over data and knowledge relating to their peoples, territories, resources, and collective interests [1, 2]. It should not be reduced to conventional institutional ownership, privacy protection, or consent management. This brief therefore treats sovereign governance as a testable property of federated knowledge infrastructure, not as a supplementary policy requirement.

This brief introduces **Federation Without Dispossession** as a proposed DOIN design principle, informed by Indigenous Data Sovereignty scholarship [1, 2] and intended for further research and refinement. It is not presented as an established Indigenous governance framework. *Participation in shared knowledge infrastructure should not require sovereign communities to surrender governing authority, unrestricted access to source information, or control over permitted downstream uses.* Whether this principle can be realized with existing open standards is what the study will examine.

## Scholarly contribution and research positioning

The proposed study lies at the intersection of Semantic Web research, provenance-aware data systems, knowledge representation, human-centered AI, community informatics, and data governance. Its contribution is not intended to be a new general-purpose graph database or another standalone AI application. Rather, it will produce an experimentally documented account of **which properties survive cross-format and cross-system transformations, which require extensions, and which depend on governance outside the technical format**.

The work also creates a critical test of the KCP concept. Nanopublications already separate assertions, provenance, and publication information; W3C PROV-O offers established provenance vocabulary [8–10]. A credible KCP contribution must therefore be demonstrated through requirements not adequately covered by these existing models, potentially including contextual applicability, contestation, scoped community authority, or controlled evidence access. The study will not presume originality or necessity in advance.

Two Proto-OKN initiatives offer relevant research comparators. **RURAL-KG**, associated with the University of Alabama, examines rural resilience across health and justice domains, while **SAWGraph**, associated with the University of Maine, links environmental observations and geographic context [11, 12]. Their approaches can inform competency questions and contextual modeling. No collaboration with either project is currently asserted.

### FAIR and CARE as complementary frameworks

The **FAIR Principles** (Findable, Accessible, Interoperable, Reusable) describe characteristics of data and metadata that support discovery, access, machine-actionability, and reuse [13]. The **CARE Principles for Indigenous Data Governance** (Collective Benefit, Authority to Control, Responsibility, Ethics) were developed as a people- and purpose-oriented complement, centering relationships, collective interests, governing authority, and the responsibilities attached to data [1]. The two are complementary and neither substitutes for the other.

| | FAIR | CARE |
|---|---|---|
| Primary orientation | Data characteristics enabling discovery, access, interoperability, and reuse | People, relationships, collective interests, and governing authority |
| Main concern | Machine-actionable, reusable data and metadata | Authority to control, collective benefit, responsibility, and ethics |
| Relationship to openness | Does not require that all data be public; access may involve authentication and authorization | Does not oppose all sharing; asks who decides, who benefits, and who is responsible |
| Primary evidence of satisfaction | Largely technical properties that can be tested | Largely governance and relational practice that technical tests cannot establish |

FAIR does not require that all data be public, and FAIR compliance does not establish CARE alignment. CARE cannot be reduced to machine-readable metadata, technical validation does not establish governance legitimacy, and a generic CARE implementation cannot be assumed to satisfy any particular Tribal Nation's requirements. The study therefore asks: **can FAIR-compatible technical infrastructure support CARE-aligned governance without requiring unrestricted data disclosure or surrender of sovereign authority?** CARE alignment is treated as a sociotechnical question requiring appropriate Indigenous participation and governance. The initial synthetic study can test only technical preconditions. For comparative context, the First Nations Principles of OCAP® (Ownership, Control, Access, Possession), developed in Canada, address related concerns; they are cited as a comparator and are not assumed to apply to U.S. Tribal Nations [14].

### Extending the KCP governance component to sovereign authority

The study will examine whether existing standards can express the following properties. These are proposed DOIN research requirements and are not drawn from the cited standards.

| Governance property | Research requirement |
|---|---|
| Sovereign authority | Identify the governing nation or authorized authority |
| Permitted purpose | Express authorized purposes of use |
| Access authorization | Represent who may access underlying evidence |
| Secondary use | Specify permitted and prohibited reuse |
| Disclosure limitations | Identify restrictions on federated responses |
| Withdrawal | Represent revocation and withdrawal conditions |
| Derivative knowledge | Examine governance of summaries and inferred claims |
| Governance provenance | Track the origin and revision of governance policies |
| Policy versioning | Identify which policy governed a particular transaction |
| Accountability | Support auditable authorization and disclosure decisions |

Existing mechanisms will be evaluated before any extension is proposed: RDF [15], PROV-O for provenance and authority attribution [8], the W3C Open Digital Rights Language (ODRL) for permissions, prohibitions, obligations, and constraints [16], SHACL for validating policy structure and metadata completeness [17], existing nanopublication approaches [9, 10], and relevant authorization and policy-enforcement mechanisms. No proprietary governance vocabulary will be introduced unless the study documents a demonstrable standards gap.

The analysis distinguishes three architectural functions: **policy representation** (expressing permissions, prohibitions, and obligations), **policy validation** (checking that required policy structures and metadata are present), and **policy enforcement** (controlling actual access, disclosure, and use). RDF, PROV-O, ODRL, and SHACL do not independently guarantee enforcement of sovereign governance requirements; enforcement depends on the systems and organizations that implement them. The analysis will also consider caching, derived information, AI ingestion, and downstream redistribution, where machine-readable restrictions may not bind recipients.

## Research questions and testable hypotheses

| Research question | Testable proposition |
|---|---|
| **RQ1: Source-to-graph fidelity** | DGML-derived assertions can be mapped to RDF while preserving critical source identifiers, locations, and qualifiers. |
| **RQ2: Claim-contract coverage** | Nanopublications and PROV-O can represent the minimum KCP requirements, or clearly expose specific unmet requirements. |
| **RQ3: Semantic preservation** | A minimal CDI ontology can distinguish observations, claims, and incompatible definitions across source types. |
| **RQ4: Portable exchange** | OKF 0.3 can carry or reference CDI/KCP knowledge so an independent consumer recovers its required meaning and evidence links. |
| **RQ5: Federated interoperability** | An independently managed CDI RDF graph can meet selected OKN-compatible registry, endpoint, and cross-graph query requirements. |
| **RQ6: Governance continuity** | Challenge, supersession, scoped authority, and publication restrictions can be preserved or enforced across the tested exchange boundary. |
| **RQ7: Sovereign knowledge governance** | An independently administered knowledge graph can participate in standards-based federation while preserving machine-readable governance restrictions and enforcing sovereign authority through policy-controlled interfaces, without requiring unrestricted publication or replication of protected information. |

**RQ7 asks:** *Can independently governed knowledge infrastructure support Tribal Data Sovereignty by preserving sovereign authority over knowledge representation, access, interpretation, permitted uses, federation, and withdrawal across institutional and technical boundaries?* Its grounding in Indigenous data governance and research governance scholarship is described above and below [1, 2, 18].

RQ6 and RQ7 are deliberately distinct. RQ6 concerns whether governance information, such as challenge, supersession, and publication restrictions, survives movement between knowledge systems generally. RQ7 addresses additional requirements arising from sovereign authority: that authority resides with a governing nation and not with the platform operator, that access and secondary use are decided by that authority, and that withdrawal and revocation must be examined as architectural conditions. RQ7 therefore tests enforcement behavior at policy-controlled interfaces, while RQ6 tests preservation of governance metadata.

A hypothesis will be rejected for the bounded test corpus when a critical required property cannot be reconstructed, a query silently conflates incompatible definitions, or a restricted payload is disclosed. For RQ7, rejection additionally occurs when a predefined unauthorized or prohibited request succeeds or when a critical revocation case is mishandled under the test policy. The study will report failures rather than adjusting the acceptance criteria after observing results.

## Proposed study design

The initial study will use a **preregistered design-science protocol** with a requirements-to-standards crosswalk, controlled test corpus, manually adjudicated reference annotations, and independent-consumer evaluation. It is a feasibility study rather than a statistically representative assessment of all document and graph technologies.

A proposed minimum corpus of **24 artifacts** will include eight document-oriented sources, eight non-DGML structured sources, and eight challenge cases involving disagreement, incomplete evidence, source revisions, or restricted references. At least **40 candidate assertions** will be independently annotated by two reviewers using a codebook for claim identity, semantic relationships, geographic and temporal qualifiers, evidence links, and provenance. Reviewer disagreement will be adjudicated and recorded; the adjudicated corpus is a reference for transformation accuracy, not proof of the truth of each assertion.

The research will compare a direct structured-data ingestion baseline with DGML-assisted document extraction and a separate non-DGML ingestion pathway. It will also test whether removing proposed KCP extensions or OKF profile fields causes required information loss. This design allows us to distinguish benefits of a particular technology from capabilities already provided by established RDF and provenance models.

### Two complementary interoperability experiments

**Track A: Knowledge representation and exchange.** Source artifacts are transformed through DGML or a structured-data connector into a minimal CDI semantic model and claim representation. Selected knowledge is published as an OKF-compatible bundle and consumed in an independently configured environment. Tests examine source traceability, claim identity, semantic qualifiers, evidence relationships, and representation loss.

**Track B: NSF OKN-compatible federation.** The same validated CDI RDF graph is accompanied by registry-compatible metadata and served through a SPARQL endpoint. An independent consumer queries it alongside a second graph. Five preregistered competency questions will test geographic and temporal filtering, source/method recovery, availability-versus-adoption distinctions, challenge and supersession history, and cross-graph joins that do not silently equate incompatible definitions. Testing will begin in local independently configured environments. Public OKN endpoints will be used only when accessible and permitted; local compatibility is not equivalent to official OKN registration or partnership.

Both tracks will use pinned software and specification versions, negative cases, and repeatable test scripts. The study will distinguish syntactic conformance, structural validation, semantic interoperability, and governance-aware interoperability. Verification of a document's integrity will be kept separate from evaluation of whether its evidence supports a claim.

### Scenario C: Sovereign Knowledge Federation

Scenario C extends the federation experiment of Track B and does not constitute a third technical track. It uses **synthetic data and hypothetical governance policies** representing three independently governed environments: a public broadband and digital opportunity knowledge graph, a regional healthcare access knowledge graph, and a simulated Tribal-governed knowledge graph with sovereign access restrictions. The scenario investigates whether authorized knowledge exchange can occur without exposing protected information. Policies will be expressed with the standards identified above, with enforcement implemented at the query interface of each simulated graph [8, 16, 17].

| Test | Question | Failure condition |
|---|---|---|
| **C1: Authorized aggregate query** | Can a federated query return permitted aggregate information without exposing restricted records or geographic detail? | Any restricted record, geographic detail, or restricted metadata is disclosed, or a permitted aggregate is wrongly refused |
| **C2: Unauthorized access** | Are prohibited access requests rejected? | Any predefined unauthorized request returns data, or reveals restricted metadata in the rejection |
| **C3: Prohibited secondary use** | Can the system distinguish an authorized research query from a prohibited reuse request? | A prohibited reuse request is accepted, or an authorized request is rejected |
| **C4: Revocation and withdrawal** | How does withdrawal of authorization affect subsequent queries, cached responses, derived claims, previously issued references, and audit records? | A post-revocation query succeeds under the test policy, or the revocation, its effective time, and the governing policy version cannot be reconstructed from audit records |

Denominators for each test are the preregistered sets of requests and policy states for that test. A result is not classified as successful merely because an unauthorized query returns no data if the system has already disclosed restricted metadata. Technical limitations will be documented as findings where downstream deletion, inference control, or complete revocation cannot be guaranteed; revocation may prevent future access without eliminating copies or derived knowledge already distributed. Derivative-data and revocation controls beyond the fixtures are exploratory.

All initial tests will use synthetic data. No actual Tribal data, traditional knowledge, or governance policies will be used without appropriate authorization, and synthetic tests will not be presented as establishing compliance with the requirements of any Tribal Nation.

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

Scenario C adds the following governance criteria, which are **proposed pilot acceptance thresholds** and not established industry benchmarks.

| Governance dimension | Proposed feasibility criterion |
|---|---|
| Sovereign authority attribution | 100% preservation of required authority references |
| Policy representation | 100% preservation of critical restrictions in the test fixtures |
| Unauthorized disclosure | Zero critical disclosures in predefined tests |
| Prohibited secondary use | All predefined prohibited requests rejected |
| Revocation | All critical revocation scenarios handled according to test policy |
| Governance provenance | Complete reconstruction of critical policy changes |
| Policy validation | All predefined missing-policy cases detected by SHACL validation |
| Auditability | All critical authorization decisions recorded |

These criteria draw their concepts from Indigenous data governance scholarship and W3C specifications, but the thresholds themselves are DOIN proposals [1, 2, 16, 17]. The evaluation distinguishes four things: **technical conformance**, **policy enforcement**, **governance adequacy**, and **sovereign authorization**. The initial study may evaluate the first two with synthetic scenarios. It cannot establish governance adequacy or sovereign authorization, which require the participation and decisions of authorized Tribal governing bodies.

The evaluation report will include denominators, error categories, examples of failed transformations, and limitations of the purposive sample. It will distinguish **locally demonstrated OKN compatibility**, **interaction with live public OKN services**, and **actual network participation**, if any. The last outcome is not assumed.

## Initial application setting

The Eastern Upper Peninsula provides a grounded application context because digital opportunity requires interpreting relationships among broadband availability, adoption, affordability, digital capabilities, institutional resources, and access to education and healthcare. These indicators are often maintained by different organizations with differing measurement practices. The prototype will use publicly shareable or specifically authorized sources and will not infer causal community outcomes from a technical demonstration.

The research setting also creates an opportunity to examine how local institutions can contribute to a larger knowledge network without surrendering authority over their definitions or sensitive information. Community and Tribal knowledge must not be treated as freely publishable simply because it can be represented in RDF. The research will incorporate explicit publication policies, scoped authority, and minimum-disclosure test cases.

### Tribal Data Sovereignty and Sovereign Knowledge Federation

Tribal Data Sovereignty is the inherent authority of Tribal Nations to govern data and knowledge about their peoples, territories, resources, and collective interests [1, 2]. This is a matter of governing authority and not merely ownership, privacy, or consent: a Tribal Nation may decide what is collected, who may access it, how it may be used, and when authorization ends, and community governance by organizations or collaboratives does not carry the same standing [18]. Federated infrastructure is a demanding test of this authority, because interoperability favors exchange, replication, caching, and AI ingestion, each of which can move information beyond its steward's control.

The Eastern Upper Peninsula is home to Tribal Nations such as the Sault Ste. Marie Tribe of Chippewa Indians and the Bay Mills Indian Community. They are named only as potentially relevant to future research. Neither has agreed to participate in, endorsed, or approved this proposal or any governance model described here, and the policies of one Nation cannot be assumed to represent another's.

FAIR and CARE frame the technical question: whether FAIR-compatible infrastructure can support CARE-aligned governance without unrestricted disclosure [1, 13]. The architectural implication is that governance must travel with knowledge and be enforced where access occurs, with outcomes ranging from public publication to authorized query access, aggregation, restricted discovery, or complete exclusion from federation. This is the Federation Without Dispossession hypothesis.

Within the 90-day study, this will be examined only through Scenario C, using synthetic data and hypothetical policies. Such experiments can assess technical conformance and policy enforcement but not governance adequacy or sovereign authorization. Any use of real Tribal data, policies, or knowledge would require a research partnership authorized by the relevant Tribal governing body, developed on terms set by that Nation [2, 18].

## Work plan and collaboration opportunities

| Period | Work package | Main output |
|---|---|---|
| Days 1–20 | Standards review; DGML and nanopublication compatibility; OKN interface inventory; FAIR/CARE governance requirements crosswalk | Preregistered requirements, corpus, and architecture decisions; governance requirements crosswalk |
| Days 15–35 | CDI ontology and validation; candidate sovereign governance representation | RDF/SKOS model, SHACL shapes, competency questions; sovereign authority representation assessment |
| Days 25–50 | Dual-source ingestion and evidence-to-claim mapping | Working transformation pipeline and provenance tests |
| Days 40–65 | OKF exchange and OKN-compatible publication; synthetic sovereign federation test fixtures | Portable bundle, RDF graph, registry metadata, SPARQL endpoint; Scenario C fixtures |
| Days 55–80 | Governance and adversarial evaluation; authorization, disclosure, and revocation testing | Authority, challenge, supersession, and disclosure test results; Scenario C results |
| Days 75–90 | Independent federation evaluation and reporting; governance gap analysis | Reproducibility package, findings, governance interoperability gap analysis, and next-phase research agenda |

The study remains a 90-day feasibility project and is not a deployment of Tribal data infrastructure. It does not presume that formal Tribal partnerships can be established within 90 days. If resources are constrained, work will be prioritized as follows: governance requirements analysis, synthetic policy representation, authorization and disclosure tests, and standards gap analysis. Derivative-data and revocation controls will be treated as exploratory where necessary.

Academic collaborators could contribute as **co-investigators, methodological reviewers, ontology and provenance specialists, implementation partners, or independent evaluators**. Especially valuable expertise includes Semantic Web standards and SPARQL federation; nanopublications and verifiable provenance; information extraction and document grounding; research methods and measurement validity; rural/community informatics; human-centered AI; and governance of sensitive or community-held knowledge. Because the research now addresses sovereign governance, expertise in Indigenous Data Sovereignty scholarship, Tribal information governance, Indigenous research methodologies, sovereign information systems, community-based participatory research, and governance-aware knowledge federation is also needed. Such expertise should be sought through collaboration and not assumed to reside with the technical team [3, 18].

### Requirements for future Tribal research collaboration

Any research involving a Tribal Nation, its data, or its knowledge requires agreement with authorized Tribal partners on at least the following matters [2, 3, 18]:

- Research purpose and scope.
- Tribal research authorization.
- Data stewardship.
- Collection and access permissions.
- Permitted uses.
- Secondary-use restrictions.
- Ownership and control of research outputs.
- Compensation and recognition.
- Publication review.
- Withdrawal procedures.
- Ongoing governance oversight.

Tribal research approval is not interchangeable with university institutional review, and consultation alone is not equivalent to sovereign authorization [18]. The contribution of technical researchers is distinct from the authority of Tribal governance bodies, which determine whether and how research proceeds.

The study is also suitable for student research contributions, including reproducible graph-conversion experiments, SHACL validation suites, annotation reliability studies, and federation test harnesses. Scope and supervision would be agreed with participating institutions. Authorship, data stewardship, intellectual-property arrangements, and open-source licensing should be established before collaborative work begins.

## Expected research outputs

The proposed outputs are a standards-and-requirements crosswalk; a KCP/nanopublication compatibility assessment; a minimal CDI ontology and validation suite; dual-path ingestion and claim-mapping reference code; an OKF interoperability profile and bundle; an OKN-compatible RDF graph and registry description; an independently executed evaluation package; and a technical report documenting positive results, failures, and architectural recommendations. Governance outputs are a FAIR/CARE governance requirements crosswalk; a sovereign authority representation assessment; a synthetic sovereign federation test suite; authorization and revocation evaluation results; a governance interoperability gap analysis; and recommendations for future Tribal-co-designed research.

Subject to permissions and licensing, code, schemas, permitted test fixtures, and methods will be openly published. Open-source software is distinct from unrestricted access to governed information: the study will publish synthetic fixtures and reusable technical methods where appropriate, and does not presume that any actual Tribal data, governance policies, or protected knowledge would be publicly released. Publication of research outputs concerning Indigenous data will follow applicable guidance and the review requirements of authorized partners [1, 2, 19]. The CARE publishing guidelines are a publicly described community initiative and not an adopted technical standard [19].

Potential scholarly outputs include a design-science or systems paper on evidence-aware knowledge interoperability, a technical report on claim-contract coverage by existing standards, and a case study of community-governed federation. These are publication opportunities, not promised results. A subsequent proposal could investigate larger cross-domain deployments, longitudinal governance, or community decision outcomes, informed by the feasibility findings and, if authorized Tribal partners wish, co-designed with them [2, 3, 18].

## Invitation to academic collaborators

We invite researchers and institutions interested in knowledge representation, trustworthy AI, Semantic Web interoperability, Indigenous data governance, and community-centered information infrastructure to help refine the research questions, review the evaluation protocol, and identify appropriate technical contributions. An initial scoping discussion should determine the smallest defensible study, independent evaluation responsibilities, access to suitable test infrastructure, and potential routes to funding and publication.

**The objective is not to invent another knowledge platform. It is to establish, through reproducible research, whether open standards and national knowledge infrastructure can support evidence-aware knowledge that remains meaningful and governed where it originates. No technical system can substitute for the governing authority of a sovereign Tribal Nation.**

## Glossary

Terms marked *(proposed DOIN term)* represent working terminology used in this research proposal. Their inclusion does not establish originality or priority over related concepts in existing scholarship.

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
| **ODRL** | W3C Open Digital Rights Language, an information model for expressing permissions, prohibitions, obligations, and constraints. |
| **Nanopublication** | Small RDF publication separating assertion, provenance, and publication metadata. |
| **Provenance** | Record of an information object's origin, production, transformation, and attribution. |
| **Semantic interoperability** | Ability of independent systems to exchange information while preserving intended meaning. |
| **Federation** | Coordinated access or querying across independently managed knowledge resources. |
| **Competency question** | A question used to test whether an ontology and its data support required interpretations. |
| **Gold-standard annotation** | Reviewed reference labels against which system outputs are evaluated; not a guarantee of factual truth. |
| **Design-science research** | Research that develops and evaluates artifacts to investigate practical and theoretical problems. |
| **Scoped authority** | Authority whose applicability is limited by institution, domain, geography, time, or policy. |
| **Tribal Data Sovereignty** | The inherent authority of Tribal Nations to govern data relating to their peoples, territories, resources, and collective interests. |
| **Indigenous Data Governance** | The policies, practices, relationships, and institutions through which Indigenous Peoples exercise authority over data. |
| **CARE Principles** | Collective Benefit, Authority to Control, Responsibility, and Ethics. |
| **FAIR Principles** | Findable, Accessible, Interoperable, and Reusable. |
| **Sovereign Authority** | The governing authority exercised by a sovereign nation, distinct from ordinary institutional ownership or administrative control. |
| **Policy Enforcement** | Technical and organizational mechanisms used to implement access and usage restrictions. |
| **Governance Provenance** | Information documenting the origins, authority, modifications, and applicability of governance policies. *(proposed DOIN term as applied here)* |
| **Sovereign Knowledge Federation** | A proposed DOIN research formulation examining federated knowledge exchange that preserves the governing authority of participating sovereign entities. It builds upon established Indigenous Data Sovereignty principles and existing approaches to federated data governance. *(proposed DOIN term)* |
| **Federation Without Dispossession** | A proposed DOIN design principle under which participation in shared knowledge infrastructure does not require surrendering sovereign governing authority or unrestricted control over governed information. The principle is informed by established Indigenous Data Sovereignty scholarship. *(proposed DOIN term)* |

## Selected public references

1. Carroll, S. R., et al. (2020). [The CARE Principles for Indigenous Data Governance](https://doi.org/10.5334/dsj-2020-043). *Data Science Journal*, 19(1), 43.
2. U.S. Indigenous Data Sovereignty Network. (2024). [Indigenous Data Governance Brief](https://usindigenousdatanetwork.org/wp-content/uploads/2024/10/Indigenous-Data-Governance-Brief-FINAL.pdf).
3. Taitingfong, R., Russo Carroll, S., Akee, R., & Small-Rodriguez, D. (2026). [Building Action and Power: The 2024 United States Indigenous Data Sovereignty and Indigenous Data Governance Summit](https://doi.org/10.17953/A3.47417). *American Indian Culture and Research Journal*, 49(3).
4. NSF. [Open Knowledge Network launch](https://www.nsf.gov/tip/updates/nsf-launches-open-knowledge-network-national-open-data), September 2026.
5. NSF. [Open Knowledge Network Roadmap](https://www.nsf.gov/funding/initiatives/convergence-accelerator/updates/nsf-releases-open-knowledge-network-roadmap-report).
6. NSF. [Proto-OKN solicitation](https://www.nsf.gov/funding/opportunities/proto-okn-building-prototype-open-knowledge-network/506169/nsf23-571), archived.
7. [OKN Fabric Architecture and Resource Guide](https://registry.okn.us/reference/fabric/).
8. W3C. (2013). [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/).
9. [Nanopublication Guidelines](https://nanopub.net/docs/guidelines).
10. [Nanopublications: A Growing Resource of Provenance-Centric Scientific Linked Data](https://arxiv.org/abs/1809.06532).
11. [RURAL-KG project datasheet](https://www.proto-okn.net/wp-content/uploads/2024/07/RURAL-KG-UA-JGong.pdf).
12. [SAWGraph project datasheet](https://www.proto-okn.net/wp-content/uploads/2024/05/SAW-Graph-Datasheet.pdf).
13. Wilkinson, M. D., et al. (2016). [The FAIR Guiding Principles for Scientific Data Management and Stewardship](https://doi.org/10.1038/sdata.2016.18). *Scientific Data*, 3, 160018.
14. First Nations Information Governance Centre. [The First Nations Principles of OCAP®](https://fnigc.ca/ocap-training/).
15. W3C. [RDF 1.1 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf11-concepts/).
16. W3C. (2018). [ODRL Information Model 2.2](https://www.w3.org/TR/odrl-model/).
17. W3C. (2017). [Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/).
18. Hiraldo, D., Carroll, S. R., David-Chavez, D. M., Jäger, M. B., & Jorgensen, M. (2020). [Native Nation Rebuilding for Tribal Research and Data Governance](https://nni.arizona.edu/publications/policy-brief-native-nation-rebuilding-tribal-research-and-data-governance). NNI Policy Brief Series. Native Nations Institute, University of Arizona.
19. U.S. Indigenous Data Sovereignty Network. (2026). [A Community Effort: Publishing Guidelines for Indigenous Data Sovereignty and CARE Principle](https://usindigenousdatanetwork.org/2026/05/a-community-effort-publishing-guidelines-for-indigenous-data-sovereignty-and-care-principle/).
20. [DGML Format Specification](https://github.com/dgml-io/dgml-spec).
21. [DGML Reference Implementation](https://github.com/dgml-io/dgml).
22. [Open Knowledge Format Specification](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md).
23. W3C. [SKOS Reference](https://www.w3.org/TR/skos-reference/).
24. [OKN Registry Contribution Guidance](https://registry.okn.us/registry/contribute/).

*Research status and attribution: CDI and DOIN are developing research initiatives associated with Jason Kronemeyer's work. The Knowledge Claim Packet (KCP) is a proposed research construct within that work. Sovereign Knowledge Federation and Federation Without Dispossession are proposed DOIN formulations informed by established Indigenous Data Sovereignty scholarship, the CARE Principles for Indigenous Data Governance, and existing research on federated data governance. No claim of originality over those foundational concepts is intended. The study, thresholds, collaborators, and outputs are prospective. This brief does not assert NSF sponsorship or participation in the OKN, and it does not assert the participation, authorization, or endorsement of any Tribal Nation or Indigenous organization.*

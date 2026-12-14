---
layout: research
title: "DOINetwork and DOINetwork Labs: Proposed GitHub Organization Profiles"
status: proposed
author: Jason Kronemeyer
date: 2026-12-14
type: organization-profile-proposal
organizations:
  - name: DOINetwork
    github_handle: doinetwork
  - name: DOINetwork Labs
    github_handle: doinetwork-labs
---

# DOINetwork and DOINetwork Labs

**Status: Proposed.** These profiles describe intended organizations and governance arrangements; they do not establish that either GitHub handle is available, that an organization has been created, or that any partnership exists.

DOINetwork is the proposed umbrella identity for the **Digital Opportunities Intelligence Network**. DOINetwork Labs is its proposed research and engineering environment. The distinction separates a long-term collaborative mission from experimental technical work.

## 1. DOINetwork: proposed organization profile

- **GitHub handle:** `doinetwork`
- **Display name:** DOINetwork
- **Full name:** Digital Opportunities Intelligence Network
- **Proposed URL:** https://github.com/doinetwork
- **Short description:** Advancing evidence-aware, community-governed knowledge infrastructure through open research, collaboration, and interoperability.
- **Tagline:** Connected Knowledge. Community Authority. Digital Opportunity.

### Proposed `.github/profile/README.md` content

# DOINetwork

### Digital Opportunities Intelligence Network

**Connecting knowledge. Preserving authority. Expanding opportunity.**

DOINetwork is an emerging initiative exploring how communities, institutions, and sovereign nations can participate in interconnected knowledge systems without surrendering control over the information they govern.

Our work focuses on the relationship between digital opportunity, connected data intelligence, evidence-aware knowledge representation, and community-governed infrastructure.

We envision a future in which independently governed knowledge systems can exchange useful information while preserving its meaning, provenance, context, and applicable governance requirements.

#### Our mission

To advance open, interoperable, and community-governed knowledge infrastructure that strengthens local capacity, supports informed decisions, and expands digital opportunity.

#### Guiding principles

**Community authority.** Communities and institutions should retain meaningful authority over the knowledge they contribute and govern.

**Evidence-aware intelligence.** Knowledge should remain connected to its supporting evidence, provenance, applicability, and uncertainty.

**Interoperability without centralization.** Knowledge systems should be able to collaborate without requiring every participant to surrender control to a central platform.

**Sovereignty and responsible governance.** Our research recognizes Indigenous Data Sovereignty and the distinct authority of sovereign Tribal Nations. Technical interoperability must not be confused with authorization to access or use governed knowledge.

**Open research and collaboration.** We support transparent methods, reproducible experiments, and collaboration across academic, public, nonprofit, and community institutions.

#### Areas of exploration

- Connected Data Intelligence (CDI)
- Evidence-aware knowledge federation
- Semantic Web and knowledge graphs
- Digital opportunity intelligence
- Community-governed data infrastructure
- Indigenous Data Sovereignty and governance-aware interoperability
- Knowledge provenance and uncertainty
- Responsible AI and community intelligence

#### Our research environment

Technical experimentation and reference implementations are proposed through **DOINetwork Labs**.

Proposed GitHub location: https://github.com/doinetwork-labs

DOINetwork is an emerging research initiative. References to potential collaborators or participating communities do not imply formal partnerships, endorsements, or governance agreements.

---

## 2. DOINetwork Labs: proposed organization profile

- **GitHub handle:** `doinetwork-labs`
- **Display name:** DOINetwork Labs
- **Full name:** Digital Opportunities Intelligence Network Labs
- **Proposed URL:** https://github.com/doinetwork-labs
- **Short description:** Open research and experimentation in evidence-aware knowledge federation, semantic interoperability, and community-governed data infrastructure.
- **Tagline:** Explore. Model. Test. Validate.

### Proposed `.github/profile/README.md` content

# DOINetwork Labs

### Research and Engineering for Connected Knowledge Infrastructure

**Building and testing the foundations of evidence-aware, community-governed knowledge federation.**

DOINetwork Labs is the proposed experimental research and engineering environment associated with the Digital Opportunities Intelligence Network (DOIN).

The laboratory explores how independently governed knowledge systems can represent, validate, exchange, and federate information while preserving evidence, provenance, meaning, applicability, and governing authority.

Our work brings together Semantic Web technologies, knowledge representation, data governance, and responsible artificial intelligence.

#### Research mission

To investigate and develop open technical approaches that enable trustworthy knowledge exchange across independently governed systems.

We emphasize reproducible experimentation, standards-based interoperability, and transparent evaluation.

#### Current research directions

**1. Evidence-aware knowledge representation**

Investigating how knowledge claims can remain connected to supporting evidence, provenance, applicability, and uncertainty. This includes research on the proposed Knowledge Claim Packet (KCP) construct.

**2. Federated knowledge infrastructure**

Evaluating how independently administered knowledge graphs can exchange information without requiring centralized ownership or unrestricted replication.

**3. Governance-aware interoperability**

Investigating whether machine-readable policies, authorization mechanisms, and provenance models can preserve governance requirements across federated environments.

**4. Sovereign Knowledge Federation**

Exploring a proposed DOIN research formulation informed by Indigenous Data Sovereignty scholarship and existing federated data governance research. The objective is to investigate whether technical federation can support sovereign authority without presuming that technical systems can replace legitimate governance.

**5. Standards-based experimentation**

Evaluating established technologies and standards, including:

- RDF and SPARQL
- W3C PROV-O
- W3C SHACL
- W3C ODRL
- Nanopublications
- FAIR data principles
- CARE Principles for Indigenous Data Governance

#### Research philosophy

**Standards before invention.** We evaluate existing standards and approaches before proposing extensions.

**Evidence before assertion.** Research claims should be supported by reproducible experiments, documented evidence, and appropriate citations.

**Governance before federation.** Technical connectivity does not establish permission to access, interpret, or redistribute information.

**Experimentation before standardization.** Proposed constructs remain research hypotheses until their capabilities and limitations have been evaluated.

**Collaboration without presumed authority.** The laboratory does not claim to represent sovereign Tribal Nations, participating communities, or external institutions without appropriate authorization.

#### Initial research repositories

| Repository | Purpose |
|---|---|
| `research` | Academic proposals, research questions, publications |
| `architecture` | System models and technical design |
| `knowledge-claim-packets` | KCP research and experimental specifications |
| `interoperability` | RDF, SPARQL, provenance, and federation experiments |
| `governance` | Policy representation, FAIR/CARE analysis, governance research |
| `experiments` | Synthetic datasets, test fixtures, evaluation results |
| `.github` | Organization profile and contribution guidelines |

#### Research status

DOINetwork Labs is a proposed research environment. Its architectures, models, and terminology are exploratory unless explicitly documented otherwise. The laboratory does not claim that its technical approaches have demonstrated compliance with any Tribal Nation's governance requirements.

#### Contributing

Future collaboration is welcomed with researchers and practitioners working in knowledge representation, Semantic Web technologies, distributed systems, data provenance, Indigenous Data Sovereignty, human-centered AI, and rural and community informatics.

Contribution processes, project governance, and research participation requirements will be documented as the initiative develops.

---

## 3. Proposed division of responsibilities

| Dimension | DOINetwork | DOINetwork Labs |
|---|---|---|
| Identity | Umbrella initiative | Research environment |
| Primary focus | Mission and collaboration | Technical investigation |
| Audience | Communities, institutions, researchers | Researchers and developers |
| Content | Vision, governance, research agenda | Code, specifications, experiments |
| Research role | Identifies questions and priorities | Tests proposed approaches |
| Governance | Initiative stewardship | Repository and research practices |
| Maturity | Emerging network | Experimental laboratory |

Both organizations could initially be maintained by Jason Kronemeyer. Their names should not imply a broader governing body already exists.

## 4. Proposed GitHub organization settings

| Setting | Recommendation |
|---|---|
| Visibility | Public organization profiles |
| Repository default | Private until ready for publication |
| Two-factor authentication | Require for members |
| Repository creation | Restrict initially to owners |
| Default permissions | Read |
| Branch protection | Require pull requests for `main` |
| Security | Enable Dependabot and secret scanning where available |
| Licensing | Choose per repository, not organization-wide |
| Discussions | Enable initially in a central community repository |

For research software, consider Apache-2.0. For documentation, consider CC BY 4.0 where appropriate. Neither license should automatically apply to governed datasets or materials subject to third-party restrictions.

## 5. Proposed founding attribution

> DOINetwork and DOINetwork Labs are emerging research initiatives developed by Jason Kronemeyer through his work in Connected Data Intelligence, digital opportunity, and community-governed knowledge infrastructure.
>
> The initiatives build upon established scholarship, open technical standards, and the contributions of researchers and communities working in these fields.

This acknowledges initiative leadership without claiming ownership of foundational Indigenous governance concepts or established federation methods.

## 6. Recommended launch sequence

1. **Launch DOINetwork Labs first** as the operational home for the academic collaboration brief, KCP research, governance experiments, and technical reference implementations.
2. **Reserve `doinetwork` if available** as the umbrella identity, without needing to populate it immediately.
3. Keep personal essays and historical authorship on Jason Kronemeyer's existing site while moving collaborative specifications and experiments into the proposed organizations when ready.
4. Establish contributor guidelines, licensing decisions, and governance boundaries before inviting external collaborators or publishing governed material.

**DOINetwork asks what connected, community-governed knowledge infrastructure should make possible. DOINetwork Labs investigates how to make it work.**

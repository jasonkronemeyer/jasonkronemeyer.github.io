# Development Handoff Snapshot

**Project:** GitHub for Research, Open Data, and Collaborative Knowledge Management  
**Snapshot date:** December 31, 2026  
**Status:** Curriculum blueprint and repository starter drafted; instructional modules and platform integrations not yet built.  
**Purpose:** Transfer project context and actionable development instructions to another Copilot agent without relying on this conversation.

## 1. Executive summary

Develop an **open, browser-first, six-module workshop** that teaches Git and GitHub to **nontechnical researchers, students, librarians, educators, nonprofit and public-sector staff, and people working with data**. Teach version control as **collaborative knowledge management**, not as an introduction to programming.

The user has approved a **platform-independent curriculum-first strategy**. The curriculum and authentic practical work live on GitHub. **Tsugi** is a possible structured learning/assessment layer, and **Classroom 50** is a possible assignment-management layer. The full three-platform architecture is a **future reference architecture, not a requirement for the first release**.

**Guiding principle:** Learning content, learning activities, evidence of learning, and competency/completion records must be distinguishable. No platform should be required merely to access the open curriculum.

## 2. Decisions already made

1. **Audience:** Nontechnical participants; no programming or command-line prerequisites.
2. **Pedagogy:** Browser-first, practical, plain-language, project-based, accessible, low-bandwidth alternatives.
3. **Scope:** Six modules, **90 minutes each**, totaling nine instructional hours.
4. **Scenario:** One evolving, fictional **Community Digital Opportunity Research Project**, with explicitly **synthetic, non-identifying data**.
5. **Curriculum repository:** GitHub stores the open blueprint, instructor materials, participant materials, exercises, assessments, and source attribution.
6. **Learner work:** GitHub repositories preserve commits, documentation, issues, pull requests, and data artifacts.
7. **Assessment:** Evaluate both conceptual understanding and authentic work. Automated presence checks do not substitute for human evaluation of documentation quality, ethics, or reasoning.
8. **Delivery architecture:** Curriculum must be usable directly from GitHub; Tsugi and Classroom 50 are optional layers for facilitated delivery.
9. **Implementation:** Build and pilot curriculum first; test linked workflows next; investigate automated interoperability only after demonstrating instructional value.
10. **Licensing:** **CC BY 4.0 is proposed** for original instructional text, **pending confirmation by rights holders**. Do not automatically license third-party content, software, or data under it.

## 3. Six-module sequence

| Module | Essential question | Participant output |
|---|---|---|
| 1. Understanding Version Control | Why track changes? | Version-control use case and reflection |
| 2. Creating and Organizing a Repository | How should information be organized? | Project repository and README |
| 3. Tracking and Explaining Changes | How do we document what changed? | Meaningful commits and inspected history |
| 4. Collaborating Through GitHub | How do we work together? | Issue, branch, reviewed pull request |
| 5. Managing Research and Open Data | How do we make information reusable? | Synthetic CSV, data dictionary, provenance/limitations |
| 6. Publishing and Maintaining Knowledge | How do we maintain a shared resource? | Completed repository, contribution guide, change log, peer review |

Each 90-minute module must include objectives, prerequisite/setup guidance, conceptual teaching, demonstration, guided activity, practice, reflection, assessment, deliverable, troubleshooting, and accessibility accommodations.

## 4. Approved architectural direction: Option C, phased

### Functional responsibilities

| Function | Proposed system | Role |
|---|---|---|
| Open instructional source | GitHub curriculum repository | Canonical materials, revisions, public reuse |
| Practical evidence | GitHub learner repositories | Commits, issues, pull requests, documentation, datasets |
| Assignment distribution and collection | Classroom 50 (optional) | Individual/group repository assignments, submission management, feedback, potential checks |
| Structured instruction and progress | Tsugi (optional) | Lesson navigation, conceptual assessment, learning progress and potentially authoritative completion records |
| Competency judgment | Instructor/rubric, possibly supported by tools | Interpret quality of evidence, not merely file existence |

### Important factual update

**GitHub Classroom was retired August 28, 2026.** Do not build against its retired service or APIs. GitHub recommends **Classroom 50** (open-source) and Codio as successor options. Existing GitHub accounts, organizations, and repositories were not removed by the retirement.

Official references:
- [GitHub Classroom retirement notice](https://github.com/orgs/community/discussions/205975)
- [GitHub changelog: Classroom deprecated](https://blog.github.com/changelog/2026-08-27-github-classroom-deprecated/)
- [Tsugi project](https://github.com/tsugiproject/tsugi)

**Integration caution:** Do not assume Tsugi and Classroom 50 have a ready-made direct integration. Their identity, assignment, submission, grade, and progress exchange mechanisms must be verified before any implementation claims.

### Phased rollout

**Phase 1: Open curriculum (required)**
- Finish the six-module content, instructor/participant guides, synthetic project template, and assessments.
- Keep the core experience usable from GitHub alone.

**Phase 2: Pilot linked delivery (optional)**
- Test Tsugi as the course entry point and conceptual learning layer.
- Test Classroom 50 for distribution and review of repository assignments.
- Link to actual GitHub work; instructors may record results manually in Tsugi.
- Validate learner experience, accessibility, privacy, and operational burden.

**Phase 3: Evidence association (future)**
- Design mapping between learner identity, assignment, repository URL, learning outcome, reviewer judgment, and completion record.
- Start with a lightweight/manual or semi-automated process.

**Phase 4: Interoperability (future, feasibility-gated)**
- Investigate identity federation, LTI where applicable, submission data exchange, grade passback, and progress synchronization.
- Never assume standards support means two particular products interoperate without configuration or custom work.

## 5. Core learning-evidence model

Keep these concepts separate:

1. **Content:** What the learner reads or watches.
2. **Activity:** What the learner is asked to do.
3. **Artifact/evidence:** The actual repository, commit, issue, PR, or document.
4. **Evaluation:** An instructor's or rubric's judgment about the evidence.
5. **Record:** Completion or competency status stored by a learning platform.

Example: `data/data-dictionary.md` existing is machine-checkable evidence of file presence; whether it correctly explains variables and limitations requires evaluation. A completion record should link to the evidence and its assessment criteria.

### Future integration questions

- How is a Tsugi learner matched to a GitHub identity, with consent and minimal data?
- How are Classroom 50 assignment identifiers and repository URLs associated with a learner?
- How are individual and group contributions distinguished?
- Which system is authoritative for assignment status, rubric results, and final completion?
- What APIs/export formats actually exist in the versions deployed?
- How are access permissions, retention, privacy, and learner opt-out handled?
- What is the nonintegrated fallback if any platform is unavailable?

## 6. Repository strategy

Maintain **two separate repositories**:

### A. Curriculum repository

```text
github-research-workshop/
├── README.md
├── LICENSE
├── ATTRIBUTION.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── AGENTS.md
├── .github/copilot-instructions.md
├── curriculum/blueprint.md
├── modules/                 # Six modules, each with instructor/participant materials
├── templates/               # Documentation and assessment templates
├── facilitator/             # Setup, troubleshooting, accessibility
├── assessment/              # Rubrics and surveys
└── assets/                  # Accessible supporting assets
```

### B. Separate learner project template

```text
community-digital-opportunity-project/
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── docs/
│   ├── methodology.md
│   ├── data-sources.md
│   ├── ethics-and-privacy.md
│   └── findings.md
├── data/
│   ├── README.md
│   ├── synthetic/community_indicators.csv
│   └── data-dictionary.md
└── .github/
    ├── ISSUE_TEMPLATE/
    └── pull_request_template.md
```

Select licenses for text, code, and data deliberately. The learner template should not contain real personal information or answers intended only for instructors.

## 7. Existing deliverables

The preceding agent generated these files **locally**, not in a published GitHub repository:

- `github_research_workshop_curriculum_blueprint.md`: Detailed six-module blueprint, outcomes, agendas, assessments, implementation plan, and two recommended repository layouts.
- `github_research_workshop_starter_v2.zip`: Most recent starter bundle containing:
  - `README.md`
  - `CONTRIBUTING.md`
  - `LICENSE` (proposed CC BY 4.0 scope notice, not full license legalcode)
  - `CODE_OF_CONDUCT.md`
  - `ATTRIBUTION.md`
  - `AGENTS.md`
  - `.github/copilot-instructions.md`
  - `curriculum/blueprint.md`

**Important:** The zip is a starter, not a complete curriculum. It does **not** contain finished module workbooks, instructor guides, slide decks, a synthetic dataset, a live Classroom 50 deployment, or a Tsugi course. Do not report these as built.

## 8. Sources and instructional influences

- [Software Carpentry: Version Control with Git](https://swcarpentry.github.io/git-novice/) — concepts and teaching sequence; its shell-oriented lessons require adaptation for browser-first learners.
- [GitHub Skills: Introduction to GitHub](https://github.com/skills/introduction-to-github) — practical beginner workflow.
- [GitHub Skills: Review Pull Requests](https://github.com/skills/review-pull-requests) — structured collaborative review.
- [The Turing Way](https://book.the-turing-way.org/) — research reproducibility, documentation, collaboration, and stewardship.
- [Creative Commons BY 4.0 legal code](https://creativecommons.org/licenses/by/4.0/legalcode.en) — proposed original instructional-text license, subject to authorization.

Verify current product capabilities, deployment requirements, and licensing before relying on them. Track actual adaptations and attributions in `ATTRIBUTION.md`.

## 9. Immediate next tasks for the receiving Copilot agent

**Priority 1: Incorporate the architecture into repository governance.**

1. Open the latest starter bundle and inspect `curriculum/blueprint.md`, `AGENTS.md`, and `README.md`.
2. Add a section to the blueprint titled **Platform Independence and Learning Interoperability** that captures the approved three-layer option and phased rollout.
3. Update `AGENTS.md` and `.github/copilot-instructions.md` so future agents respect the separation of content, activity, evidence, evaluation, and record.
4. Update README navigation and roadmap to distinguish required core materials from optional Tsugi/Classroom 50 deployments.
5. Check for inconsistencies with the six-module, nine-hour curriculum.

**Priority 2: Build the first teaching package.**

6. Develop Module 1 instructor guide and participant workbook with complete 90-minute timing, guided exercise, accessibility alternatives, reflection, and assessment.
7. Build a small, fictional version-comparison exercise with clearly labeled synthetic content.
8. Create a clean learner-project template in a **separate** repository or directory for later publication.

**Priority 3: Design a pilot, not an integration platform.**

9. Define a pilot test of Tsugi + Classroom 50 + GitHub using a single module, with manual evidence recording.
10. Document assumptions, unresolved interfaces, privacy decisions, operational costs, and success criteria before writing custom integration code.

## 10. Acceptance criteria for the next milestone

- Blueprint explicitly documents the approved platform-independent architecture.
- Agent instructions do not assume Tsugi or Classroom 50 is required for learners.
- No retired GitHub Classroom dependency is introduced.
- Module 1 materials are actually usable by a facilitator and nontechnical participant.
- Activities use synthetic data and browser-first GitHub instructions.
- All internal links resolve, module timing totals 90 minutes, and assessment maps to learning objectives.
- Proposed licensing is not misrepresented as rights-holder approval.
- Documentation distinguishes completed deliverables from planned work.

## 11. Open decisions requiring owner input before production deployment

- Who is the legal rights holder and who can approve the CC BY 4.0 license?
- Who will maintain the public GitHub organization/repositories?
- What private reporting contact should appear in the code of conduct?
- Which Tsugi instance, if any, will host the pilot, and who administers it?
- Whether Classroom 50 will be self-hosted or otherwise deployed, and its confirmed feature/integration support.
- Whether the pilot requires institutional LMS connectivity or can use standalone learner accounts.
- Learner privacy, consent, identity matching, and retention policy.

Do not block curriculum writing on these deployment decisions; do block public release or live learner integration where authorization or privacy decisions are necessary.

---

## 12. Paste-ready instruction to the next agent

> You are continuing development of an open, browser-first six-module workshop titled **GitHub for Research, Open Data, and Collaborative Knowledge Management**. Read this handoff, the attached curriculum blueprint, and the starter repository's README, AGENTS.md, and CONTRIBUTING.md before changing files. The owner has approved a **curriculum-first, platform-independent architecture**: GitHub hosts open materials and practical learning evidence; Tsugi may provide structured lessons and progress records; Classroom 50 may distribute and manage repository assignments. Neither Tsugi nor Classroom 50 is required for the core curriculum. GitHub Classroom itself was retired in August 2026 and must not be used. First update the blueprint and agent instructions to record this architecture and the separation of content, activity, evidence, evaluation, and completion records. Then develop the complete Module 1 instructor and participant materials. Use synthetic data, no CLI prerequisite, accessible plain language, clear assessment criteria, and a 90-minute instructional plan. Preserve existing work, verify links and consistency, and report precisely which files were created or changed and what remains incomplete.

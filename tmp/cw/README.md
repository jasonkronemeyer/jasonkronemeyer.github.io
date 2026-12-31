# GitHub Research Workshop: Development Snapshot

**Handoff package | December 31, 2026**

This snapshot preserves the decisions, architecture, and next development steps for **GitHub for Research, Open Data, and Collaborative Knowledge Management**, an open, browser-first workshop for nontechnical researchers, students, educators, librarians, nonprofit and public-sector staff, and people working with data.

It is intended for a **new Copilot agent or human contributor** continuing the project without needing the original planning conversation.

## Start here

1. **Read [`workshop_development_handoff_snapshot.md`](workshop_development_handoff_snapshot.md).** This is the authoritative handoff for agreed decisions, current status, architectural direction, open questions, and next tasks.
2. **Open [`github_research_workshop_starter_v2.zip`](github_research_workshop_starter_v2.zip).** It contains the curriculum blueprint and repository starter files, including `AGENTS.md`, `.github/copilot-instructions.md`, `CONTRIBUTING.md`, and the license notice.
3. **Inspect the blueprint and agent instructions before editing.** Preserve the established six-module structure and platform-independent design.
4. **Begin with the prioritized tasks in Section 9 of the handoff.** Update architecture guidance, then develop the Module 1 instructor guide and participant workbook.

## Project at a glance

| Item | Decision |
|---|---|
| Audience | Nontechnical researchers, students, educators, and data/community practitioners |
| Duration | Six 90-minute modules, nine instructional hours |
| Instruction | Browser-first; no command-line or programming prerequisite |
| Practice scenario | Fictional Community Digital Opportunity Research Project |
| Data | Synthetic and non-identifying only |
| Curriculum source | GitHub repository with open instructional materials |
| Practical evidence | GitHub repositories, commits, issues, pull requests, documentation |
| Optional learning layer | Tsugi for structured delivery, conceptual assessment, and progress |
| Optional assignment layer | Classroom 50 for assignment distribution and review |
| Proposed text license | CC BY 4.0, pending rights-holder approval |

## Architecture in one paragraph

**Build the curriculum first.** GitHub is the permanent home of the open educational materials and the authentic artifacts participants produce. Tsugi may provide structured lessons and progress records, while Classroom 50 may manage repository assignments for facilitated cohorts. These are **optional deployment layers**, not dependencies of the core curriculum. Separate instructional content, learning activities, evidence, evaluation, and completion records. Do not assume direct Tsugi–Classroom 50 integration exists without verification.

> **Important:** The original GitHub Classroom service was retired on August 28, 2026. Do not build against its retired APIs or workflows. The architecture considers Classroom 50 instead.

## What's in this handoff

- **`workshop_development_handoff_snapshot.md`**: Decisions, six-module plan, phased architecture, repository layouts, current deliverables, acceptance criteria, and a paste-ready agent task.
- **`github_research_workshop_starter_v2.zip`**: Existing curriculum blueprint, README, contribution guide, proposed license notice, code of conduct, attribution, and AI agent instructions.

**Not yet built:** Complete instructor guides, participant workbooks, slide decks, synthetic dataset/template repository, deployed Tsugi course, Classroom 50 configuration, or platform integrations.

## Next development milestone

The receiving agent should:

1. Add **Platform Independence and Learning Interoperability** to `curriculum/blueprint.md`.
2. Align `AGENTS.md`, `.github/copilot-instructions.md`, and the repository README with that decision.
3. Develop **Module 1** as a complete 90-minute instructor and learner package.
4. Create a fictional, accessible version-comparison exercise using synthetic content.
5. Validate internal links, instructional timing, privacy, licensing language, and learning-outcome alignment.
6. Report precisely what was created, changed, validated, and remains outstanding.

## Guardrails for future work

- Do not turn the core workshop into a programming course.
- Do not require Tsugi or Classroom 50 to access or complete the curriculum.
- Do not introduce personal data, credentials, restricted datasets, or unverified claims.
- Do not treat the presence of a file as proof of research quality or competency.
- Do not treat the proposed CC BY 4.0 notice as final rights-holder authorization.
- Do not describe planned materials or integrations as completed.

## Instructions to a new Copilot agent

> Read this README, `workshop_development_handoff_snapshot.md`, and the contents of `github_research_workshop_starter_v2.zip` before making changes. Follow the handoff's agreed architecture and prioritized tasks. First update the blueprint and agent instructions to reflect platform independence and the distinction between content, activity, evidence, evaluation, and completion records. Then build a complete, accessible, browser-first Module 1 instructor guide and participant workbook. Preserve existing materials, use synthetic examples, verify all deliverables, and identify unresolved deployment decisions rather than inventing integrations.

## Status and ownership

This is a **planning and development snapshot**, not a published course or live platform deployment. The project owner must still confirm repository stewardship, licensing authority, a private code-of-conduct reporting contact, and any learner privacy or integration arrangements before public release or production use.

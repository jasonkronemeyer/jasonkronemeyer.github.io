---
layout: post
title: "Teaching Computers to Find What Matters: Understanding F1 and Connected Data Intelligence"
date: 2026-12-23
author: Jason Kronemeyer
categories:
  - education
  - artificial intelligence
  - data science
  - connected data intelligence
tags:
  - CDI
  - F1 Score
  - Precision
  - Recall
  - AI Literacy
  - Knowledge Graphs
  - Data Provenance
  - High School STEM
description: >-
  A high school lesson on precision, recall, F1, and how Connected Data
  Intelligence connects information to meaning, relationships, and sources.
math: true
---

# Teaching Computers to Find What Matters
## Understanding F1 and Connected Data Intelligence

**Grades:** 9–12  
**Subjects:** Computer Science, Mathematics, Data Science, AI Literacy  
**Time:** 55–60 minutes  
**Prerequisites:** Fractions, percentages, and basic tables

## Learning objectives

By the end of the lesson, students will be able to:

1. Explain precision, recall, and F1 in everyday language.
2. Calculate all three metrics from a simple classification example.
3. Distinguish extracting information from connecting it meaningfully.
4. Describe how provenance supports verification.
5. Evaluate trade-offs between missed opportunities and incorrect recommendations.

## 1. What is Connected Data Intelligence?

Computers can search documents and retrieve facts, but finding a fact is not the same as understanding it. **Connected Data Intelligence (CDI)** is an approach to organizing and using information through its meaning, relationships, and sources so people and systems can discover, verify, and act on knowledge.

Imagine a computer finds this statement: “A $2,000 scholarship is available.” To help a student, we also need to know who offers it, who qualifies, its deadline, and where those claims came from.

A simple knowledge graph might connect:

- Scholarship **offered by** Community Foundation
- Scholarship **supports** Engineering Students
- Scholarship **requires** Graduation This Year
- Scholarship **documented in** Official Announcement

Those relationships make the fact more useful. They also create new opportunities for mistakes if the connections are wrong.

## 2. Our scholarship-finder example

Suppose school staff verify that a collection of documents contains **20 actual scholarships**. An AI identifies 18 items as scholarships. Of those, 15 are correct, three are incorrect, and five real scholarships are missed.

| Measurement | Count |
|---|---:|
| Actual scholarships | 20 |
| AI identifications | 18 |
| Correct identifications (true positives, TP) | 15 |
| Incorrect identifications (false positives, FP) | 3 |
| Missed scholarships (false negatives, FN) | 5 |

### Precision: When the AI finds something, is it right?

$$
P = \frac{TP}{TP+FP} = \frac{15}{15+3} = \frac{15}{18} \approx 0.833 = 83.3\%
$$

Precision measures the proportion of AI identifications that are correct.

### Recall: Did the AI find what was there?

$$
R = \frac{TP}{TP+FN} = \frac{15}{15+5} = \frac{15}{20} = 0.75 = 75\%
$$

Recall measures the proportion of actual scholarships the AI found.

### F1: How well does the AI balance both?

A model could identify only two scholarships, both correctly. It would have 100% precision but only 10% recall. F1 combines precision and recall using their **harmonic mean**:

$$
F_1 = \frac{2PR}{P+R}
$$

For our example:

$$
F_1 = \frac{2(15/18)(15/20)}{(15/18)+(15/20)}
= \frac{30}{38} \approx 0.7895
$$

**F1 ≈ 78.95 on a 0–100 scale.** This is *not* simply “79% accuracy.” It is a score balancing precision and recall. A higher score indicates a better balance for this particular evaluation, not guaranteed trustworthy recommendations.

## 3. What F1 does and does not tell us about CDI

F1 can help assess whether a system extracted the right scholarship items. CDI also needs to assess whether each extracted item is correctly interpreted, linked, and supported by evidence.

| Dimension | Question |
|---|---|
| Precision | Of the items identified, how many were correct? |
| Recall | Of the actual items, how many were found? |
| F1 | How well are precision and recall balanced? |
| Relationship accuracy | Are scholarships connected to the correct students, programs, and organizations? |
| Provenance | Can each claim be traced to its source? |
| Semantic consistency | Does “supports engineering students” mean something different from “offered by an engineering company”? |

**Example:** If an AI incorrectly labels a scholarship as open to ninth graders when the official announcement says “graduating seniors only,” a knowledge graph may recommend it to the wrong student. Even a strong extraction F1 does not guarantee correct eligibility links.

Provenance is the record of where a claim originated. It lets a student check the official announcement. Provenance supports verification but does not, by itself, prove a claim is true.

## 4. Classroom activity: Scholarship Finder Challenge

**Time:** 20 minutes  
**Format:** Pairs or groups of three  
**Materials:** Paper or spreadsheet, calculator, activity table, optional index cards and markers

### Scenario

Two hypothetical AI systems search the same documents containing **20 verified scholarships**.

| | System A | System B |
|---|---:|---:|
| Items flagged as scholarships | 10 | 22 |
| Correct flags (TP) | 10 | 18 |
| Incorrect flags (FP) | 0 | 4 |
| Real scholarships missed (FN) | 10 | 2 |

### Student instructions

**Round 1: Measure (7 minutes)**

1. Calculate precision, recall, and F1 for both systems. Show the fractions and rounded percentages.
2. Decide which system has the higher F1.
3. Explain one reason a student might prefer System A and one reason a student might prefer System B.

**Round 2: Connect (8 minutes)**

Create a miniature CDI knowledge graph on paper with these fictional entities:

- **Student:** Alex, a graduating senior interested in engineering.
- **Student:** Jordan, a ninth grader interested in engineering.
- **Scholarship:** Lakes Scholarship, available only to graduating seniors studying engineering.
- **Scholarship:** Community Exploration Award, available to students in grades 9–12.
- **Source:** Official Scholarship Bulletin, dated September 15 (fictional classroom document).

Draw arrows with labels such as **eligible for**, **interested in**, and **documented in**. Add a source label beside each scholarship eligibility rule. Then deliberately draw **one incorrect relationship**, circle it, and explain how you would detect and fix it using the source.

**Round 3: Defend (5 minutes)**

Each group shares its preferred system and one rule for trustworthy scholarship recommendations. Other groups may challenge whether the rule addresses precision, recall, relationships, or provenance.

### Reflection prompts

- Which error is worse in this scenario: recommending an ineligible scholarship or missing an eligible one? Why?
- Would your answer change if the AI were helping with medical information rather than scholarships?
- Why doesn't a high F1 score prove that a CDI knowledge graph is reliable?

## 5. Assessment criteria

### Formative checks during the lesson

- Ask students to identify TP, FP, and FN from the initial table.
- Have students explain why a system with 100% precision can still be unhelpful.
- Check that knowledge graph arrows use meaningful labels and point to the intended entities.
- Ask students to distinguish a source citation from proof of correctness.

### Rubric (20 points total)

| Criterion | 4 points | 3 points | 2 points | 1 point | 0 points |
|---|---|---|---|---|---|
| Precision, recall, F1 calculations | Both systems correct with work shown | Minor arithmetic or rounding error | One system substantially correct | Partial formulas or attempts | No valid work |
| Interpretation of trade-offs | Explains both false positives and missed opportunities with context | Explains both with limited context | Explains one clearly | Vague or partly incorrect | No meaningful explanation |
| CDI relationships | Accurate entities, labeled links, and justified correction | Mostly accurate graph and correction | Some meaningful links, limited correction | Major link confusion | No usable graph |
| Provenance and verification | Identifies sources and explains verification limits | Sources identified, basic verification explanation | Mentions source without clear verification | Confuses citation with truth | No provenance understanding |
| Communication and reasoning | Clear, evidence-based group defense | Mostly clear defense | Partly supported claim | Unsupported preference | No defense |

**Suggested proficiency threshold:** 15/20 points, with at least 2/4 in both calculations and provenance. This is a classroom recommendation, not a standardized benchmark.

### Exit ticket (5 minutes)

1. In one sentence, define precision.
2. In one sentence, define recall.
3. Why does F1 combine both?
4. Name one way a knowledge graph could be wrong even if extraction F1 is high.
5. What would you check before trusting an AI scholarship recommendation?

## 6. Teacher notes and facilitation guide

### Suggested pacing

| Segment | Time |
|---|---:|
| Hook and CDI explanation | 8 min |
| Worked precision, recall, and F1 example | 12 min |
| CDI, relationships, and provenance discussion | 8 min |
| Scholarship Finder Challenge | 20 min |
| Exit ticket and debrief | 7 min |
| **Total** | **55 min** |

### Preparation

- Display or distribute the two data tables and the three equations.
- Prepare a one-page fictional scholarship bulletin for the knowledge graph exercise, or use the scenario text as the source.
- If using spreadsheets, let students calculate values in cells but require a written interpretation.
- Remind students that all scholarship names and students in this exercise are **fictional**.

### Instructional moves

- Start by asking: “Would you rather receive one perfect recommendation or nearly every possible opportunity, including some mistakes?” Let students defend different answers.
- Model TP, FP, and FN with colored marks before introducing formulas.
- Emphasize that **F1 does not include true negatives** and is not identical to overall accuracy.
- When discussing CDI, ask students to distinguish an **entity** (scholarship) from a **relationship** (eligible for) and a **source** (bulletin).
- Make clear that the knowledge graph progression is an instructional illustration of CDI, not a formal definition of its architecture.

### Common misconceptions and corrections

| Misconception | Teacher response |
|---|---|
| “F1 of 79 means 79% of every answer is right.” | F1 combines precision and recall; it is not overall accuracy. |
| “100% precision means a perfect system.” | It may still miss most real opportunities. Check recall. |
| “A source link proves the claim.” | A source allows checking; the source itself may be outdated or mistaken. |
| “Correct facts guarantee correct connections.” | Eligibility, deadlines, and relationships must also be checked. |
| “The higher-F1 system is always best.” | Error costs and use case matter. |

### Differentiation

- **Additional support:** Provide prefilled TP/FP/FN values, a calculator, and sentence starters: “System __ has higher recall because __.”
- **Extension:** Have advanced students derive the equivalent formula $F_1 = 2TP/(2TP+FP+FN)$ and explain why true negatives do not appear.
- **Collaborative option:** Assign roles: calculator, graph builder, and source verifier.
- **Accessibility:** Provide text descriptions of graph connections alongside arrows and do not rely on color alone.

### Teacher answer key

**System A:**

$$
P_A = \frac{10}{10} = 1.00,\quad
R_A = \frac{10}{20} = 0.50,\quad
F_{1,A} = \frac{2(1.00)(0.50)}{1.00+0.50} \approx 0.6667
$$

**System B:**

$$
P_B = \frac{18}{22} \approx 0.8182,\quad
R_B = \frac{18}{20} = 0.90,\quad
F_{1,B} = \frac{2(0.8182)(0.90)}{0.8182+0.90} \approx 0.8571
$$

| Metric | System A | System B |
|---|---:|---:|
| Precision | 100% | 81.82% |
| Recall | 50% | 90% |
| F1 (0–100 scale) | 66.67 | 85.71 |

**Discussion:** System B has the higher F1 and finds more scholarships. System A makes no false identifications. A defensible choice must consider whether missed opportunities or incorrect recommendations are more costly, and how human verification will work.

**Graph check:** Alex may be eligible for both fictional awards, subject to any additional requirements; Jordan is not eligible for the graduating-seniors-only Lakes Scholarship but may be eligible for the Community Exploration Award. Students should trace the eligibility rules to the fictional bulletin and avoid claiming that interest alone establishes eligibility.

## 7. Beyond scholarships

The same reasoning applies when CDI connects broadband infrastructure to underserved communities, workforce training to careers, or research evidence to policy decisions. Extraction quality matters, but so do meaning, correct relationships, provenance, and responsible use.

**Final thought:** F1 helps us measure how well a computer finds the pieces of knowledge. CDI helps us connect those pieces into a meaningful, traceable picture of the world. **Finding information is not the same as understanding it, and understanding it is not the same as knowing whether to trust it.**

## Further reading

- [Scikit-learn: F1 score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html)
- [Scikit-learn: Precision and recall](https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html)
- [W3C: PROV overview](https://www.w3.org/TR/prov-overview/)
- [W3C: RDF 1.1 concepts](https://www.w3.org/TR/rdf11-concepts/)

*Publishing note: LaTeX equations use MathJax-compatible delimiters. The `math: true` frontmatter field requires a Jekyll layout configured to load a math renderer.*

---
layout: project
title: 'GoalForge'
description: 'A multi-Skill collaborative Agent workflow with a HITL review loop that turns user interviews into traceable, auditable KAOS goal models.'
date: '2026-11-30'
category: AI Agent Application
tags: [AI Agent, Skills, KAOS, HITL, Evaluation, Python]
displayOrder: 3
source: https://github.com/smwy-cj/GoalForge
sample: false
draft: false
---

## Project Overview

**GoalForge** is a personal project targeting generative-AI-assisted requirements engineering. Using a **modular Skills orchestration mechanism**, it reproduces and systematically improves upon the goal-extraction and KAOS goal-modeling pipeline proposed in the paper *Generative Goal Modeling*.

When applying LLMs to requirements analysis in practice, the real bottleneck is rarely "the model can't write anything"—it is that **outputs are untrustworthy and hard to bring into engineering review**:

- **Premature summarization & omissions**: Feeding long interviews wholesale into an LLM often causes existing everyday core needs to be filtered out as background chatter, or merges distinct intents into vague summaries;
- **Hallucinations & broken evidence trails**: Extracted goals lack exact character-level source spans, and merging/splitting goals easily drops preconditions or verbatim provenance;
- **Distorted relationships & no feedback loop**: Models frequently confuse temporal precedence or a single implementation tactic with a sufficient refinement, and lack structured human review and incremental rebuild mechanisms.

Guided by three product principles—**"Traceable, Verifiable, and Iterative"**—GoalForge decomposes end-to-end requirements modeling into three sequentially collaborating Skills, backed by a **Human-in-the-Loop (HITL) review cycle** and a **34-interview full evaluation benchmark**, converting raw interview transcripts into structured, interactively reviewable KAOS goal models and analysis artifacts.

---

## Core Architecture & Workflow Design

Rather than relying on a black-box "one giant prompt to draw a diagram" approach, GoalForge separates the pipeline into **3 independent Skills with crisp responsibilities and decoupled I/O contracts**, pairing LLM semantic reasoning with deterministic scripts that enforce mechanical validation and anti-tampering checks:

```text
Raw Interview Transcripts / Field Notes
        │
        ▼
[1] goal-extraction (Goal Extraction & Evidence Provenance)
    ├─ Sliding-window capture (window/stride) → full-text reconciliation → one-goal-one-action split/merge
    ├─ Unicode character-offset quote anchoring & support-level audit (direct / inferred / insufficient)
    └─ Candidate coverage ledger (keep / merge / split / exclude / uncertain)
        │  extraction-3 contract
        ▼
[2] goal-model-building (KAOS Modeling & Single-Source Delivery)
    ├─ 4 directed independent link types: specialization / realization / contribution / precedence
    ├─ Jointly sufficient AND-refinement groups (normal/exception scenarios & counterexample checks)
    └─ Single-source export: interactive HTML review page / JSON / Markdown / SVG (zero format drift)
        │  kaos-2 contract
        ▼
[3] model-review (Engineering Checks & HITL Review Loop)
    ├─ Deterministic script consistency validation + semantic review
    ├─ Granular human review & annotations by Goal / Link / Refinement Group
    └─ Source SHA-256 hash binding → impact-scope calculation → draft-copy rebuild
```

### Overview of the Three Core Skills

| Skill Name | Core Responsibilities | Key Trust & Safeguard Mechanisms |
|---|---|---|
| `goal-extraction` | Windowed capture, full-text reconciliation, semantic split/merge, quote anchoring, and coverage auditing | Strictly blind read-only access to raw source; character-offset anchoring with duplicate-quote disambiguation; forbids marking partial support as direct support; outputs full candidate-disposition audit ledger |
| `goal-model-building` | Constructs 4 independent directed link types and jointly sufficient AND-refinement groups; exports multi-format artifacts from one source | Separates independent links from sufficient refinements; permits isolated nodes and multiple roots instead of inventing synthetic parent goals; generates HTML/JSON/MD/SVG from one canonical machine model |
| `model-review` | Engineering consistency verification, semantic review, and real user-feedback propagation | SHA-256 hash binding across source text and deliverables; precondition checks, transactional draft copies, and rollback; feedback edits automatically invalidate affected prior judgments and trigger re-evaluation |

---

## Evaluation Benchmark & Three Iteration Rounds (v0 → v3)

To avoid declaring victory after eyeballing a handful of cherry-picked examples, GoalForge curates **34 real user interviews (2,692 dialogue turns, `DOC003`–`DOC036`)** from the paper's public dataset, establishing a unified benchmark of **411 human reference items** (covering all 15 RQ2 interviews with 249 human Goals/Actions, plus 162 reference goals across the remaining 19 interviews) across three complete iteration cycles:

1. **v0 → v1 (Architecture Convergence & Rule Completion)**: Consolidated an early 4-skill pipeline into the 3-skill core chain, introducing KAOS refinement-group rules and partial-support downgrading to fix sparse hierarchies and fragmented responsibilities.
2. **v1 → v2 (Windowed Capture & Independent Link Layer)**: Implemented sliding-window local capture, candidate coverage ledgers, and the `kaos-2` four-link layer inspired by the paper—while full-benchmark re-evaluation exposed regressions on certain documents and dropped everyday usages.
3. **v2 → v3 (5 Root-Cause Fixes & Script Hardening)**: Through microscopic step-by-step tracing on `DOC003` and bad-case attribution across all 34 interviews, five recurring failure modes were pinpointed and resolved across 15 files via **clearer spec clauses + non-breaking top-level `warnings` script diagnostics**, preserving 100% backward compatibility with historical models:

| Diagnosed Root Cause | Targeted Remediation (Spec + Script) |
|---|---|
| **1. Core existing everyday usages mistakenly dropped as background** | Explicitly distinguishes retainable everyday usages from pure background chatter; script verifies the `existing_usage_checked` sign-off field |
| **2. Lost conditions & broken provenance during merge/exclude** | Forbids marking absorbed candidates as `exclude`; script emits automatic warnings for dropped inherited sources and `unlinked_referenced_source` |
| **3. Misclassifying wishes vs. workarounds as conflicts & closing lower bounds** | Separates ideal wishes from constraint-driven workarounds (distinct validity conditions do not conflict); preserves open lower bounds like `at least` |
| **4. Bypassing "windowed-first, full-text-second" capture order** | Logs `capture_order` in the ledger; script raises a `window_order_deviation` warning whenever order is violated |
| **5. Ambiguous link boundaries & spurious sufficient AND refinements** | Adds four-link disambiguation rules and 3 AND-counterexample bans; auto-marks multi-goal zero-link models lacking investigation logs as `blocked` |

---

## Experimental Results & Validation

In full 34-interview blind evaluation and independent engineering re-verification, `v3` achieved the project's strongest engineering reliability and content completeness:

### 1. Unified-Criteria Quantitative Comparison (34 Interviews / 411 Human References)

| Evaluation Scope | Paper RQ2 Artifacts (Re-evaluated) | v1 Round 1 | v2 Round 2 (3-run avg) | **v3 Release (Full Blind Run)** |
|---|---:|---:|---:|---:|
| **All 15 RQ2 Interviews (249 Human G/A)** | 41.8% (104) | 77.5% (193) | 74.2% (184.7) | **83.1% (207/249)** |
| ↳ Human Goals G (127 items) | 46.5% (59) | 87.4% (111) | 82.4% (104.7) | **89.0% (113/127)** |
| ↳ Human Actions A (122 items) | 36.9% (45) | 67.2% (82) | 65.6% (80.0) | **77.0% (94/122)** |
| **RQ2 Valid Requirements Subset (156 supported+qualified)** | 50.0% (78) | 94.9% (148) | 90.2% (140.7) | **96.8% (151/156)** |
| **Additional 19 Interviews (162 Reference Goals)** | — | 91.4% (148) | 81.7% (132.3) | **92.6% (150/162)** |

> Note: Percentages above are re-evaluated under the project's unified strict semantic-completeness rubric (to measure cross-version completeness consistently) rather than copied directly from the original paper's scoring rubric.

### 2. Engineering Reliability & Cross-Engine Robustness

- **100% Engineering Compliance & Blind Isolation**: Across all 34 interviews, `340/340` deliverable manifest hashes and `34/34` raw source hashes matched; coverage, provenance, and model-check warning counts were all `0 / 0 / 0`; anti-contamination scans reported 0 hits.
- **Zero Inflation on Boundary Cases**: The `supported` subset reached `113/113 (100.0%)`, while all 27 non-valid reference items (`overstated`, `unsupported_part`, `historical`) maintained **0 false positives**; the single case flagged `blocked` was confirmed upon inspection to stem from a bundled leading question in the transcript.
- **Cross-Engine Consistency & Regression Suite**: On a 4-interview hard-case blind benchmark, running the exact same 44-file Skills bundle on both Antigravity and Codex produced **identical scores (`53/61 = 86.9%`)**; the repository's **139 automated regression tests (126 Python + 13 JS)** all pass.

---

## Interactive Delivery Preview

GoalForge's generated interactive HTML review page supports switching between **"Valid Refinement Graph / Goal Inventory / Goal Links"** views, letting reviewers inspect verbatim evidence, applicability conditions, and link rationales item by item, submit review feedback, or export SVGs.

![GoalForge goal modeling and review UI example (DOC023)](/images/goalforge/doc023-review.png)

![GoalForge goal modeling and review UI example (DOC036)](/images/goalforge/doc036-review.png)

---

## Current Limitations & Next-Phase Roadmap (v3.1)

Full evaluation did not stop at green checks and higher recall—it also surfaced new trade-offs introduced by `v3`'s high recall, which define the next phase of work:

1. **Over-splitting micro-steps & elevating non-goals**: Total extracted goals rose to 1,245 (36.6 per interview), with some routine UI interactions, jokes, or abandoned past workarounds split too finely; rules for "core action granularity" and "non-goal filtering" will be tightened.
2. **Graph connectivity & AND-group structural refinement**: Isolated nodes currently account for `27.3%` of non-negated graphs, alongside `17.2%` degenerate single-child AND groups and occasional OR branches mixed into AND groups; upcoming work introduces single-child group validation, link polarity (`positive / negative` contribution), and structured isolated-node review.

---

## References

- Paper baseline: *Generative Goal Modeling* and its public research dataset (`study1`, 34 interviews & RQ2 comparison artifacts)
- Modeling methodology: KAOS (Knowledge Acquisition in autOmated Specification) goal-refinement framework
- Source code & full experiment logs: [GitHub - smwy-cj/GoalForge](https://github.com/smwy-cj/GoalForge)

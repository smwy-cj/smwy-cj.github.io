---
layout: project
title: 'EduFlow'
description: 'An autonomous Agent demonstration system for university CS courses, supporting frame-by-frame interactive walkthroughs and Manim video export.'
date: '2026-09-30'
category: AI Agent / EdTech
tags: [AI Agent, LangGraph, React, TypeScript, FastAPI, Manim]
displayOrder: 2
source: https://github.com/jeannie-jy/EduFlow-Agent
sample: false
draft: false
---

## Project Overview

**EduFlow (EduFlow-Agent)** is an AI-assisted teaching Agent application built for university Computer Science and Software Engineering courses.

In core CS courses—such as Data Structures, Algorithms, Operating Systems, and Computer Networks—key concepts are deeply abstract: students struggle to grasp dynamic state transitions from static slides, while producing high-quality animated lectures and walkthrough videos manually is prohibitively time-consuming for instructors. EduFlow aims to close the full loop from **"Topic Input → Autonomous Pedagogical Planning → Frame-by-Frame Interactive Walkthrough → High-Definition Manim Video Export"**, making abstract state evolution observable, manipulable, and reviewable.

- **Team & Role**: 3-person team, Project Lead (requirements definition, product & interaction architecture, design system, and frontend engineering)
- **Timeline**: 2026.05 – 2026.09 (iterated from competition prototype to full v1.0 engineering release)
- **Outcome**: Won **Second Prize in the Nanjing University EL Intelligent Application Development & Innovation Competition**, with full-stack engineering sign-off and cloud deployment verification

![EduFlow landing page overview](/images/eduflow/landing.png)

---

## Product Thinking & Core Design

### 1. User Personas & Disciplined MVP Scope

Early on, we segmented university CS teaching users into three personas: **students** (who need to inspect step-by-step state transitions and experiment with parameters), **instructors** (who need controllable, editable dynamic courseware and videos tailored to their teaching style), and **teaching assistants** (who batch-produce and review instructional walkthrough assets).

In scoping the product, we deliberately trimmed heavy LMS features—such as live classrooms, roster management, and assignment distribution—focusing the MVP on the content-generation and editing loop **"from multimodal inputs (natural language / PDF & PPT slides / source code) to interactive walkthroughs and video delivery"**, initially covering six core CS subjects: Data Structures, Algorithms, Operating Systems, Computer Networks, Databases, and Software Engineering.

### 2. Multi-Node Agent Workflow & Human-in-the-Loop (HITL)

Single-shot LLM generation of instructional content often suffers from structural drift, factual hallucinations, or poor alignment with an instructor's pacing. EduFlow adopts a stateful 5-node workflow built on **LangGraph**, embedding **Human-in-the-Loop (HITL)** checkpoints at critical decision gates:

```text
Multimodal Input (Natural Language / Slides / Code)
        │
        ▼
   [ Planner ] ── Designs learning objectives, prerequisites & step-by-step outline
        │
        ▼
  ╔═════════════════╗
  ║ HITL Interrupt  ║ ◀── Instructor confirms / edits / constrains teaching plan (can reject)
  ╚═════════════════╝
        │
        ▼
 [ Knowledge ] ── Queries domain terminology vector store & builds knowledge graph
        │
        ▼
    [ Coder ] ── Generates unified frame-by-frame intermediate representation (DSL)
        │
        ▼
  [ Quality ] ── Schema validation + state consistency checks + 6-dimension LLM rubric
        │
        ├── Failed ──▶ [ Reflection ] Iterative revision loop
        ▼
  Passed & Delivered ──▶ Web Interactive Player & Manim Video Export
```

Through **"upfront plan approval + frame-level locking + partial regeneration + version tracking"**, the system turns AI from an uncontrollable black-box generator into a calibrated instructional collaborator that instructors can steer at any moment.

### 3. From "Stacked Cards" to a Unified Teaching Artifact Workbench

During a major refactor in v0.8, we observed that stacking 10 modular outputs—mind maps, knowledge cards, walkthroughs, quizzes, etc.—sequentially down a single long page caused severe information overload and obscured the pedagogical narrative.

We restructured the information architecture into **four task domains**, housing each module's dedicated interactive experience inside one unified workbench:

| Task Domain | Included Modules | Core User Task |
| :--- | :--- | :--- |
| **Teaching Flow** | Teaching Plan, Mind Map, Learning Path | Review knowledge structure and instructional sequence |
| **Core Walkthrough** | Frame-by-Frame Script, Interactive Demo, Code Sandbox | Demonstrate state transitions and run parameter experiments |
| **Reinforcement** | Knowledge Cards, Quizzes, Common Pitfalls, Algorithm Comparisons | Clarify concepts and diagnose misconceptions |
| **Publishing** | Manim Video, Subtitles, Source Asset Export | Configure previews, async rendering, and course delivery |

At the same time, every artifact shares a unified state machine (`queued → generating → needs_review → approved → published`) with upstream dependency awareness—for instance, editing a walkthrough script automatically flags the video module as *"Source content updated; re-render required"*.

### 4. DSL-Driven Dual-Path Rendering

To avoid diverging logic between the web player and exported videos, the system defines one unified frame-by-frame intermediate representation (DSL): a single validated DSL drives both the **real-time Web interactive player** (supporting pause, step back, playback speed control, parameter previews, and controlled recomputation) and the **Manim CE + FFmpeg video export pipeline** (deterministic compilation by default, optional LLM visual choreography with automatic fallback).

![EduFlow interactive Dijkstra walkthrough](/images/eduflow/dijkstra-interaction.png)

![EduFlow frame-by-frame editing workbench](/images/eduflow/frame-workbench.png)

---

## Visual System & Interaction Experience

Visually, EduFlow deliberately departs from the ubiquitous "blue-purple neon gradient + floating Bento cards" AI aesthetic, anchoring on the design north star **"Academic Paper × Interactive Technical Manuscript × Rational Teaching Lab"** (codified in `DESIGN.md`):

- **Semantic Dual-Theme System**: Offers **Light (aged manuscript paper)** and **Dark (late-night study)** themes plus system-following mode; all components are driven by semantic tokens so hierarchy stays consistent without relying on color alone to convey state.
- **Interruptible Motion & Accessibility**: Motion exists strictly to clarify causal state transitions; scrubbing the timeline or jumping frames immediately hands control back to the user, alongside full keyboard navigation, `prefers-reduced-motion` static checkpoint fallbacks, and 200% zoom usability.
- **No-Login Public Interactive Demo**: The landing page embeds a backend-free, deterministic **Dijkstra's Algorithm interactive walkthrough**, letting visitors experience core step-by-step execution immediately without signing in or supplying an API key.

---

## Tech Stack & Engineering Practices

```text
Frontend : React 18 + TypeScript + Vite 8 + Tailwind CSS 4 + Base UI
Backend  : Python 3.12 + FastAPI + LangGraph + Alembic + Resumable SSE
Data     : PostgreSQL 16 (pgvector) + Redis 7 + MinIO (ArtifactStore)
Video    : Manim CE + FFmpeg + Isolated Render Sandbox (network_mode: none)
LLM      : DeepSeek / Qwen (BYOK + KMS) + text-embedding-v4
```

- **Resumable SSE Streaming**: Generation progress is persisted to an event ledger, supporting page reloads, disconnect replay, and decoupling background generation tasks from frontend connections.
- **Security & Isolation**: Model API keys support BYOK (Bring Your Own Key) and KMS encryption; document parsing and Manim video rendering execute inside network-disabled (`network_mode: none`), credential-free sandbox containers.
- **Testing & Evaluation**: Frontend coverage spans 44 test files / 316 automated tests; backend evaluation uses **EduFlowBench** (50 core benchmark cases plus Prompt Injection and Tool test suites), achieving 50/50 core baseline verification in v1.0.

---

## My Key Responsibilities

1. **User Research & Product Definition**: Led early interviews with CS instructors and students, defined product positioning and MVP boundaries, and authored the complete *Autonomous Agent Teaching Demonstration System Requirements Package*.
2. **Interaction Architecture & Workbench Refactor**: Designed the HITL approval flow and four-domain artifact workbench, unified the UX across 10 modular outputs, and designed key user flows including MVP email authentication.
3. **Design System & Core Frontend Implementation**: Authored the `DESIGN.md` visual and motion specification, and built the narrative landing page, no-login Dijkstra explorer, dual-theme switcher, unified artifact workbench, and backend API integrations in React + TypeScript.
4. **Delivery & Production Deployment**: Led competition pitch demos and delivery coordination, and continued post-competition frontend polish, Render production deployment setup, and video-export verification.

---

## Source Repository

- Source code: [GitHub - jeannie-jy/EduFlow-Agent](https://github.com/jeannie-jy/EduFlow-Agent)

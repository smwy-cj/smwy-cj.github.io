---
layout: article
title: Skill Mechanics and How to Create One
description: Teaching AI and agent applications to handle specialized tasks using Skills
date: '2026-10-15'
category: Study Notes
tags: [Markdown, skill, Agent]
sample: false
draft: false
---

## Introduction

***Skill***: Within an AI agent, a Skill is essentially a reusable specification of task behavior—when an LLM encounters a specific type of task, it can operate according to preset workflows, rules, and tools.

[Detailed Skill Specification](https://agentskills.io/specification)

Currently, mainstream LLM applications such as [OpenAI Codex](https://developers.openai.com/api/docs/guides/tools-skills) and Claude can build Skills following the `SKILL.md` behavioral specification.

## Creation

### Core File Structure

A reusable Skill:

```text
skill-name/
├── SKILL.md          # Required: metadata + instructions
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
├── assets/           # Optional: templates, resources
└── ...               # Any additional files or directories
```

#### Core File: `SKILL.md`

`SKILL.md` must contain at least the `name` and `description` YAML metadata fields (see the specification linked above for details):
- `name`: Unique identifier for the Skill, ideally lowercase letters and digits.
- `description`: Explains the Skill's use cases and when it should be invoked.
- In addition, `SKILL.md` should include a Markdown body describing the actual workflow, including but not limited to: license, **concrete working steps**, constraints and boundaries, **input/output formats**, callable tools, etc.

Minimal example:
```markdown
---

name: skill-name
description: A description of what this skill does and when to use it.

---
```

#### Optional Directories

- `scripts/`: Performs deterministic tasks such as validation, computation, and file processing, typically executable scripts (`Python`, `Bash`, `JavaScript`).

- `references/`: Provides supplementary theory, rules, and reference examples, usually Markdown files covering details, format specifications, or domain guidelines (`finance.md`, `legal.md`, etc.).

- `assets/`: Stores standard output templates and static resources, such as templates, images, and data assets (lookup tables, schemas).

Example:
```text
goal-modeling/
├── SKILL.md             # Core definition (required)
├── references/          # Domain knowledge (optional)
│   ├── kaos-rules.md
│   └── examples.md
├── scripts/             # Execution scripts (optional)
│   └── validate.py
└── assets/              # Output templates (optional)
    └── goal-template.md
```

### Creation Workflows

Using OpenAI Codex as an example to illustrate the main ways to create a Skill:

#### Method 1: Manual Creation

Manual creation can be split into project-level and user-level approaches.

##### Project-Level Skill

The Skill is placed inside a single project and used only within that project.

Create `.agent/skills/<skill-name>/SKILL.md` in the project root directory:

```text
your-project/
└── .agents/
    └── skills/
        └── goal-modeling/
            └── SKILL.md
```

Usage: Instruct Codex in natural language, e.g., "Use the xx SKILL to do..."

##### User-Level Skill

You can place the Skill inside the `.codex/skills/` directory so that it is available across all projects.

#### Method 2: Creation via Built-in Tooling

Use Codex's built-in `$skill-creator` helper tool and describe the Skill's name, content, boundaries, inputs/outputs, and reference details in natural language.

#### Method 3: Hosted API Execution Environment

Upload multiple `files[]` parts. Each part includes the path inside a single top-level folder.

```bash
curl -X POST 'https://api.openai.com/v1/skills' \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -F 'files[]=@./basic_math/SKILL.md;filename=basic_math/SKILL.md;type=text/markdown' \
  -F 'files[]=@./basic_math/calculate.py;filename=basic_math/calculate.py;type=text/plain'
```

Zip the top-level folder and upload the zip file:

```bash
curl -X POST 'https://api.openai.com/v1/skills' \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -F 'files=@./basic_math.zip;type=application/zip'
```

This approach is typically used when **building standalone agents with the OpenAI API**.

Moreover, Skills uploaded via `POST https://api.openai.com/v1/skills` are stored on the OpenAI API server rather than saved automatically in your local project or `.codex/` directory.

Usage: Invoked via Skill ID.

## Evaluation and Comparison

#### Evaluating a Skill

A Skill can be evaluated across three dimensions:

| Evaluation Dimension | Key Questions |
| --- | --- |
| Trigger accuracy | Does it trigger on relevant tasks? Does it misfire on unrelated tasks? |
| Execution correctness | Does it follow the workflow strictly and produce domain-compliant outputs? |
| Stability | Given a different test case, does it still yield reliable results? |

#### Skill Specifications vs. Automated Workflows

A Skill equips an LLM to handle a specific class of tasks, whereas an automated workflow orchestrates a fixed operational process.

The differences can be summarized as follows:

| Comparison Dimension | Skill | Automated Workflow |
| --- | --- | --- |
| Core Positioning | Reusable capability module | Task execution and orchestration mechanism |
| Primary Focus | How to accomplish a category of tasks | How tasks are triggered, executed, and chained |
| Execution Mode | Dynamically invoked by the Agent based on task needs | Executed via preset flows, conditions, or orchestration rules |
| Flexibility | Typically higher; allows flexible LLM reasoning | Depends on design; can be fixed or dynamic |
| Components | Instructions, domain knowledge, scripts, templates | Nodes, tasks, conditions, dependencies |
| Trigger Mechanism | Semantic matching by the Agent or explicit user invocation | Scheduled timers, events, APIs, user requests, etc. |
| Typical Use Cases | Requirements analysis, code review, goal modeling | CI/CD, approval pipelines, automated report generation |

A Skill is more like equipping an LLM with a structured "capability", while an automated workflow is a predetermined pipeline of execution steps.

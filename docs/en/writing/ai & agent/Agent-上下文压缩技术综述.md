---
layout: article
title: 'A Survey of Agent Context Compression Techniques'
description: 'Context Compression has become an essential pillar of modern Agent architectures and Context Engineering.'
date: '2026-11-17'
category: Study Notes
tags: [Agent, Context-Engineering, Context-Compression]
sample: false
draft: false
---

## Introduction

A simplified view of how an Agent operates:

![Figure 1: Simplified overview of the ReAct loop](./images/React-arch.png)

**ReAct A-T-O Architecture**: User interaction follows the loop of **Actions, Thoughts, and Observations**. In long-horizon conversational tasks, as iterations accumulate, **the model's historical context grows continuously**:
$$
C_t=I+H_t+O_t+M_t
$$
where:

- \(I\): system instructions, tool definitions, etc.
- \(H_t\): conversation history and execution trajectory
- \(O_t\): tool outputs and environment observations
- \(M_t\): task-relevant memory

This leads to **Context Explosion**, which manifests primarily in **three forms**:

1. Rising token cost and inference latency: historical messages are repeatedly fed back into the model input.
2. Context Rot: large volumes of irrelevant information interfere with locating valid evidence and can degrade decision quality.
3. Context window exhaustion: long-running tasks eventually exceed the window capacity for retaining all history.

Therefore, the core optimization objective of compression can be approximated as:
$$
\min |\widetilde C_t| \quad \text{s.t.}\quad \Delta Q(C_t,\widetilde C_t)\le \epsilon
$$
That is, minimizing the context size as much as possible within an acceptable bound on task quality degradation.

## Five Core Compression Techniques

| Technique | Core Idea | Key Strengths | Key Limitations |
| --- | --- | --- | --- |
| Truncation / Masking | Drop older messages or designated spans | Simple to implement, low cost | May lose critical information |
| Summarization | Use an LLM to condense execution history into concise summaries | Preserves high-level semantics with high compression ratio | Risk of summary distortion and omitted details |
| Pruning | Remove content based on relevance, importance, and dependencies | Preserves the exact original phrasing of retained items | Depends heavily on selection heuristics |
| Offloading + Retrieval | Store history in files or databases and fetch on demand | Original information remains recoverable | Adds retrieval overhead and risk of missed recall |
| Representation Compression | Compress information into a KV Cache subset or continuous latent vectors | High potential compression ratio | Requires model or serving-engine support; hard to interpret |

### Truncation: History Windowing

The simplest approach: applying a sliding window for compression:

```text
Before compression:
[M1, M2, M3, ..., M90, M91, ..., M100]

After compression:
[System, M91, M92, ..., M100]
```

It consumes no extra LLM or harness resources, is the simplest and fastest method, and works well for tasks with mostly short-term dependencies.

### Summarization: Semantic Compression

The most common compression method:

![Semantic summarization compression workflow](./images/Compression-display.png)

A typical implementation runs a dedicated turn asking the LLM to produce a structured summary recording the current goal, completed work, key decisions, constraints, failure reasons, and next actions.

More sophisticated variants include **Recursive Summarization** and **Hierarchical Summarization**, suitable for long tasks spanning multiple compression cycles.

The risk is that repeated summarization can **gradually erode fine-grained details**—especially numbers, file paths, user constraints, and root causes of failures.

### Pruning: Task-Relevance Trimming

While the previous two methods operate solely on the context buffer in isolation, Pruning **asks how much each piece of context actually contributes to the Agent's upcoming decisions**.

For example, a Coding Agent inspecting compiler logs:

```text
[Keep] error: undefined reference to foo()
[Drop] 500 lines of routine build output
[Keep] linker command and related dependency details
```

Concrete implementations rely on dependency analysis via **rules, semantic relevance, and tool-call structure**, or use an auxiliary model to score historical messages.

Compared with summarization, Pruning preserves the exact original form of retained items, making it especially valuable for code, file paths, error messages, and API parameters that require verbatim accuracy.

More recent research also selects what to retain based on how past items affect future agent actions—for instance, FOCUS (2026) models compression as a decision-preservation problem. [1](https://arxiv.org/abs/2609.37590)

### Offloading + Retrieval: External Storage and On-Demand Recovery

Well-suited for long-running Agents.

The Agent saves full tool outputs, conversation logs, or intermediate artifacts to **external storage**, keeping **only an index and essential notes** inside the active context:

```text
Agent Active Context
    │
    ├── Current task objective
    ├── Execution summary so far
    ├── Latest interactions
    └── References to external files
             │
             ▼
        File / Database
             │
             ▼
       Search / Retrieve
             │
             ▼
  Restore relevant raw records
```

File systems, relational databases, and vector databases can all store externalized context.

For example, LangChain's Deep Agents save oversized tool outputs to the filesystem and expose a short preview plus the file path to the main Agent, which can later read back details via file tools when needed.

This design **mitigates irreversible information loss**, but introduces a new challenge: the Agent must know *when* to restore historical records and *what* to retrieve.

### Representation Compression

This direction is oriented more closely toward models and inference systems.

It currently follows two main tracks:

- **KV Cache Compression**: Reduces memory and cache overhead during inference by selecting, evicting, merging, or quantizing KV Cache entries. It primarily targets model serving systems and typically requires inference engine support.
- **Latent Context Compression**: Uses an encoder to compress historical text or tool observations into a smaller set of continuous latent vector tokens before feeding them to the model.

For example, [Coca-Cola: Tools Need Not Speak in Text](https://arxiv.org/abs/2611.06500?utm_source=chatgpt.com) (November 2026) encodes tool observations into latent tokens and uses Action-Preserving Training to maintain decision quality before and after compression. The paper reports roughly 70%–89% token reduction in its Web Search Agent experiments—an encouraging, though still early, research result.

## When to Trigger Context Compression

| Trigger Strategy | Implementation | Suitable Scenarios |
| --- | --- | --- |
| Fixed threshold | Trigger at a given percentage of the context window | General-purpose Agents |
| Fixed interval | Compress once every N operations | Tasks with relatively predictable workflows |
| Task boundaries | Compress after completing a milestone or phase | Coding / Research Agents |
| Agent-initiated | Model decides when compression is needed | Long-horizon autonomous Agents |
| Learned policy | Train a controller to optimize timing and content | Research systems |

One notable development is **Autonomous Context Compression**.

In March 2026, LangChain introduced a tool for Deep Agents that lets the Agent proactively trigger compression. After completing a task phase, the Agent can compress context on its own instead of relying strictly on token-usage thresholds.

This strategy avoids interrupting critical execution steps mid-flight due to a rigid token threshold.

## How Leading Agent Frameworks Implement Context Compression

### LangChain / Deep Agents

Combines tool-output offloading, history summarization, filesystem recovery, and subagent context isolation. Its public implementation has used an 85% context-window threshold for automatic summarization.

Traits: open-source, configurable, and great for studying Agent Harness implementations.

### OpenAI Responses API

Supports server-side automatic compaction as well as a standalone `/responses/compact` endpoint. After compaction, an encrypted compacted item carrying key historical state can be passed forward without developers implementing summarization themselves.

Traits: native API support, with the compressed representation opaque to developers.

### Claude API / Claude Code

Provides server-side summary compaction, on-demand compression, tool-result clearing, and selective clearing of older thinking blocks, allowing compression timing and strategies to be tailored per task.

Traits: supports both semantic compaction and fine-grained context editing.

***

In addition, on-demand Skill loading, deferred tool-schema loading, and subagent isolation also effectively reduce context pressure on the main Agent. Prompt Caching primarily optimizes compute cost and latency for repeated prefixes rather than reducing token count inside the context itself.

## Practical Engineering Choices

For most everyday Agents, the following architecture is a solid starting point:

<img src="./images/architecture-cc.png" alt="Practical agent context compression architecture" style="zoom:50%;" />

The key is to preserve **user constraints**, **task objectives**, and **confirmed decisions** separately, while ensuring the compressed Agent can still trace back to original evidence.

### Recommended Reading

If you want to explore this area further, consider reading in this order:

- Survey: [Context Compression for LLM Agents (EMNLP 2026)](https://aclanthology.org/2026.emnlp-main.2396/?utm_source=chatgpt.com) — builds a taxonomy of compression targets, mechanisms, and control policies.
- Engineering practice: [Context Management for Deep Agents](https://www.langchain.com/blog/context-management-for-deepagents?utm_source=chatgpt.com) — explains how file offloading, summarization, and context recovery work together.
- Systems research: [CompactionBench / APEC](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/10/CompactionBench_preprint.pdf?utm_source=chatgpt.com) — analyzes the relationship between compaction timing, prefix caching, and end-to-end agent execution efficiency.

Overall, the most valuable engineering combination to master today is **tool-output compression + semantic history summarization + recoverable external memory**. For further research, promising directions include task-aware adaptive compression, decision reliability after compression, and how compression interacts with inference serving performance.

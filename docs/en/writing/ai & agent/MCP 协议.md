---
layout: article
title: 'MCP: An Open Standard Protocol and Why It Matters'
description: 'What is the Model Context Protocol (MCP), and how is it used in practice?'
date: '2026-10-16'
category: Study Notes
tags: [MCP, Study notes, Agent]
sample: false
draft: false
---

## Introduction

**MCP (Model Context Protocol)** is an open standard protocol designed to let AI applications connect to external tools, data sources, and services in a unified way.

[Official Introduction](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)

Put simply, **through MCP**, AI applications such as Claude and ChatGPT can:
1. Directly access data resources (e.g., local files, databases)
2. Use tools (e.g., search engines, calculators) and workflows (e.g., specialized prompts)

It is precisely MCP that forms the communication foundation of today's `harness + LLM` agent architecture.

<figure>
  <img src="/images/MCP-function.png" width="3840" height="1500" loading="lazy" alt="MCP capability overview diagram">
  <figcaption>MCP capability overview</figcaption>
</figure>

## Basic MCP Architecture

MCP adopts a classic **Client - Server** architecture consisting of three core components:

1. **MCP Host**: The AI application users interact with directly, responsible for managing models and tools (e.g., Claude, ChatGPT).
2. **MCP Client**: The protocol client inside the Host; typically, one Server corresponds to one Client connection.
3. **MCP Server**: A service program (commonly a `.py` file) that exposes tools, resources, and prompt templates externally.

<figure>
  <img src="/images/MCP-outline.png" width="1138" height="614" loading="lazy" alt="MCP basic architecture diagram">
  <figcaption>MCP basic architecture</figcaption>
</figure>

When working inside tools like Codex or Claude Code, **typical MCP developers** mostly focus on building MCP Servers, reusing existing Host and Client implementations:

[How to Create Your Own MCP Server](./如何创建MCP%20Server.md)

| MCP Component | Examples |
| --- | --- |
| Host | AI applications such as Codex, Claude Desktop, and VS Code |
| Client | Built-in MCP client inside the Host |
| Server | Third-party service providers or individual developers |

However, if you are building a **brand-new web agent application**, you generally need to build the Host and integrate the Client yourself.
Take the GoalForge application as an example:

- Build your own Host application: frontend UI, user interactions, agent task management, etc.
- Integrate an MCP Client SDK: you still generally do not need to write the protocol client from scratch.
- Build custom MCP Servers: expose goal-model analysis and validation tools.

### MCP Server

MCP Servers primarily provide three core capabilities—see the [official server development guide](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server) for details:

1. **[Resources](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts#resources)**: File-like data that can be read by clients (such as API responses or file contents), providing readable context and interfaces to the AI Client (e.g., project docs, configuration files).
2. **[Tools](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts#tools)**: Functions that can be called by the LLM (with user approval), providing invocable capabilities to the AI Client (e.g., database query interfaces).
3. **[Prompts](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts#prompts)**: Pre-written templates that help users accomplish specific tasks, offering preset task instructions (e.g., assisting with code reviews).

## How MCP, Skills, and Agents Connect

Simply put, a Skill is a capability an agent can invoke internally, while the agent relies on MCP to access external information and capabilities.

| Concept | Core Responsibility | Question Answered |
| --- | --- | --- |
| Agent | Understand tasks, reason, and make decisions | What should be done? |
| Skill | Provide domain knowledge and execution specifications | How should it be done? |
| MCP | Connect to external capabilities in a standardized way | How are tools invoked and data fetched? |
| Workflow | Orchestrate execution order and state | How do tasks connect together? |

```mermaid
flowchart TD
    U["User submits modeling request"] --> A["GoalForge Agent"]
    A --> S["Goal Modeling Skill"]
    S --> A
    A --> W["Workflow"]
    W --> M["MCP Client"]
    M --> T1["Goal Validation MCP Server"]
    M --> T2["Knowledge Base MCP Server"]
    M --> T3["GitHub MCP Server"]
    T1 --> M
    T2 --> M
    T3 --> M
    M --> W
    W --> A
    A --> R["Final Goal Model"]
```

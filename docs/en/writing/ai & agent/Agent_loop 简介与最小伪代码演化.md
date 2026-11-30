---
layout: article
title: Agent Loop Overview and Minimal Pseudocode Evolution
description: How an agent evolves from a minimal while-loop to include context engineering, internal and external tools, extensible collaboration, governance, and safety
date: '2026-10-21'
category: Study Notes
tags: [Markdown, Study notes, Agent, ReAct]
sample: false
draft: false
---

## Introduction

The core architecture of how an **Agent Loop** operates is shown below:

$$Goal ➡ LLM ➡ Action ➡ Environment ➡ Observation ➡ Update\ Context ➡ (Next\ turn)LLM$$

### ReAct

**ReAct** is a classic Agent Loop paradigm:

```text
Reason
 ↓
Action
 ↓
Observation
 ↓
Reason
```

Its core idea is to alternate between **Reasoning** and **Acting**, using the **Observation** produced by each action to ground the next round of reasoning.

## The Minimal `while` Loop

The simplest mode of operation without a harness—similar to calling an LLM directly:

```python
# Simplest loop, without a harness
function agent_loop(goal):
	context = [goal] # Capture the task itself
	while True:
		text = LLM(context)
		context += message("assistant", text) # Append reply to history (not yet structured context)
		if looks_done(text):
			return text # Work finished, return final result
```

An agent is fundamentally a `while` loop: it continuously feeds updated context to the LLM, receives the action for the current step, and proceeds to the next iteration until the task terminates.

## Adding Tools

Integrating external tools enables the agent not only to manipulate text based on context, but also to invoke external capabilities to process information:

```python
function agent_loop(goal):
	context = [goal] # Initialize context
	tools = register_builtin_tools() # Register built-in or MCP-connected tools
	while True:
		# text = LLM(context)
		text, action = LLM(context, tools) # Produces both text response and tool action
		context += message("assistant", [text, action]) # Append response to context
		if action.type == "done":
			return text # Work finished, return final result
		if action.type == "call_tool":
			result = run_tool(tools[action.tool], action) # Execute the specific tool call
			context += message("user", result)
```

Now the LLM can both return text and execute concrete tool calls—which is directly connected to [MCP](./MCP%20协议.md).

## Adding Context Engineering

CE (Context Engineering) marks the point where the model truly begins operating alongside a structured harness:

```python
function build_agent(project):
    system_prompt = vendor_system_prompt()  # Core of a production harness; key differentiator across vendors
    rules = load_rule_files("CLAUDE.md", "AGENTS.md") # [Rule files] Declarative constraints auto-loaded at startup

    tools     = register_builtin_tools() # Callable external tools
    memory    = open_memory()            # Read/write interface for cross-session long-term memory
    retriever = open_retriever()         # [^2] [RAG / Select] Fetch external knowledge into context on demand

    return Harness(system_prompt, rules, tools, memory, retriever)

# Initial agent assembly before the LLM starts working

function agent_loop(goal, H):
	context = goal # Start with the task goal
	context += H.system_prompt # Add vendor-defined system prompt
	context += H.rules # Add preset rules from CLAUDE.md / AGENTS.md
	context += H.memory.read(goal) # Add goal-relevant content from past sessions
	context += H.retriever.retrieve(goal) # Retrieve relevant materials from knowledge base

	# Initialize execution state for this run
	done = False
	ans = None
	steps = 0

	# Begin execution loop
	while not done and steps < Limited_steps:
		steps += 1

		# [^1] Entropy management (CE-compress): compact context when input length grows too large
		if token_count(context) > Limit:
			context = compact(context)

		menu = H.tools.list() # List available tools

		text, action = LLM(context, menu) # LLM decides the next instruction
		context += message("assistant", [text, action])

		if action.type == "done":
			done = True
			ans = text
			continue

		if action.type == "call_tool":
			result = run_tool(H.tools[action.tool], action.args)
			context += message("user", result)

		elif action.type == "take_note":
			H.memory.write(action.note) # Harness updates persistent memory automatically

	# Consolidate memory after exiting the loop: turn scattered notes into long-term memory
	H.memory.consolidate(context)
	return ans
```

From this stage onward, the shape of a production-grade harness emerges clearly: **vendor-tuned prompts**, **context memory**, **external tools**, and **searchable knowledge bases** all become indispensable components of a mature harness.

## Governance and Safety

Governance and safety are arguably the most critical requirements for deploying an agent in real-world production—ensuring human control when systemic risks arise, while keeping the entire execution observable, traceable, and recoverable.

### Current Security Risks

From the [OWASP Top 10 for Agentic Applications (Dec 2025)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/), several key risks stand out:

| Risk | Concrete Manifestation |
| --- | --- |
| Goal Hijacking | Malicious input alters the Agent's original objective |
| Tool Misuse | Legitimate tools are used to execute dangerous operations |
| Privilege Abuse | Excessive permissions are exploited to access sensitive resources |
| Memory Poisoning | False or malicious data is injected into long-term memory |
| Cascading Failures | Errors propagate and amplify across multi-Agent collaboration |

### Pseudocode Implementation

In a straightforward implementation, we should consider the following questions:
- What *can* the agent do — permission and action boundaries (`guardrail`, `hooks`) (Governance)
- What *should* the agent do — objective constraints and behavioral isolation (`sandbox`) (Safety)
- Where is human oversight enforced?
- How do we monitor, trace, and recover when risks occur?

```python
function build_agent(project): # One-time harness setup before the agent begins work
	system_prompt = vendor_system_prompt()
	rules = load_rule_files("CLAUDE.md", "AGENTS.md")
	tools = register_builtin_tools()
	hooks = register_hooks() # [^3] Scripts bound to lifecycle events
	guardrail = register_guardrails() # [^4] Permission gate / policy check for risky actions: key production harness layer
	sandbox = create_sandbox(limits) # [^5] Architectural constraints: isolation and resource caps for all execution
	tracer = open_trace() # [^6] Tracer for observing and replaying every step
	memory = open_memory()
	retriever = open_retriever()

	return Harness(system_prompt, rules, tools, hooks, guardrail, sandbox, tracer, memory, retriever)

function agent_loop(goal, H):
	context = goal
	context += H.system_prompt
	context += H.rules
	context += H.memory.read(goal)
	context += H.retriever.retrieve(goal)

	# Initial state
	done = False
	ans = None
	steps = 0

	while not done and steps < MAX_limits:
		steps += 1

		if token_count(context) > Limit:
			context = compact(context)  # CE-compress

		menu = H.tools.list() # Available tools

		text, action = LLM(context, menu)
		context += message("assistant", [text, action]) # Ensures the LLM remembers what it said across turns

		H.tracer.record(text, action) # Record this turn's response and action

		if action.type == "done":
			done = True
			ans = text
			continue

		if not H.guardrail.allow(action): # Intercept dangerous actions first; can route to human approval
			context += message("user", "Action blocked by policy")
			continue

		verdict = run_hooks(H.hooks, "PreToolUse", action) # Triggered before execution; PreToolUse can also block
		if verdict == "deny":
			context += message("user", "Blocked by hook") # Guardrails and Hooks act as two patterns on the same gate
			continue

		if action.type == "call_tool":
			result = H.sandbox.run(H.tools[action.tool], action.args) # Built-in tools execute inside the sandbox
			context += message("user", result) # Return tool output to context
		elif action.type == "take_note":
			H.memory.write(action.note)

		run_hooks(H.hooks, "PostToolUse", action) # [Hooks] Triggered after execution

	# Wrap-up work: runs once after the task ends
	run_hooks(H.hooks, "SessionEnd", None) # [Hooks] Session-end event: registered at setup, triggered at the end
	H.memory.consolidate(context)
	H.tracer.flush() # Persist the full trace
	return ans
```

- **Guardrail** intercepts disallowed or dangerous actions up front, escalating to human review when necessary.
- **Hooks** automatically check whether actions are appropriate across three lifecycle points (`PreToolUse`, `PostToolUse`, `SessionEnd`).
- **Tracer** maintains a complete, auditable log of the event stream.

Together, these three components form the foundation of agent governance and safety.

## Extensibility and Collaboration

Extensibility primarily revolves around three mechanisms:
1. Using **Skills** to enrich how the agent handles specialized tasks
2. Using **MCP + external Tools** to enable collaboration between the agent and external applications
3. Using **multi-agent and subagent** patterns to strengthen multi-scenario agent collaboration

```python
function build_agent(project):

    system_prompt = vendor_system_prompt()
    rules     = load_rule_files("CLAUDE.md", "AGENTS.md")
    skills    = register_skills()        # Register available skills for the project without loading full files yet
    tools     = register_builtin_tools()
    mcp       = connect_mcp_servers()    # Connect external tools via a unified protocol (N+M) without per-tool glue code
    hooks     = register_hooks()
    guardrail = register_guardrail()
    sandbox   = create_sandbox(limits)
    tracer    = open_trace()
    memory    = open_memory()
    retriever = open_retriever()
    return Harness(system_prompt, rules, skills, tools, mcp, hooks, guardrail, sandbox, tracer, memory, retriever)

function agent_loop(goal, H, depth=0):  # H = assembled harness; depth prevents unbounded subagent recursion

    context  = H.system_prompt
    context += H.rules
    context += H.memory.read(goal)
    context += H.retriever.retrieve(goal)
    context += goal

    # Note: Beyond startup pre-retrieval, the menu also includes search / read_file / memory tools,
    # allowing the model to fetch data just-in-time during the loop instead of stuffing everything up front.
    done   = False
    answer = None
    steps  = 0

    while not done and steps < MAX_STEPS:
        steps += 1
        if token_count(context) > LIMIT:
            context = compact(context)

        # Present the "available capabilities menu" to the model: built-in tools + MCP tools + Skill summaries
        menu = H.tools.list() + H.mcp.list_tools() + H.skills.list_descriptions()

        text, action = LLM(context, menu)
        context += message("assistant", [text, action])
        H.tracer.record(text, action)

        if action.type == "done":
            done   = True
            answer = text
            continue

        if not H.guardrail.allow(action):
            context += message("user", "Action blocked by policy"); continue   # Pause here for HITL approval on high-risk actions

        verdict = run_hooks(H.hooks, "PreToolUse", action)
        if verdict == "deny":
            context += message("user", "Blocked by Hook"); continue

        if action.type == "use_skill":
            instructions = H.skills.load(action.name)  # Load full SKILL.md only when matched
            context += message("user", instructions)   # Inject SKILL.md instructions as a user message (reads instructions; scripts run via call_tool)

        elif action.type == "call_tool":               # Dispatch by tool origin
            if action.tool in H.mcp:
                result = H.mcp.call(action.tool, action.args)
            else:
                result = H.sandbox.run(H.tools[action.tool], action.args)
            context += message("user", result)

        elif action.type == "spawn_subagent":          # Enter multi-agent collaboration by spawning a subagent
            if depth >= MAX_DEPTH:
                context += message("user", "Subagent nesting depth limit reached; dispatch denied"); continue
            child_H  = H.restrict(action.scope)        # Subagents usually get a restricted harness: tailored prompt / tool subset / smaller model
            summary  = agent_loop(action.subtask, child_H, depth + 1)  # Recurse in an isolated context (or fan out in parallel)
            context += message("user", summary)

        elif action.type == "take_note":
            H.memory.write(action.note)

        run_hooks(H.hooks, "PostToolUse", action)

    run_hooks(H.hooks, "SessionEnd", None)
    H.memory.consolidate(context)
    H.tracer.flush()
    return answer
```

Skills and MCP servers are registered with the Harness up front, and then selectively loaded or invoked when the loop selects an action.

And what about the **feedback loop** that closes the cycle?

## Feedback Loop

A feedback loop is also essential for reliable agent iteration. Take tool execution as an example: in the ideal case the task succeeds smoothly, but once a **tool call fails**, how should the LLM update its next step based on the error signal?

Here is an example incorporating tool-call exception handling and verification sensors:

```python
function agent_loop(goal, H, depth = 0):
...
	elif action.type == "call_tool":
		try:
			if action.tool in H.mcp:
				result = H.mcp.call(action.tool, action.args)
			else:
				result = H.sandbox.run(H.tools[action.tool], action.args)
		except ToolError as e:
			result = "Tool call failed: " + e.message
		context += message("user", result) # Feed tool success or failure back into context
...

...
	if action.changed_code:
		report = run_sensors(tests, lint, types, CI) # Tell the agent whether its change broke anything: tests / lint / types / CI
		context += message("user", report) # Feed verification failures back as a user message so the agent can self-correct
...
```

## Footnotes

[^1]: The context window inflates across turns and gets diluted by irrelevant content (context rot). Entropy management compacts or prunes the context as the window fills, preserving high-signal tokens. This corresponds to **Compress** among the four pillars of Context Engineering—proactive engineering work rather than passively waiting for the window to overflow.

[^2]: Retrieval-Augmented Generation retrieves external knowledge relevant to the current task into the context, giving the model factual anchors. It corresponds to **Select** in Context Engineering: rather than dumping everything in, retrieve *just the right information needed for this step*. Retrieval happens at two timings: upfront pre-retrieval at startup (as shown in the code), and the more modern *just-in-time* pattern where the model uses search/read tools inside the loop on demand (e.g., Claude Code using `glob`/`grep`); in practice both are often combined.

[^3]: Scripts bound to lifecycle events (`PreToolUse`, `PostToolUse`, session start/end). They let checks happen *automatically* without prompting—just like Git hooks, but for Agents. They do more than observe: a `PreToolUse` hook can return `deny` to block a tool call outright, so Hooks and Guardrails are often two usages of the same gate (one *blocks*, one *triggers*). **Permission checks, format linting, and secret scanning** are commonly implemented with Hooks.

[^4]: Evaluates policy *before* an action executes to intercept dangerous operations. High-risk actions (dropping databases, transferring funds, publishing externally) pause here for human approval (Human-in-the-Loop). Like Hooks, it is another pattern on the same enforcement mechanism: Guardrails focus on *blocking*, while Hooks focus on *triggering*.

[^5]: Enforces isolation boundaries and resource caps (CPU, memory, timeouts, filesystem scope) on every agent execution. Sandboxing is the hardest form of *architectural constraint*: type systems, directory boundaries, and container isolation structurally restrict the agent's action space and contain risk.

[^6]: Records every decision and action of the agent for post-hoc replay, auditing, and debugging. Notice its dual cadence: `record` runs on every turn inside the loop, capturing paired *decision + observation* trajectories (otherwise you only see decisions without knowing what actually happened); `flush` persists at session end. Real production systems also flush incrementally inside the loop so a mid-run crash doesn't lose the entire decision trail. Additionally, production harnesses often snapshot file state at each step (e.g., `git write-tree`) so a failed tool call can roll back and protect the repository—a *state snapshot / checkpoint* mechanism complementary to decision traces, found in tools like OpenCode and Claude Code.

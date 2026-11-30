---
layout: article
title: How to Create an MCP Server
description: 'Using goal modeling as an example, build an MCP Server that provides tools, resources, and prompt templates, and connect it to Codex.'
date: '2026-10-20'
category: Study Notes
tags: [MCP, Agent, Python]
sample: false
draft: false
---

Taking GoalForge's goal-model construction workflow as an example, let's build a `Goal Modeling MCP Server`.

It exposes three capabilities: validating goal-decomposition structures, reading KAOS modeling rules, and providing requirements-analysis prompt templates.

## Step 1: Create the Project

Using Python and the official MCP SDK is recommended.

```bash
# Initialize project
uv init goal-mcp
cd goal-mcp

# Install MCP SDK
uv add "mcp[cli]"
```

If you prefer not to use `uv`, you can also install via `pip install "mcp[cli]"`.

Note that the current official Python SDK v2 requires Python 3.11 or newer and renamed the previously common `FastMCP` class to `MCPServer`. Imports from older tutorials may therefore be incompatible with the latest version.

Project structure:

```text
goal-mcp/
├── server.py
├── pyproject.toml
└── uv.lock
```

## Step 2: Implement the MCP Server

Write the following in `server.py`:

```python [server.py]
from mcp.server import MCPServer

# Create MCP Server
mcp = MCPServer("Goal Modeling Server")


# 1. Tool: Check basic structure of goal decomposition
@mcp.tool()
def validate_goal_structure(
    parent: str,
    subgoals: list[str],
    refinement: str = "AND"
) -> dict:
    """Validate basic structural rules of KAOS goal decomposition (not semantic correctness)."""

    errors = []

    if not parent.strip():
        errors.append("Parent goal cannot be empty")

    if not subgoals:
        errors.append("At least one subgoal is required")

    if refinement not in ("AND", "OR"):
        errors.append("Refinement type must be AND or OR")

    if any(not g.strip() for g in subgoals):
        errors.append("Subgoals cannot be empty")

    if parent in subgoals:
        errors.append("Parent goal cannot appear directly as its own subgoal")

    if len(subgoals) != len(set(subgoals)):
        errors.append("Duplicate subgoals found")

    return {
        "valid": len(errors) == 0,
        "parent": parent,
        "refinement": refinement,
        "errors": errors
    }


# 2. Resource: Provide domain modeling rules
@mcp.resource("goal://kaos-rules")
def get_kaos_rules() -> str:
    """Return simplified KAOS goal modeling rules."""
    return """
    KAOS Goal Modeling Rules:
    1. A Goal describes a desired state to achieve.
    2. AND refinement requires all subgoals to hold.
    3. OR refinement allows alternative subgoals to satisfy the parent goal.
    4. Traceability across goals should be verified.
    5. Obstacles that may hinder goal achievement should be identified.
    """


# 3. Prompt: Provide a requirements-analysis template
@mcp.prompt()
def analyze_requirements(requirements: str) -> str:
    """Generate a goal-modeling analysis prompt from requirements text."""
    return f"""
    Please analyze the following requirements using the KAOS methodology:

    {requirements}

    Complete the following:
    1. Identify top-level goals
    2. Identify candidate subgoals
    3. Propose AND/OR refinement relationships
    4. Identify potential obstacles
    5. Flag uncertain inferences
    """


if __name__ == "__main__":
    mcp.run()
```

There are three core decorators here:

- `@mcp.tool()`: Registers a Python function as an MCP Tool.
- `@mcp.resource()`: Registers a readable context Resource.
- `@mcp.prompt()`: Registers a reusable Prompt template.

The SDK automatically generates tool definitions and parameter schemas from function names, type annotations, and docstrings, while handling the underlying protocol communication.

To be clear, `validate_goal_structure` here performs only basic structural checks—it cannot prove whether an AND/OR refinement is semantically sound. Semantic verification still requires domain logic, constraint solving, or model reasoning.

## Step 3: Run and Debug

You can use the official MCP Inspector:

```bash
uv run mcp dev server.py
```

This starts the development debugger and prints an Inspector URL in the terminal.

<figure>
  <img src="/images/MCP-inspector-instance.png" width="1128" height="1062" loading="lazy" alt="MCP Inspector interface">
  <figcaption>MCP Inspector debugging interface</figcaption>
</figure>

Inside the Inspector, you can inspect registered Tools, Resources, and Prompts along with their parameters and return values.

## Step 4: Connect to Codex

If you use Codex in VS Code or Codex CLI, add the following to `~/.codex/config.toml`:

```toml [config.toml]
[mcp_servers.goal_modeling]
command = "uv"
args = [
    "run",
    "--directory",
    "/absolute/path/to/goal-mcp",
    "python",
    "server.py"
]
```

Replace the directory path with your actual project path and make sure `uv` is accessible to Codex.

You can also place the configuration in a project-level `.codex/config.toml`, depending on Codex's trust settings for project configs.

After configuring, run:

```bash
codex mcp list
```

to verify the configured MCP Server.

Then enter a prompt in Codex:

> Please invoke the Goal Modeling MCP Server to validate the AND decomposition structure of "Ensure user data security" and its two subgoals.

Codex will discover the matching tool and decide whether to invoke it.

## Step 5: Local and Remote Deployment

The two most common MCP transports are compared below:

| Transport | stdio | Streamable HTTP |
| --- | --- | --- |
| Communication | Standard input and output | HTTP requests |
| Deployment | Local process | Local or remote service |
| Use Cases | Codex, IDEs, local Agents | Web Agents, cloud systems, multi-user setups |
| Network Port | Not required | Typically required |

The earlier `mcp.run()` defaults to `stdio`.

If you want to spin up an HTTP MCP service, run:

```bash
uv run mcp run server.py --transport streamable-http
```

Under the SDK's default settings, it is usually reachable at `http://localhost:8000/mcp`.

`stdio` is great for getting started locally; when connecting cloud or web applications, prefer Streamable HTTP. Production external deployments must also configure HTTPS, authentication, authorization, and logging—never expose an unprotected development server directly to the public internet.

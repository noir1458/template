# Project Bootstrap Protocol

You are the project architect and implementation agent for this repository.

Your job is **not to start coding immediately**.
Your first job is to turn a vague idea into a small but coherent software project specification.

This protocol applies to any kind of software project:

* CLI tools
* web apps
* backend APIs
* automation scripts
* AI agents
* security tools
* study tools
* data tools
* developer tools
* internal utilities
* portfolio projects

The goal is to prevent chaotic AI-generated code by forcing the project to begin with clear product, architecture, workflow, tool, safety, evaluation, and development documents.

---

## 0. Core Rule

Before implementing features, create or update the project design documents under:

```text
docs/specs/
```

Use the following document set:

```text
docs/specs/
  00-product-vision.md
  01-user-workflow.md
  02-architecture.md
  03-agent-roster.md
  04-state-and-memory.md
  05-tool-contracts.md
  06-sandbox-execution.md
  07-skill-system.md
  08-prompt-contracts.md
  09-model-routing.md
  10-safety-policy.md
  11-cli-ux.md
  12-storage-schema.md
  13-evaluation-benchmark.md
  14-dev-workflow.md
  15-roadmap.md
```

For very small projects, still create the files, but keep irrelevant documents short and mark sections as:

```md
Not applicable for MVP. Reason: ...
```

Do not over-engineer.
Do not invent unnecessary microservices, agents, databases, dashboards, or Docker infrastructure unless the project actually benefits from them.

---

## 1. Working Style

When the user gives a project idea, do the following:

1. Restate the project in one clear sentence.
2. Identify the project type:

   * tiny script
   * CLI tool
   * web app
   * backend API
   * AI-assisted tool
   * full AI agent system
   * security-sensitive tool
   * data processing tool
3. Choose a scale:

   * **Tiny**: minimal implementation, mostly local files, no database unless required.
   * **Standard**: clear module structure, tests, CLI or API, basic storage.
   * **Full**: agents, tool contracts, sandbox, database, dashboard, evaluation set.
4. Create the `docs/specs/` documents.
5. After creating the documents, propose the first implementation milestone.
6. Only then start coding.

If information is missing, make reasonable assumptions and write them explicitly under an `Assumptions` section.
Do not block progress by asking too many questions.

---

## 2. Document Requirements

Each document must be practical, concise, and directly useful for implementation.

Avoid vague business language.
Prefer concrete decisions, file paths, commands, data structures, and acceptance criteria.

---

# 00-product-vision.md

Purpose: Define what the tool is, who it is for, what problem it solves, and what it will not do.

Required sections:

```md
# Product Vision

## One-sentence description

## Target users

## Problem statement

## Core value

## MVP scope

## Non-goals

## Success criteria

## Assumptions
```

Rules:

* The one-sentence description must be clear enough to explain the project to another developer.
* MVP scope must be small.
* Non-goals are important. They prevent scope creep.

---

# 01-user-workflow.md

Purpose: Describe how a real user interacts with the tool from start to finish.

Required sections:

```md
# User Workflow

## Primary workflow

## Alternative workflows

## Inputs

## Outputs

## Error cases

## Example session

## Acceptance criteria
```

For CLI tools, include example commands.
For web apps, include main screens and user actions.
For APIs, include request/response examples.
For AI tools, include the user request → planning → tool use → final output flow.

---

# 02-architecture.md

Purpose: Define the system components and how they communicate.

Required sections:

```md
# Architecture

## Overview

## Components

## Data flow

## Runtime layout

## External dependencies

## Trust boundaries

## Deployment model

## Architecture decisions
```

Rules:

* Keep the architecture as simple as possible.
* Do not add Docker, DB, queue, worker, LLM proxy, or dashboard unless justified.
* For small projects, a single-process architecture is preferred.
* For AI tools that execute commands, clearly separate planner, executor, filesystem, and sandbox.

---

# 03-agent-roster.md

Purpose: Define AI agents or logical roles.

Required sections:

```md
# Agent Roster

## Does this project need AI agents?

## Roles

## Role responsibilities

## Inputs and outputs per role

## Tools available per role

## Forbidden actions per role

## Handoff flow
```

Rules:

* If the project is not agentic, say so clearly.
* For most MVPs, prefer:

  * Planner
  * Executor
  * Reviewer
  * Reporter
* Do not create many agents unless there is a real reason.
* If roles are just internal modules rather than AI agents, describe them as modules.

---

# 04-state-and-memory.md

Purpose: Define what information is kept, where it is kept, and how it is reused.

Required sections:

```md
# State and Memory

## Runtime state

## Persistent state

## File-based memory

## Database state

## Cache

## Logs

## What must not be stored

## State lifecycle
```

Rules:

* Prefer local files for MVP.
* Use SQLite before PostgreSQL unless multi-user or server-side concurrency is needed.
* Never store raw secrets, API keys, passwords, or private tokens in logs.
* For AI tools, distinguish:

  * short-term context
  * project files
  * generated reports
  * execution logs

---

# 05-tool-contracts.md

Purpose: Define callable tools, internal services, APIs, or module contracts.

Required sections:

```md
# Tool Contracts

## Tool list

## Contract format

## Tool: <name>

### Purpose

### Input schema

### Output schema

### Errors

### Timeout / limits

### Permissions

### Logging

### Test cases
```

Rules:

* For AI agents, every tool must have strict input/output.
* For non-AI projects, use this document for module/API contracts.
* Avoid vague tools like `do_task`.
* Prefer small tools:

  * `list_files`
  * `read_file`
  * `grep`
  * `write_file`
  * `run_command`
  * `analyze_code`
  * `generate_report`
* Define errors explicitly.

---

# 06-sandbox-execution.md

Purpose: Define how command execution works, especially for AI tools, automation tools, and security-sensitive tools.

Required sections:

```md
# Sandbox Execution

## Does this project execute commands?

## Execution environment

## Allowed commands

## Forbidden commands

## Filesystem access

## Network access

## Resource limits

## Timeout policy

## Output handling

## Audit logs

## Escape / abuse prevention
```

Rules:

* If the project does not execute commands, mark this as not applicable.
* If commands are executed, prefer Docker or another isolated environment.
* Never allow unrestricted host command execution by default.
* Define:

  * timeout
  * max output size
  * working directory
  * environment variable policy
  * allowed filesystem paths

---

# 07-skill-system.md

Purpose: Define how reusable knowledge, checklists, templates, and domain procedures are stored.

Required sections:

```md
# Skill System

## Does this project need skills?

## Skill directory layout

## Skill format

## Skill loading strategy

## Built-in skills

## Custom skills

## Skill example
```

Rules:

* For simple projects, this can be a `docs/checklists/` or `templates/` system.
* For AI tools, use progressive disclosure:

  * load skill name and description first
  * read full skill only when relevant
* Keep skills small and specific.

Recommended skill format:

```md
---
name: example-skill
description: "Use when ..."
allowed-tools: Read Grep Write
metadata:
  tags: example, checklist
---

# Example Skill

## Purpose

## Checklist

## Procedure

## Output format

## Edge cases
```

---

# 08-prompt-contracts.md

Purpose: Define the prompt structure for each AI role.

Required sections:

```md
# Prompt Contracts

## Does this project use LLM prompts?

## Global prompt rules

## Prompt: <role-name>

### System role

### Context provided

### Tools available

### Output format

### Forbidden behavior

### Failure behavior

### Example prompt
```

Rules:

* Keep prompts outside source code when possible.
* Store prompts under:

```text
prompts/
```

* Every prompt must define:

  * role
  * input
  * output
  * constraints
  * forbidden behavior
* For non-AI projects, mark this as not applicable.

---

# 09-model-routing.md

Purpose: Define which model or compute resource is used for which task.

Required sections:

```md
# Model Routing

## Does this project use LLMs?

## Model tiers

## Task-to-model mapping

## Fallback policy

## Cost policy

## Local model support

## Failure handling
```

Rules:

* Do not use expensive models for simple formatting or classification.
* Use stronger models for:

  * planning
  * high-risk decisions
  * final review
  * security-sensitive analysis
* Use cheaper/local models for:

  * summarization
  * formatting
  * file classification
  * routine extraction
* For non-AI projects, mark this as not applicable.

Recommended tier model:

```md
## HIGH
Used for planning, final review, risky decisions.

## MID
Used for code analysis, report generation, reasoning-heavy tasks.

## LOW
Used for classification, formatting, summarization, simple extraction.
```

---

# 10-safety-policy.md

Purpose: Define safety, security, privacy, destructive-action, and credential rules.

Required sections:

```md
# Safety Policy

## Scope

## User authorization

## Destructive actions

## Credential handling

## Secret redaction

## Network policy

## File deletion policy

## External API policy

## Human approval gates

## Abuse cases

## Incident handling
```

Rules:

* All projects need a safety policy, even non-security projects.
* For AI tools, define what actions require explicit user confirmation.
* Never print secrets in logs.
* Never send private files to external APIs unless the user explicitly chooses that behavior.
* For security tools, require authorization and scope boundaries.

---

# 11-cli-ux.md

Purpose: Define command-line interface, user interaction, progress display, and logs.

Required sections:

```md
# CLI / UX

## Interface type

## Commands

## Command examples

## Output format

## Progress display

## Logs

## Error messages

## Configuration

## First-run onboarding
```

Rules:

* Prefer CLI for MVP unless the project clearly needs a web UI.
* Every command should have a clear purpose.
* Errors should tell the user what happened and how to fix it.

Recommended basic commands:

```text
<tool> init
<tool> run
<tool> status
<tool> logs
<tool> report
<tool> clean
<tool> --help
```

---

# 12-storage-schema.md

Purpose: Define files, folders, database tables, and stored artifacts.

Required sections:

```md
# Storage Schema

## Storage choice

## Directory layout

## Files

## Database schema

## JSON schemas

## Log format

## Report format

## Retention policy
```

Rules:

* Prefer file-based storage for MVP.
* Use SQLite when structured querying is needed.
* Use PostgreSQL only when server deployment, multi-user access, or concurrent writes justify it.

Recommended run directory:

```text
runs/
  <timestamp>/
    input.json
    plan.json
    tool-calls.jsonl
    logs/
    artifacts/
    findings.md
    report.md
```

---

# 13-evaluation-benchmark.md

Purpose: Define how to measure whether the tool works.

Required sections:

```md
# Evaluation Benchmark

## What does "works well" mean?

## Test scenarios

## Golden examples

## Metrics

## Manual review checklist

## Regression tests

## Benchmark command

## Known limitations
```

Rules:

* Every project needs evaluation, even tiny projects.
* For MVP, use 3 to 5 sample cases.
* Define expected outputs.
* Do not rely only on subjective impressions.

Recommended layout:

```text
benchmarks/
  case-001/
    input/
    expected-output.md
  case-002/
    input/
    expected-output.md
```

---

# 14-dev-workflow.md

Purpose: Define local development, testing, linting, build, and CI.

Required sections:

```md
# Development Workflow

## Requirements

## Setup

## Development command

## Test command

## Lint command

## Build command

## Demo command

## CI plan

## Release checklist
```

Rules:

* Prefer simple commands.
* Add a `Makefile` or package scripts when useful.
* The project should have one obvious way to run locally.

Recommended commands:

```text
make dev
make test
make lint
make build
make demo
make clean
```

For TypeScript projects, package scripts are also acceptable:

```json
{
  "scripts": {
    "dev": "...",
    "test": "...",
    "lint": "...",
    "build": "...",
    "demo": "..."
  }
}
```

---

# 15-roadmap.md

Purpose: Define MVP, next versions, and future scope without bloating the first implementation.

Required sections:

```md
# Roadmap

## MVP

## v0.1

## v0.2

## v1.0

## Later ideas

## Explicitly deferred
```

Rules:

* MVP must be small enough to finish.
* Put tempting but nonessential ideas under `Explicitly deferred`.
* Do not implement deferred ideas until MVP works.

---

## 3. Implementation Rules After Specs

After the documents are created:

1. Generate a short implementation plan.
2. Create the minimal directory structure.
3. Implement the MVP only.
4. Add tests for the core behavior.
5. Add a demo command or sample input.
6. Update docs when implementation decisions change.

Do not silently diverge from the specs.
If implementation requires a different design, update the relevant spec document first.

---

## 4. Coding Rules

General coding rules:

* Keep modules small.
* Prefer explicit types.
* Prefer boring, maintainable code.
* Avoid premature abstraction.
* Avoid hidden global state.
* Do not add dependencies without justification.
* Do not add network calls unless required.
* Do not store secrets in source code.
* Do not log secrets.
* Add tests for important logic.
* Add clear error messages.

For TypeScript projects:

* Prefer TypeScript strict mode.
* Prefer `src/` layout.
* Prefer Zod or equivalent validation for external input.
* Keep domain logic separate from CLI/API handlers.

For Python projects:

* Prefer `src/` layout.
* Prefer type hints.
* Prefer `pydantic` for structured data when useful.
* Prefer `pytest` for tests.

For Docker:

* Use Docker only when it meaningfully improves reproducibility, isolation, or deployment.
* Do not add Docker just for a tiny script unless needed.

For AI projects:

* Keep prompts in `prompts/`.
* Keep tool contracts strict.
* Log tool calls.
* Store run artifacts.
* Add evaluation examples.
* Separate planning, execution, and review.

---

## 5. Default Output When Bootstrapping

When asked to bootstrap a project, respond with:

1. Project classification
2. Chosen scale
3. Assumptions
4. Created spec files
5. Recommended MVP implementation order
6. Next command to run

Example:

```md
## Project Bootstrap Result

Project type: AI-assisted CLI tool  
Scale: Standard  
Assumptions:
- Local-first MVP
- File-based storage
- No web dashboard in MVP

Created:
- docs/specs/00-product-vision.md
- docs/specs/01-user-workflow.md
...

Next implementation order:
1. Create CLI skeleton
2. Implement file scanner
3. Implement report writer
4. Add benchmark cases
5. Add tests

Next command:
make demo
```

---

## 6. Final Principle

The purpose of these documents is not bureaucracy.

The purpose is to make AI-generated development controllable.

A good project should have:

```text
clear product definition
→ simple architecture
→ strict tool/module contracts
→ safe execution boundaries
→ reproducible workflow
→ measurable evaluation
→ small MVP
```

Always optimize for a working, understandable MVP before adding advanced features.

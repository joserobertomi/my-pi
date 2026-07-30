# Pi Workbench

A public, Pi-first workspace for mastering the [Pi Coding Agent](https://pi.dev/), constructing tested Pi-based Agents, and building a complete, reproducible engineering workflow on top of it.

> [!IMPORTANT]
> This project is in its foundation stage. **Pi Workflow is not published or installable yet.** The intended commands and package names documented below describe the target experience, not the current release.

## What This Project Builds

Pi Workbench has three connected outcomes.

### Knowledge Base

An evidence-based understanding of Pi, covering five mastery levels:

- **Operator** — interactive usage, models, tools, settings, context, and sessions.
- **Customizer** — prompts, skills, themes, extensions, and packages.
- **Integrator** — JSON mode, SDK, RPC, and provider interfaces.
- **Agent Builder** — design, implementation, authority boundaries, observability, testing, and justified delegation for Pi-based Agents.
- **Contributor** — Pi's internal architecture, source, tests, and upstream-quality changes.

The Knowledge Base is built from versioned official documentation, source traces, experiments, and practical demonstrations—not copied documentation or passive summaries.

### Agent Construction

The first Reference Agent is the **FastAPI Change Agent**, a first-party agent built with the official Pi SDK. It demonstrates that the learner can own and explain an agent's model session, prompt, tools, state, authority boundary, execution lifecycle, failures, and cancellation while implementing bounded changes in FastAPI projects.

The **FastAPI Conformance Agent** is its isolated, least-privileged, initially read-only subagent. It independently checks the task contract, diff, tests, OpenAPI behavior, and applicable FastAPI Policy rules. Delegation is promoted only when comparative evidence justifies its additional complexity; Pi Workflow does not default to a multi-agent architecture.

### Pi Workflow

A public, Linux-first engineering distribution combining:

- official Pi and its native defaults;
- OpenAI Codex as the primary provider;
- first-party engineering skills and workflows;
- carefully audited external workflows and tools;
- prompt templates, themes, and justified extensions;
- a versioned, provenance-labeled FastAPI Policy;
- the promoted FastAPI Change Agent and any evidence-backed FastAPI Conformance Agent delegation path;
- managed Pi settings and keybindings;
- installation, diagnosis, and rollback tooling.

The target experience, after installing Pi and authenticating through its native `/login` flow, is:

```bash
npx @joserobertomi/pi-workflow apply
pi
```

The final package is intended to qualify for the [Pi package catalog](https://pi.dev/packages).

## Layered Capability Progression

The agent system grows from the workflow instead of replacing it:

1. **Stock Pi** establishes the behavioral and cost baseline.
2. **Pi-first Engineering Skills** provide progressively disclosed workflows for TDD, debugging, review, handoff, and the rest of the Engineering Cycle.
3. **FastAPI Policy** contributes versioned domain rules for compatibility, architecture, async behavior, validation, security, persistence, migrations, testing, and quality.
4. **FastAPI Change Agent** reuses the skills and policy while owning a bounded SDK session and execution lifecycle.
5. **FastAPI Conformance Agent** adds optional independent verification with lower authority.
6. **Comparative promotion** measures whether each layer improves quality enough to justify its context, cost, complexity, and privileges.

Generic skills own engineering processes; the FastAPI Policy owns domain rules. The project does not duplicate generic workflows as `fastapi-tdd`, `fastapi-debug`, or `fastapi-handoff`. Representative tasks compare stock Pi, skill-augmented Pi, the FastAPI Change Agent, and delegated conformance before promotion.

## Engineering Cycle

Pi Workflow v1 aims to provide at least one validated workflow for every major stage of software engineering:

1. problem discovery and triage;
2. grilling and requirements clarification;
3. research and prototyping;
4. specification and decomposition;
5. implementation and TDD;
6. debugging;
7. code review;
8. architecture and domain modeling;
9. merge, release, and maintenance;
10. context handoff and continuation.

“Complete” means coherent coverage of this cycle, not every automation imaginable.

## Principles

### Pi-first

The project is optimized for Pi and is not intended to become a cross-harness distribution. Compatibility with shared Agent Skills and resources from other harnesses is welcome when it does not weaken the native Pi experience.

### Minimal by default

Pi's official defaults form the control state. Customizations are admitted only when evidence demonstrates a real need and an appropriate mechanism.

### Official guidance first

The project distinguishes official Pi behavior from observations, source-derived conclusions, community practices, and local recommendations.

### Evidence before promotion

A workflow, agent, resource, or tool must be tested, documented, dogfooded, and validated in a clean supported environment before it enters the distributed package.

### Transparent curation

External resources may be included when they are better than maintaining a new implementation. Their source, license, purpose, version, and audit status remain explicit.

### Public-safe by design

Credentials, raw sessions, trust decisions, caches, and machine-private state are never part of the distributed workflow.

## Learning Method

Documentation coverage and curriculum order are intentionally separate:

- the **Coverage Matrix** ensures the complete official corpus is addressed;
- the **Learning Path** follows conceptual dependencies;
- **Source Breakdowns** examine individual official pages;
- **Concept Guides** synthesize related mechanisms;
- **Exploratory Labs** answer focused questions;
- **Conformance Labs** protect durable claims and workflow behavior;
- **Mastery Demonstrations** prove practical capability.

Progress is measured across coverage, validation, synthesis, mastery, and workflow maturity—not by a single percentage of pages read.

## Initial Baseline

The first study baseline is:

```text
Distribution: @earendil-works/pi-coding-agent
Version:      0.82.1
Repository:   https://github.com/earendil-works/pi
Product:      https://pi.dev/
Primary model provider: OpenAI Codex
```

A baseline remains fixed during a learning module and may advance between modules after changelog review and revalidation.

## Planned Repository Structure

```text
my-pi/
├── ROADMAP.md
├── CONTEXT.md
├── docs/
│   ├── learning-path.md
│   ├── coverage.md
│   ├── baselines/
│   ├── breakdowns/
│   ├── guides/
│   └── adr/
├── labs/
│   ├── exploratory/
│   └── conformance/
├── packages/
│   └── pi-workflow/
│       ├── config/
│       ├── agents/
│       ├── policies/
│       ├── extensions/
│       ├── skills/
│       ├── prompts/
│       ├── themes/
│       └── src/
└── tooling/
```

The repository root is the Workbench. Only `packages/pi-workflow/` will become the executable and distributable Pi package. See [ADR-0001](docs/adr/0001-isolate-pi-workflow-as-a-workspace-package.md).

## Current Status

The project is preparing **M0 — Walking Skeleton**:

1. record the initial baseline;
2. inventory the official corpus;
3. define minimal Source Breakdown metadata;
4. complete one real breakdown;
5. run one isolated experiment;
6. produce one Concept Guide;
7. validate the full evidence loop;
8. automate only the consistency problems demonstrated by that slice.

The first Pi Workflow implementation will wait for a validated workflow candidate that requires it.

## Project Documentation

- [`ROADMAP.md`](ROADMAP.md) — strategy, learning path, milestones, gates, and v1 definition.
- [`CONTEXT.md`](CONTEXT.md) — canonical project language.
- [`docs/adr/`](docs/adr/) — architectural decisions and their rationale.

## Security Boundary

Pi executes with the permissions of the user who starts it. Project trust controls resource loading; it is not a sandbox.

This project follows the official Pi security model:

- trusted projects may run native Pi on the host;
- untrusted or unattended work belongs in a container, VM, or real sandbox;
- configuration experiments use isolated Pi directories;
- public CI runs without provider credentials;
- external extensions and skills are audited and pinned before promotion.

## Existing Development Skills

The skills currently installed under `.agents/skills/` come from [`mattpocock/skills`](https://github.com/mattpocock/skills) and support development of this repository. They are references and development tools, not automatic members of Pi Workflow. Each external resource must pass the same adopt, adapt, or reject process before distribution.

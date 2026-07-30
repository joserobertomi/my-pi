# Pi Workbench Roadmap

## Vision

Build a public, solo-maintained Pi Workbench that serves three outcomes:

1. Develop evidence-based mastery of the Pi Coding Agent published at [pi.dev](https://pi.dev/), from daily operation through contribution-level internals.
2. Demonstrate Agent Construction by progressing from Pi-first Engineering Skills to a versioned FastAPI Policy, then producing the tested, bounded **FastAPI Change Agent** as the Reference Agent and an isolated **FastAPI Conformance Agent** delegation flow with the official Pi SDK.
3. Produce **Pi Workflow**, a public, reproducible, Pi-first engineering distribution optimized for the maintainer's daily work and suitable for installation on a clean supported Linux environment.

The Workbench is the factory: knowledge, experiments, decisions, and candidates. Pi Workflow is the product: a curated engineering kit composed of promoted first-party resources and pinned external dependencies.

## Destination

At the end of the v1 roadmap, a user with the documented prerequisites should be able to:

```bash
npx @joserobertomi/pi-workflow apply
pi
```

The Workflow CLI will plan the change, request confirmation, create a backup, register the complete package composition, and manage the intended Pi settings and keybindings. Authentication remains a separate native Pi action.

The planned distribution will:

- use official Pi rather than fork it;
- use OpenAI Codex as its primary provider;
- cover the complete Engineering Cycle with validated workflows;
- expose automatic skill selection and a small explicit Workflow Router;
- include the promoted FastAPI Change Agent as its Reference Agent and add the FastAPI Conformance Agent only when comparative evidence justifies delegation;
- combine first-party resources with transparent Curated Dependencies;
- preserve provenance, attribution, licenses, and pinned versions;
- ship only promoted resources;
- provide `plan`, `apply`, `doctor`, and `rollback` operations;
- publish independently versioned releases to npm;
- qualify for the Pi package catalog through the `pi-package` keyword;
- declare exactly which Pi baselines and Linux environments were validated.

The expected catalog route after publication is:

```text
https://pi.dev/packages/@joserobertomi/pi-workflow
```

Catalog indexing and the final npm identity must be verified at release time.

## Product Model

### Pi Workbench

The repository as a whole. It owns:

- the Pi Knowledge Base;
- the learning curriculum and Coverage Matrix;
- baseline manifests;
- Exploratory and Conformance Labs;
- Workflow Candidates and their evidence;
- engineering workflow research and curation;
- contributor-level source investigations;
- tooling used to validate and release Pi Workflow.

### Pi Workflow

The installable engineering distribution. It owns:

- promoted first-party skills, prompts, themes, and extensions;
- the FastAPI Change Agent as the Reference Agent and any promoted FastAPI Conformance Agent delegation flow;
- the Workflow Router;
- the intended `settings.json` and `keybindings.json` state;
- a transparent composition of pinned external Pi packages and tools;
- the Workflow CLI;
- compatibility, installation, update, diagnosis, and rollback documentation.

Pi Workflow begins from the Workflow Baseline: stock Pi, OpenAI Codex, official defaults, and no custom resources. Every addition must pass through the Workflow Candidate lifecycle.

## Scope

### Required mastery levels

- **Operator** — operate Pi's interactive workflow, models, tools, sessions, context, and settings.
- **Customizer** — adapt Pi through context files, prompts, skills, themes, extensions, and packages.
- **Integrator** — use JSON mode, the SDK, RPC, and provider-facing interfaces.
- **Agent Builder** — design, implement, constrain, observe, test, and justify Pi-based agents and bounded delegation.
- **Contributor** — navigate, diagnose, test, and change Pi's internal architecture and source.

### Engineering Cycle coverage

Pi Workflow v1 must provide at least one validated path through each area:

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

### Initial platform and provider

- Linux is the first supported platform.
- OpenAI Codex is the only provider required for live Workflow validation.
- Other providers remain part of documentation coverage and architecture study, but do not require credentials or live tests.
- macOS, Windows, and Termux support must not be claimed without clean-environment validation.

## Explicit Non-goals for v1

- Forking or rebranding Pi.
- Provisioning Node.js, Git, terminals, tmux, shells, or Linux packages.
- Claiming support for every Linux distribution.
- Managing `auth.json`, `trust.json`, sessions, caches, or credentials.
- Live-testing every provider supported by Pi.
- Replacing the default system prompt without evidence.
- Shipping a global `AGENTS.md` before a universal need is demonstrated.
- Vendoring the complete Pi documentation or source tree.
- Building a cross-harness distribution. Compatibility with shared Agent Skills and resources from other harnesses is welcome when it does not weaken the Pi-first experience.
- Building a general-purpose multi-agent framework, agent swarm, or autonomous hierarchy. The v1 subagent path exists to teach and validate bounded delegation, not to make delegation the default.
- Calling a prompt, skill, extension, or workflow an agent unless it owns a model session, prompt, tool set, state, and execution lifecycle.
- Shipping personal productivity, team-management, or unrelated SaaS workflows as part of the initial Engineering Cycle.
- Automatically admitting or updating third-party resources.
- Treating reading completion as mastery.

## Guiding Principles

### Official guidance first

Every important claim must identify its provenance:

- **Documented** — stated by version-matched official documentation.
- **Observed** — reproduced in a Lab Environment.
- **Source-derived** — established from version-matched source or tests.
- **Community practice** — observed in the package ecosystem or community workflows.
- **Workbench recommendation** — a local synthesis based on evidence.
- **Open question** — not yet supported strongly enough.

Workbench conventions must never be presented as official Pi rules. Source Divergences remain explicit until explained or resolved.

### Minimal by default

- Preserve Pi defaults unless evidence supports a deviation.
- Learn a native mechanism before replacing it.
- Keep the default system prompt as the baseline.
- Prefer progressive disclosure over permanent context.
- Use the mechanism whose documented role matches the problem.
- Add privileged runtime code only when prompts, skills, or external CLIs cannot satisfy the need.
- Treat Pi's deliberate omissions as defaults, not irreversible prohibitions.

### Active learning

The assistant structures research, questions, and labs; the learner performs essential experiments, explains the result, and demonstrates retention. Delegated documentation production alone cannot satisfy a mastery gate.

### Explicit agent boundaries

- Treat Agent Construction as a design discipline, not as a synonym for prompt authoring.
- Start with one agent and add delegation only when isolation, context specialization, parallelism, or independent verification provides measured value.
- Give every agent a named contract: purpose, inputs, outputs, tools, state, authority, termination conditions, failure behavior, and observability.
- Prefer a skill or prompt when the host Pi session can perform the work without a separately owned lifecycle.
- Prefer an extension when Pi's existing session needs runtime behavior, tools, events, or UI.
- Prefer the SDK when the application must own the agent session, runtime, state, tools, or orchestration.
- Keep subagents isolated, least-privileged, cancellable, and explicit about handoff context.

### Layered capability progression

Agent Construction builds on the Workflow rather than competing with it. Each layer must be useful independently and must provide the control state for evaluating the next layer:

1. **Stock Pi** — official defaults establish the behavioral and cost baseline.
2. **Pi-first Engineering Skills** — first-party, progressively disclosed workflows cover the Engineering Cycle in the native interactive session. They may adopt proven skill-design principles from external work, but their instructions, evidence, interfaces, and maintenance remain first-party.
3. **FastAPI Policy** — a versioned, provenance-labeled rule catalog contributes FastAPI-specific compatibility, architecture, async, validation, security, persistence, migration, testing, and quality guidance without duplicating generic Engineering Skills.
4. **FastAPI Change Agent** — the first Reference Agent uses the official Pi SDK to own a bounded session, prompt, tools, state, authority, and lifecycle while reusing the Engineering Skills and applicable FastAPI Policy profiles.
5. **FastAPI Conformance Agent** — an isolated, least-privileged, initially read-only subagent independently checks the task contract, diff, tests, OpenAPI behavior, and applicable policy rules. It is optional until evidence shows value over review by the FastAPI Change Agent alone.
6. **Comparative promotion** — representative FastAPI tasks compare stock Pi, skill-augmented Pi, the FastAPI Change Agent, and delegated conformance. Quality, false positives, out-of-scope changes, tests, tokens, cost, duration, intervention, and failure recovery determine whether each added layer is promoted.

Generic skills own processes such as TDD, debugging, review, and handoff. The FastAPI Policy owns domain rules. FastAPI-specific skills or agents compose those sources rather than creating duplicate `fastapi-tdd`, `fastapi-debug`, or `fastapi-handoff` implementations.

This is outcome ordering, not a requirement to finish the complete Engineering System before studying agents. Generic Engineering Skill candidates begin in Modules 5–9 and a validated minimum set needed by the FastAPI tasks must exist before Module 11. Module 14 later completes and reconciles the full Engineering Cycle composition.

### Evidence before promotion

A Workflow Candidate must:

- solve a named problem;
- link to the knowledge and evidence that justify it;
- use the simplest suitable Pi mechanism;
- remain public-safe and Linux-compatible;
- document context cost, privileges, dependencies, and limitations;
- pass deterministic validation where applicable;
- survive risk-proportional daily use;
- work in a clean supported environment;
- provide activation, diagnosis, and reversal guidance.

### Transparent curation

First-party ownership is preferred for the identity-defining workflows, but external workflows and tools may be adopted when they are better than a new maintained implementation. Every Curated Dependency must have:

- a named purpose;
- an immutable version or commit;
- source and license provenance;
- a security and maintenance review;
- Pi baseline compatibility evidence;
- applicable Conformance Labs;
- an explicit build-versus-adopt decision.

External updates create new Workflow Candidates. They are never silently absorbed.

## Learning Method

### Coverage is not curriculum order

The Coverage Matrix inventories every page in the Official Corpus. The Learning Path follows conceptual dependencies rather than the documentation site's editorial order.

### Unit of investigation

Use native Pi sessions organized around focused, investigable questions. A question may cross several documentation pages, source files, examples, and labs. Use native session naming, `/tree`, `/fork`, `/clone`, `/new`, and compaction rather than custom study-session machinery.

### Knowledge artifacts

**Source Breakdown** — one baseline-specific examination of an official documentation page. It records key claims, provenance, evidence, divergences, open questions, and consequences for Pi Workflow.

**Concept Guide** — an authoritative synthesis across related Source Breakdowns, source traces, labs, and practical consequences.

Source Breakdowns are not translations or copies of the official documentation.

### Evidence classes

- **Behavioral** — reproducible observed behavior.
- **Structural** — source and test trace.
- **Documentary** — comparison of primary sources when execution is not applicable.
- **Environment-limited** — understood but awaiting a suitable environment.
- **Not applicable** — excluded with an explicit reason.

### Lab classes

- **Exploratory Lab** — a disposable or archivable experiment answering one question.
- **Conformance Lab** — a maintained experiment protecting a durable claim or Pi Workflow behavior.

Labs use isolated Pi configuration and session directories. They must not mutate the maintainer's working Pi environment implicitly.

### Live and deterministic validation

- Public CI is offline and requires no provider credentials.
- Deterministic tests use in-memory services, fixtures, synthetic sessions, and synthetic event streams.
- OpenAI Codex experiments are run manually when live model behavior matters.
- Live results are sanitized before becoming public Validation Evidence.
- Raw session JSONL is private by default.

### Progress scorecard

Progress is tracked on independent dimensions:

1. **Coverage** — Official Corpus mapped and studied.
2. **Validation** — important claims supported by evidence.
3. **Synthesis** — Concept Guides completed.
4. **Mastery** — retention checkpoints and capstones demonstrated.
5. **Workflow** — candidates proposed, validated, promoted, rejected, or deprecated.

A single completion percentage must not stand in for mastery.

## Initial Pi Baseline

The first study baseline is:

```text
Distribution: @earendil-works/pi-coding-agent
Version:      0.82.1
Repository:   https://github.com/earendil-works/pi
Product:      https://pi.dev/
```

A baseline remains fixed within a learning module. Between modules:

1. check relevant releases and changelog entries;
2. decide whether to advance;
3. create the next baseline manifest;
4. run the revalidation suite;
5. mark affected breakdowns, guides, and Workflow Candidates;
6. never combine evidence from different baselines inside one experiment.

Documentation and source snapshots are referenced by immutable commit rather than vendored into this repository.

## Recommended Learning Path

This path is a Workbench recommendation derived from the official documentation graph, official examples, the author's published philosophy, and recurring patterns in the Pi package catalog. It is not an official Pi curriculum.

### Module 0 — Workbench Method and Baseline

**Study:** Pi documentation index, package identity, repository structure, changelog conventions, and the Workbench learning method.

**Produce:**

- baseline manifest;
- initial Official Corpus inventory;
- minimal Coverage Matrix;
- Source Breakdown template;
- one real Source Breakdown;
- one isolated Lab Environment;
- one short Concept Guide.

**Gate:** demonstrate the complete evidence loop before automating it.

### Module 1 — Safe Stock Pi with OpenAI Codex

**Official material:** quickstart, providers, security, containerization, and relevant README sections.

**Learn:**

- installation and update boundaries;
- ChatGPT subscription authentication through native `/login`;
- default tools and their authority;
- project trust versus real sandboxing;
- trusted-host versus contained execution;
- clean separation between public config and private credentials.

**Gate:** run a useful stock Pi session in an isolated study environment and explain the security boundary.

### Module 2 — Interactive Operation and Configuration

**Official material:** usage, settings, keybindings, environment variables, terminal setup, tmux, shell aliases, and platform pages.

**Learn:**

- editor, commands, message queues, and tool controls;
- global and project settings precedence;
- model and thinking controls;
- terminal keyboard protocols;
- bash-tool session metadata;
- Linux-first behavior and environment-limited platform claims.

**Gate:** diagnose and repair a deliberately misconfigured native Pi environment without custom resources.

### Module 3 — Prompt and Context Assembly

**Official material:** context-file and system-prompt sections in quickstart, usage, settings, SDK, and extension documentation.

**Learn:**

- default system prompt construction;
- global and project context discovery;
- trust behavior;
- replacement versus append semantics;
- selected tools, context files, and skills as prompt inputs;
- permanent context cost versus progressive disclosure.

**Gate:** explain and experimentally trace what enters a model request while preserving the default system prompt.

### Module 4 — Sessions and Context Lifecycle

**Official material:** sessions, session format, compaction, and related settings and extension hooks.

**Learn:**

- JSONL append-only session trees;
- `/tree`, `/fork`, `/clone`, and session switching;
- active branches and context reconstruction;
- compaction and retained context;
- branch summarization;
- usage, cost, and context-window accounting.

**Gate — Operator Mastery Demonstration:** independently operate, branch, recover, inspect, and explain a non-trivial session and its effective context.

### Module 5 — Progressive Resources

**Official material:** prompt templates, skills, themes, Agent Skills behavior, and related discovery rules.

**Learn:**

- explicit prompt expansion;
- skill descriptions and on-demand loading;
- user-invoked versus model-invoked skills;
- discovery scope, trust, collisions, and validation;
- themes and hot reload;
- when context files, prompts, skills, CLIs, themes, and extensions fit.

**Gate:** build small learning-only examples of each resource and compare their context and privilege costs.

### Module 6 — Package Consumption and Security

**Official material:** packages, settings resource configuration, security notes, package catalog, and representative community packages.

**Learn:**

- npm, git, and local package sources;
- global and project installation;
- manifests, filters, scope, deduplication, and updates;
- arbitrary-code and prompt-instruction risks;
- version pinning, provenance, and source audit.

**Gate:** evaluate one external package and produce an explicit adopt, adapt, or reject decision.

### Module 7 — Extension Runtime, Events, and Tools

**Official material:** extensions and the progressively relevant official examples.

**Learn in layers:**

1. extension loading and lifecycle;
2. commands and flags;
3. event observation;
4. tool registration and argument schemas;
5. tool interception and result transformation;
6. state reconstruction from sessions;
7. output truncation and file mutation coordination;
8. mode-aware behavior and error handling;
9. dynamic tools and provider hooks.

**Gate:** build one narrow extension with deterministic tests at its public interface.

### Module 8 — TUI and Interactive Extensions

**Official material:** TUI, themes, keybindings, and official UI examples.

**Learn:**

- retained components and differential rendering;
- component width and invalidation contracts;
- focus and IME behavior;
- dialogs, widgets, status, overlays, custom editors, and rendering;
- terminal-specific constraints;
- separation between runtime logic and presentation.

**Gate:** build and test a focused interactive extension without introducing it into Pi Workflow automatically.

### Module 9 — Package Authoring and Workflow Composition

**Official material:** package creation, dependencies, manifests, filters, settings composition, and release metadata.

**Learn:**

- first-party package structure;
- runtime and peer dependencies;
- package filtering;
- transparent composition of external packages;
- release compatibility and provenance;
- why the Workbench root is not the installable package.

**Gate — Customizer Mastery Demonstration:** create an installable package with a coherent set of justified resources and validate it in a clean environment.

### Module 10 — Programmatic Interfaces

**Official material:** JSON mode, SDK, RPC, session format, event types, and SDK/RPC examples.

**Learn:**

- JSON event observation;
- `AgentSession`, runtime replacement, resource loading, settings, and sessions through the SDK;
- strict LF-delimited JSONL framing in RPC;
- extension UI behavior across modes;
- direct in-process versus subprocess integration.

**Gate — Integrator Mastery Demonstration:**

- complete a small JSON-mode lab;
- implement a minimal protocol-correct RPC client;
- build a small single-session SDK integration with OpenAI Codex;
- explain when each interface is appropriate.

### Module 11 — Agent Construction through FastAPI

**Official material:** SDK, extensions, skills, session format, security guidance, event types, tool APIs, and the official subagent and SDK examples. FastAPI material must come from version-matched primary documentation and source for the supported policy baseline.

**Learn:**

1. define an agent contract covering purpose, inputs, outputs, prompt, tools, state, authority, termination, and failure behavior;
2. turn the validated FastAPI guidance into a versioned policy whose rules declare applicability, severity, provenance, validation, and exceptions;
3. build the FastAPI Change Agent so it owns its model session, prompt, bounded tools, and state with the official Pi SDK while reusing generic Engineering Skills and applicable FastAPI Policy profiles;
4. decide explicitly when a requirement belongs in a prompt, skill, policy rule, extension, external CLI, SDK agent, or subagent;
5. create the isolated, least-privileged, initially read-only FastAPI Conformance Agent and pass only the task contract, diff, relevant files, test evidence, and applicable policy context;
6. implement structured handoff and finding integration between the FastAPI Change Agent and FastAPI Conformance Agent;
7. observe lifecycle events, model and tool usage, token consumption, nested usage, errors, retries, and cancellation;
8. test agent behavior deterministically with in-memory settings, synthetic events, FastAPI fixtures, seeded policy violations, fake tools, and controlled model responses where applicable;
9. compare stock Pi, skill-augmented Pi, the FastAPI Change Agent, and delegated conformance, rejecting any added layer whose measured value does not justify its complexity.

**Produce:**

- a first-party FastAPI Policy with versioned, provenance-labeled rules and focused profiles;
- the FastAPI Change Agent as the first Reference Agent, with a documented contract;
- the FastAPI Conformance Agent as one bounded, initially read-only subagent delegation flow;
- a mechanism decision record explaining why each responsibility belongs to a generic skill, policy rule, extension, external CLI, agent, or subagent;
- deterministic conformance tests for policy selection, authority boundaries, handoff, cancellation, failures, and state reconstruction;
- an evaluation comparing stock Pi, skill-augmented Pi, single-agent execution, and delegated conformance on representative FastAPI tasks;
- activation, diagnosis, limitation, and removal documentation.

**Gate — Agent Builder Mastery Demonstration:** independently implement and explain the FastAPI Change Agent, complete the same representative FastAPI task with skill-augmented Pi, the single agent, and delegated conformance, demonstrate least-privilege isolation and cancellation, diagnose an injected policy, agent, or handoff failure, and justify from comparative evidence which layers should be promoted.

The FastAPI Policy, FastAPI Change Agent, and FastAPI Conformance Agent remain separate Workflow Candidates until this gate and the normal promotion lifecycle pass. The Change Agent may be promoted without the Conformance Agent. Agent Construction does not make multi-agent execution the default Pi Workflow behavior.

### Module 12 — Models, Providers, and OpenAI Codex Internals

**Official material:** providers, models, custom providers, llama.cpp, extension provider hooks, and provider-related source and tests.

**Learn:**

- built-in model catalogs and authentication resolution;
- OpenAI Codex Responses integration;
- reasoning levels, streaming, transports, tool calls, caching, usage, and errors;
- `models.json` composition;
- provider abstraction and compatibility layers;
- custom-provider architecture without requiring live third-party credentials.

**Gate:** trace an OpenAI Codex request and response across the relevant Pi layers and validate structural knowledge of custom providers.

### Module 13 — Contributor Architecture

**Official material:** development guide, monorepo source, tests, architecture-relevant changelog entries, and official contributor guidance.

**Learn:**

- `pi-ai` provider and streaming abstractions;
- `pi-agent-core` loop, tools, messages, and events;
- `pi-tui` retained terminal rendering;
- `pi-coding-agent` sessions, resources, extensions, and run modes;
- seams between the four modules;
- upstream development, debugging, and tests.

**Gate — Contributor Mastery Demonstration:** trace a user-visible behavior through the modules, make an upstream-quality change, and validate it with tests. Opening or merging an upstream contribution is optional.

### Module 14 — Engineering System Design

**Inputs:** Mastery evidence, observed daily friction, current imported engineering skills, the Pi package ecosystem, and high-trust software-engineering sources.

**Produce:**

- Engineering Cycle map;
- Workflow Router;
- first-party workflow interfaces;
- Curated Dependency manifest;
- conflict and composition rules;
- candidate-specific labs and dogfooding evidence;
- human-facing workflow documentation.

**Gate:** every Engineering Cycle area has at least one coherent validated flow, and the complete set can be navigated without contradictory instructions.

### Module 15 — Pi Workflow Productization

**Produce:**

- `packages/pi-workflow/` release candidate;
- Workflow CLI with `plan`, `apply`, `doctor`, and `rollback`;
- full settings and keybindings desired state;
- promoted first-party resources;
- the promoted FastAPI Change Agent and any evidence-backed FastAPI Conformance Agent delegation path;
- pinned external package composition;
- provenance, attribution, and license manifest;
- offline CI and clean-environment tests;
- installation, update, troubleshooting, and removal documentation;
- npm release automation and catalog metadata;
- compatibility matrix.

**Gate — Pi Workbench Mastery Demonstration:** install Pi Workflow from scratch on every claimed Linux environment, authenticate through native Pi, run the FastAPI Change Agent through an end-to-end Engineering Cycle scenario, diagnose an injected workflow, policy, or agent failure, demonstrate the FastAPI Conformance Agent promote-or-reject decision, roll back safely, and explain the major design decisions.

## Engineering Workflow Lifecycle

Workflow development is incremental and may run in parallel with the relevant mastery modules.

1. **Proposed** — a named problem or opportunity exists.
2. **Exploring** — an Exploratory Lab or external evaluation is active.
3. **Validated** — evidence supports the mechanism and behavior.
4. **Dogfooding** — used in real work for a risk-proportional period.
5. **Promoted** — admitted to `packages/pi-workflow/` or the curated composition.
6. **Rejected** — evidence or trade-offs do not justify admission.
7. **Deprecated** — retained only for a documented migration window, then removed.

Only promoted resources ship. Candidates remain outside the package. Rejected work is represented by its decision and evidence rather than dormant production code.

The imported `mattpocock/skills` resources currently present under `.agents/skills/` are development tools and references. They are not automatically part of Pi Workflow. Each must pass the same adopt, adapt, or reject process as any other external resource.

## Distribution Architecture

The accepted repository shape is:

```text
my-pi/
├── ROADMAP.md
├── CONTEXT.md
├── LICENSE
├── package.json                 # Private workspace/tooling root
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
│       ├── package.json
│       ├── config/
│       ├── agents/
│       ├── policies/
│       ├── extensions/
│       ├── skills/
│       ├── prompts/
│       ├── themes/
│       └── src/                 # Workflow CLI
├── tooling/
└── .github/workflows/
```

The package seam is documented in [ADR-0001](docs/adr/0001-isolate-pi-workflow-as-a-workspace-package.md).

### Managed state

The Workflow CLI owns the complete desired state of:

- Pi `settings.json`;
- Pi `keybindings.json`;
- promoted first-party resources;
- the pinned package composition.

It preserves:

- `auth.json`;
- `trust.json`;
- sessions;
- caches;
- package runtime state;
- all non-Pi system configuration.

Before mutation, the CLI must show the plan, identify destructive changes, request explicit confirmation, and create a restorable backup.

## Outcome Milestones

Milestones are gates, not dates.

| Milestone | Outcome | Gate |
|---|---|---|
| **M0 — Walking Skeleton** | One complete learning/evidence loop | Baseline, breakdown, lab, guide, and coverage status agree |
| **M1 — Stock Operator** | Safe and effective native Pi + Codex usage | Operator can diagnose a stock environment |
| **M2 — Context and Session Mastery** | Predictable control over prompt and conversation lifecycle | Operator Mastery Demonstration passes |
| **M3 — Resource Author** | Correct use of prompts, skills, themes, and packages | Resource comparisons and package-consumption audit pass |
| **M4 — Extension Author** | Tested runtime and TUI customization | Narrow extension and TUI labs pass |
| **M5 — Customizer** | Coherent installable package | Customizer Mastery Demonstration passes |
| **M6 — Integrator** | Correct JSON, SDK, and RPC usage | Integrator Mastery Demonstration passes |
| **M7 — Agent Builder** | Tested FastAPI Change Agent and justified conformance delegation | Agent Builder Mastery Demonstration passes |
| **M8 — Contributor** | Architecture-level navigation and change | Contributor Mastery Demonstration passes |
| **M9 — Engineering System Alpha** | Complete Engineering Cycle coverage | Router and all cycle flows work together |
| **M10 — Pi Workflow v1** | Public, reproducible engineering distribution | Clean install, FastAPI Change Agent, end-to-end capstone, doctor, rollback, docs, and release gates pass |

## Definition of Pi Workflow v1 Complete

Pi Workflow v1 is complete when:

- all five Mastery Demonstrations pass;
- the FastAPI Policy is versioned, provenance-labeled, tested for rule selection, and does not duplicate generic Engineering Skills;
- the FastAPI Change Agent has a documented contract and deterministic tests for its authority, state, lifecycle, cancellation, and failure behavior;
- the FastAPI Conformance Agent path has explicit context handoff, least-privilege isolation, observability, and a documented promote-or-reject decision based on comparison with skill-augmented Pi and single-agent execution;
- every Official Corpus page is covered or explicitly environment-limited/not applicable;
- important behavioral claims have Validation Evidence;
- every Engineering Cycle area has a validated workflow;
- the Workflow Router directs users without duplicating workflow implementations;
- no promoted workflows contain unresolved instruction conflicts;
- all Curated Dependencies are pinned, attributed, audited, and compatibility-tested;
- the package contains only promoted resources;
- public CI passes without secrets;
- clean installation succeeds on every claimed Linux environment;
- `doctor` detects a representative broken installation;
- `rollback` restores the pre-apply configuration;
- OpenAI Codex authentication remains private and native to Pi;
- release, update, troubleshooting, compatibility, and removal documentation is complete;
- the npm package is published under an available final name with Pi package metadata.

"Complete" means coherent coverage of the Engineering Cycle and demonstrated mastery of Pi. It does not mean the system has stopped evolving.

## Issue and Change Management

- `ROADMAP.md` owns strategic direction and outcome gates.
- The Coverage Matrix owns Official Corpus coverage status.
- GitHub Issues own modules, significant research questions, Source Divergences, and Workflow Candidates.
- Do not create one issue per documentation page.
- Small solo-maintainer changes may land directly on `main`.
- Branches and pull requests are used when they improve isolation, review, or release confidence.
- No sprints, calendar estimates, or team ceremonies are required.
- Pi Workflow uses independent SemVer and declares compatible Pi baselines.

## Immediate Next Outcome

Implement **M0 — Walking Skeleton** without prematurely building the full platform:

1. add the initial baseline manifest;
2. inventory the Official Corpus;
3. create the minimal metadata contract for Source Breakdowns;
4. complete the first Source Breakdown against the initial baseline;
5. run one isolated Exploratory Lab;
6. write one Concept Guide from the result;
7. validate the Coverage Matrix against those artifacts;
8. automate only the consistency problem demonstrated by this first complete slice.

The first Pi Workflow implementation waits until a validated Workflow Candidate requires it.

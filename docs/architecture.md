# Architecture

This project proposes a framework for opinionated pure F# development built from four cooperating layers, plus one optional console surface:

1. **Constitution**
2. **Spec Kit preset**
3. **Spec Kit extension and skills**
4. **FAKE execution layer**
5. **Optional Spectre.Console TUI**

The system is intentionally split. No single layer should own planning, policy, execution, and verification by itself.
If a TUI is added, it should remain an operator console rather than becoming the new source of truth.

## Goals

The architecture is designed to make the following things explicit and hard to fake:

- intended public API surface
- semantic correctness of that surface
- usability of the surface from F# Interactive and examples
- deterministic verification before merge
- fast local repair loops without weakening final merge gates

## Layer Model

### 1. Constitution

The constitution defines the engineering rules and obligations.

Its job is to answer:

- what counts as non-trivial work
- when `.fsi` files are required
- when semantic API tests are required
- when examples and packaging checks are required
- what evidence is needed before a feature is considered complete

The streamlined constitution in this repository is the framework-oriented version of those rules.

### 2. Spec Kit Preset

The preset is the policy-shaping layer.

Its job is to make the constitution visible in everyday planning artifacts by overriding:

- constitution templates
- spec templates
- plan templates
- tasks templates
- checklist templates
- core planning commands

The preset should ensure that public-surface work cannot be planned without explicitly discussing:

- public API impact
- `.fsi` impact
- surface baseline impact
- semantic API test impact
- FSI example impact
- packaging and docs impact

The preset defines **what must be produced** and **what must be considered**.

### 3. Spec Kit Extension And Skills

The extension and skills are the orchestration and decision-support layer.

Their job is to:

- add F#-specific commands
- inspect repo state
- detect missing obligations
- produce reports
- drive merge readiness checks
- support research and review workflows

Examples:

- `speckit.fsharp.verify`
- `speckit.fsharp.surface`
- `speckit.fsharp.examples`
- `speckit.fsharp.fake`
- adversarial feature research skill
- squash merge and push skill

This layer defines **how the framework reasons about the work**.

### 4. FAKE Execution Layer

FAKE is the deterministic execution layer.

Its job is to run named targets for:

- build
- tests
- semantic API tests
- examples
- docs
- packaging
- aggregate verification

This layer defines **what is actually executed**.

Spec Kit should not become a build tool. FAKE should not become the planning system. The boundary matters.

### 5. Optional Spectre.Console TUI

The TUI is an optional operator-facing navigation and orchestration layer.

Its job is to:

- browse structured planning artifacts quickly
- search and filter obligations, blockers, and evidence gaps
- render dependency structure as a directed acyclic graph for feature and verification flow
- show repo and branch state alongside framework evidence
- run standard queries like failed targets, missing `.fsi`, or unresolved readiness gaps
- trigger named commands and FAKE targets from one keyboard-driven surface

Examples:

- open features grouped by readiness state
- show a DAG dashboard where blocking nodes are red, active working nodes are green, and to-do nodes are white
- filter plans missing verification design
- show failing `SemanticApi` or `Examples` targets
- display branch, dirty worktree, and recent verification results together

This layer defines **how operators inspect and navigate the system quickly**.
It should not redefine constitutional rules or invent verification semantics.

For dashboard views, the DAG should visualize dependencies rather than timelines. A node should represent a feature, obligation, or target with explicit upstream and downstream edges so operators can see what is blocked, what is in progress, and what is ready to be picked up next.

## Separation Of Responsibilities

### Policy belongs in the constitution and preset

Examples:

- public modules require `.fsi`
- changed `.fsi` requires semantic API test design
- public API changes require baseline updates
- public libraries require `scripts/prelude.fsx` and examples

### Detection and reporting belong in the extension and skills

Examples:

- changed `.fsi` without matching semantic test work
- examples missing for new public APIs
- FAKE target coverage missing
- unresolved blockers before merge

### Fast navigation belongs in the TUI

Examples:

- full-text and field-aware search across specs, plans, tasks, and checklists
- saved queries for failed tests, missing examples, or public-surface obligations
- dashboards for branch state, readiness, and recent target outcomes
- DAG dashboards that expose dependency bottlenecks and unblock paths at a glance
- one-screen triage of verification failures and planning gaps

### Deterministic proof belongs in FAKE

Examples:

- `Build`
- `SemanticApi`
- `Examples`
- `Pack`
- `Verify`

## Architectural Center Of Gravity

The framework is built around one central idea:

**A public F# feature is complete only when its surface is intentional, structurally constrained, semantically proved, usable from examples, and verified by deterministic targets.**

That creates five proof layers:

1. Planning proof
2. Structural proof
3. Semantic proof
4. Usability proof
5. Release proof

These are mapped in more detail in the blueprint docs.

## Authority Hierarchy

When artifacts disagree, the preferred order of truth is:

1. feature spec and accepted plan
2. `.fsi` public surface contract
3. semantic API tests
4. examples and FSI usability artifacts
5. generated docs

Rationale:

- the spec and plan define intent
- `.fsi` defines the allowed public surface
- semantic tests prove the behavior of that surface
- examples prove a consumer can actually use it
- docs are derivative and must stay aligned with the stronger artifacts

## Feature Classes

Not every change should trigger the full framework.

The architecture should support at least these classes:

- internal-only change
- public API addition
- public API modification
- example or script change
- packaging/docs/release change
- service or contract change

Each class triggers a different obligation set.

## Modes And Profiles

The framework should likely support profiles rather than pretending one rule set fits every project equally well.

Recommended profiles:

- `library`
  - strongest `.fsi`, semantic API, examples, and packaging rules
- `service`
  - stronger contract, observability, and integration rules
- `app`
  - stronger runtime loop and failure-path emphasis
- `strict`
  - full FAKE target integration and merge gates

The current repository is most mature conceptually for the `library` profile.

## Why Dotnet Watch Fits

`dotnet watch` is not a governance primitive. It is a repair-loop accelerator.

It fits the architecture at the local-loop boundary:

- developers change code
- narrow semantic targets rerun quickly
- once narrow targets pass, the workflow escalates to full `Verify`

So the architecture position is:

- `dotnet watch` is optional
- FAKE target contracts are primary
- watch mode is a local trigger mechanism around those targets or around `dotnet test`

## Why A TUI Fits

A Spectre.Console TUI fits above the artifact and command layers as a workflow-compression surface.

It is valuable because this framework intentionally produces multiple evidence types:

- planning evidence
- structural evidence
- semantic evidence
- usability evidence
- release evidence

Without a unified console, that evidence is scattered across markdown artifacts, repo state, command output, and generated reports.
A TUI can make those categories searchable and comparable without changing where truth lives.

The architectural position should be:

- the TUI reads normalized artifacts and reports
- the extension extracts and validates structured data
- FAKE executes deterministic targets
- the constitution and preset still define policy

The most valuable dashboard in that surface should be a DAG readiness view. It should show work and verification dependencies with stable node-state coloring:

- red for blocking nodes
- green for working nodes
- white for to-do nodes

### Main upsides

- faster keyboard-driven search across structured artifacts
- easier readiness dashboards and saved queries
- one place to inspect branch state, blockers, and failed targets
- lower cognitive load during review and repair loops
- strong fit for .NET and F# teams already comfortable with terminal workflows

### Main downsides

- adds a second product surface to maintain
- becomes brittle if document structure stays informal
- creates schema pressure on markdown templates and generated reports
- risks architectural drift if the TUI starts owning policy or execution logic

### Architectural guardrails

To keep the design clean, the TUI should depend on machine-readable structure rather than loose markdown parsing.

Preferred options:

- constrained templates with stable markers
- frontmatter or sidecar metadata
- extension-generated indexes or readiness reports

The TUI should be treated as replaceable. If it disappeared, the preset, extension, and FAKE layers should still define and execute the framework correctly.

## Expected End State

The architecture becomes credible when the repository contains:

- a preset scaffold
- an extension scaffold
- a FAKE target contract
- a normalized machine-readable artifact model for readiness and query views
- an optional TUI scaffold over that model
- a sample repo layout
- a semantic API test pattern
- merge readiness rules

Until then, this repository is a framework blueprint and research base rather than a finished product.

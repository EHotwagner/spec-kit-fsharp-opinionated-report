# Decisions And Tradeoffs

This document records the most important design decisions behind the proposed framework.

## Decision 1: Use A Paired Preset And Extension

### Decision

Use both:

- a Spec Kit preset
- a Spec Kit extension

### Why

The preset is the right place for constitutional rules and artifact shaping.
The extension is the right place for commands, checks, reports, and tool-aware behavior.

### Rejected alternatives

- preset only: too weak on operational enforcement
- extension only: too weak on shaping core planning artifacts

## Decision 2: Treat FAKE As The Preferred Execution Substrate

### Decision

Use FAKE as the preferred deterministic verification engine, while keeping initial adoption optional.

### Why

FAKE fits pure F# well and provides named targets for narrow and full verification.
It cleanly separates execution from planning.

### Rejected alternatives

- pure shell scripts: weaker structure and poorer long-term consistency
- baking execution logic into Spec Kit commands: wrong architectural layer

## Decision 3: Center The Framework On Public Surface Semantics

### Decision

Do not stop at compile success or structural contracts.
Require semantic API tests for public-surface changes.

### Why

`.fsi` constrains surface, but not meaning.
The framework only becomes distinctive if it proves semantics, not just signatures.

### Rejected alternatives

- `.fsi` only: catches drift but not behavioral correctness
- general unit-test rhetoric: too vague to drive framework obligations

## Decision 4: Keep Examples As First-Class Proof Artifacts

### Decision

Require prelude and example scripts for public APIs, and treat them as usability proof.

### Why

Examples prove that the API is actually approachable and runnable from a consumer perspective.

### Rejected alternatives

- docs only: too easy to drift
- tests only: may not prove consumer ergonomics

## Decision 5: Separate Evidence Types

### Decision

Model planning, structural, semantic, usability, and release evidence separately.

### Why

Teams often collapse all proof into "tests passed".
This framework needs a sharper model so merges are gated by the right kind of evidence.

### Rejected alternatives

- one generic "verification" bucket: too coarse

## Decision 6: Use Triggered Obligations Instead Of Universal Obligations

### Decision

Some rules are always-on, others only trigger for specific feature classes.

### Why

This keeps the framework strict without making it noisy for internal-only changes.

### Rejected alternatives

- require the full framework for every change: too heavy and easy to game

## Decision 7: Treat Dotnet Watch As An Optional Repair-Loop Tool

### Decision

Use `dotnet watch` as an accelerator for narrow local loops, not as a core governance mechanism.

### Why

It improves iteration speed but does not define merge readiness.
The stable contract should remain named FAKE targets and required evidence.

### Rejected alternatives

- making watch mode central to the framework
- ignoring watch mode entirely despite its value for fast semantic-test loops

## Decision 8: Prefer A Library-First Initial Profile

### Decision

Research and initial implementation should focus first on library-style public-surface work.

### Why

That is where `.fsi`, semantic API tests, examples, and packaging discipline align most strongly.

### Rejected alternatives

- trying to solve libraries, services, and apps equally in v1

## Decision 9: Treat A Spectre.Console TUI As An Optional Operator Console

### Decision

Support an optional Spectre.Console TUI for fast navigation, queries, and orchestration, but do not make it the source of truth.

### Why

This framework spreads important evidence across plans, specs, tasks, reports, repo state, and verification output.
A TUI can compress that workflow into one searchable terminal surface without collapsing the architecture.

### Constraints

- the TUI should consume structured artifacts rather than infer too much from free-form markdown
- the extension should remain responsible for extracting and validating framework data
- FAKE should remain responsible for deterministic execution
- the preset and constitution should remain responsible for policy
- the dashboard should include a DAG view of dependency flow, with red blocking nodes, green working nodes, and white to-do nodes

### Rejected alternatives

- no console surface at all: keeps the model pure but leaves evidence too fragmented
- making the TUI the primary workflow engine: too much coupling and too much architectural authority in the UI layer

## Open Design Questions

These are still unresolved and should shape future research:

- what exact machine-readable schema should back TUI queries and dashboards
- how public API baselines should be represented
- the exact template for semantic API tests
- whether consumer verification should be mandatory in strict mode
- whether `Pack` and `Docs` are always part of `Verify` or only in release-facing contexts
- whether strict-mode FAKE should eventually become mandatory for aligned repos

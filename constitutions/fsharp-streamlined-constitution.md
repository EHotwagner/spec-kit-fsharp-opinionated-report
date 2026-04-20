# Streamlined Constitution for Opinionated Pure F# Projects

This is a framework-oriented version of the larger F# constitution. It is written to fit a Spec Kit preset, extension, or skill more directly.

It keeps the core enforcement model, but trims policy language that is less useful for prompt and workflow scaffolding.

## Principles

### 1. Spec First

Non-trivial changes must start from an explicit feature specification and implementation plan.

Every feature must define:

- user-visible outcome
- acceptance criteria
- scope boundaries
- public API impact
- verification approach

The implementation plan must stay traceable from:

- feature intent
- to planned work
- to code and tests

### 2. Public Surface Is Contracted

Every public F# module must have a curated `.fsi` signature file.

The `.fsi` file is the structural contract for the public surface. Public API changes must be deliberate, reviewed, and reflected in:

- the `.fsi` file
- public API surface baselines
- semantic tests for the exposed behavior

If `.fsi` files are introduced or changed, corresponding tests for the semantic correctness of the public API surface must also be designed.

### 3. Structural and Semantic Verification Are Separate Gates

A feature is not complete because it compiles.

Three independent checks are required:

1. Specification compliance
2. Structural compliance
3. Behavioral and semantic compliance

In practice this means:

- the spec and plan must remain consistent
- `.fsi` files and surface baselines must match the intended public surface
- tests must verify that the public API behaves correctly, not only that it exists

### 4. Verification Must Be Automatable

Required checks must be runnable through a deterministic automation layer.

For this framework, FAKE is the preferred execution substrate for:

- build
- test
- semantic API verification
- examples
- packaging
- docs
- aggregate verify targets

The goal is that verification can be rerun as narrow targets during repair work and as full targets before merge.

### 5. Public APIs Must Be Usable and Proved

If a project exposes a public API, it must also provide:

- `scripts/prelude.fsx`
- numbered example scripts
- semantic tests for the public API surface

The examples prove usability. The semantic tests prove correctness.

Both should be integrated into the FAKE target graph.

### 6. Observable Failure Over Silent Failure

Operationally significant paths must emit actionable diagnostics.

Critical failures must fail fast or degrade explicitly. Silent failure and swallowed exceptions are defects.

## Required Deliverables for Public-Surface Work

For any feature that adds or changes public F# modules, the framework should require:

- updated spec and plan
- updated `.fsi` files
- updated public API surface baselines
- semantic tests for the public API surface
- `scripts/prelude.fsx` updates when relevant
- updated numbered examples when relevant
- packaging impact review
- docs impact review

## Suggested FAKE Targets

The preferred target model is:

- `Build`
- `Test`
- `SemanticApi`
- `Examples`
- `Pack`
- `Docs`
- `Verify`

Where useful, add:

- `Contracts`
- `Surface`
- `Coverage`

`Verify` should aggregate the required gates for merge readiness.

## Framework Interpretation

If this constitution is used in a Spec Kit preset or extension:

- the preset should enforce the required artifact shapes and planning sections
- the extension should add commands and reports for validation and gap detection
- FAKE should execute the actual verification targets

## Practical Rule of Thumb

A feature is not done when the code exists.

A feature is done when:

- the intended public surface is explicitly contracted
- the surface is structurally validated
- the semantics of that surface are tested
- the examples run
- the FAKE verification targets pass

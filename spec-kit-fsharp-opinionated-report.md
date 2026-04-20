# Spec Kit for Opinionated Pure F# Projects

## Executive Summary

The best fit is not a single artifact. It is a small ecosystem:

1. A **preset** that encodes your F# constitution into Spec Kit's existing workflow.
2. An **extension** that adds F#-specific commands, checks, and optional hooks.
3. A **FAKE-backed execution model** inside that extension, ideally optional for adoption but central to the strict-mode design.

That split aligns with Spec Kit's architecture:

- **Presets** are for overriding core and extension templates and command prompts.
- **Extensions** are for adding new commands, hooks, and external tool integrations.
- Presets sit **above** extensions in Spec Kit's template resolution order, so a preset can specialize both core behavior and any F# extension artifacts.

For your stated goal, a **preset-only** approach is too weak, and an **extension-only** approach is too invasive for constitution-first governance. The strongest design is a **paired release**:

- `spec-kit-preset-fsharp-opinionated`
- `spec-kit-ext-fsharp`

If you want only one artifact initially, start with the **preset**. If you want the best long-term experience, build **both**.

## Scope and Assumptions

- This analysis assumes the target is **pure F# on .NET** projects.
- Multi-language repos are explicitly out of scope.
- The F# constitution at `fsGeneral/constitution.md` is treated as the normative architecture source.
- FAKE is considered the strongest available build and verification substrate for pure F# projects, but not a substitute for Spec Kit itself.

## Primary Source Findings

### 1. What Spec Kit says a preset is

Spec Kit's preset system is designed for:

- overriding templates such as specs, plans, tasks, checklists, and constitutions
- overriding command prompts that guide the LLM
- stacking multiple presets with priority ordering

Important architectural facts:

- Template lookup order is:
  1. `.specify/templates/overrides/`
  2. `.specify/presets/<id>/templates/`
  3. `.specify/extensions/<id>/templates/`
  4. `.specify/templates/`
- Presets override; they do **not** merge.
- Command overrides are installed into agent-specific command files at install time.
- Presets can override both core commands and extension commands.

Implication:

Your constitution, F# quality gates, and required artifact shapes are a **natural preset concern**.

### 2. What Spec Kit says an extension is

Spec Kit's extension system is designed for:

- adding new namespaced commands like `speckit.<ext-id>.<cmd>`
- adding hooks before/after core phases
- integrating with external tools
- shipping extension-specific templates and config

Important architectural facts:

- Extension manifests live in `extension.yml`.
- Extensions can declare required external tools.
- Extensions can hook into many phases, including:
  - `before_plan` / `after_plan`
  - `before_tasks` / `after_tasks`
  - `before_implement` / `after_implement`
  - `before_constitution` / `after_constitution`
- Extensions are installed into `.specify/extensions/<id>/`.

Implication:

Anything involving:

- FAKE invocation
- F# API surface verification
- `dotnet pack`
- `fsdoc`
- FSI example validation
- generated report artifacts

is a **natural extension concern**.

### 3. What your F# constitution requires

The constitution is unusually concrete. It imposes hard requirements that are stronger than generic Spec Kit defaults:

- spec-first delivery with traceability
- `.fsi` for every public module
- surface-area baselines for public API modules
- mandatory automated test evidence
- semantic correctness tests for the public API surface after `.fsi` contracts are established
- observability and explicit failure behavior
- FSI scripting accessibility via `scripts/prelude.fsx`
- numbered example scripts
- `dotnet pack` output to a local NuGet store
- `fsdoc` updates after public API or behavioral changes
- gRPC/OpenAPI workflow constraints

Implication:

This is not just "different wording." It is a distinct engineering regime. A serious implementation needs both:

- **prompt/template enforcement**
- **tool-backed operational checks**

### 4. What FAKE actually offers

The FAKE docs make the value proposition more concrete than the initial report assumed.

FAKE provides:

- a typed F# DSL for defining target graphs via `Fake.Core.Target`
- direct `.NET` orchestration via `Fake.DotNet.DotNet` for `build`, `restore`, `test`, `pack`, and raw `exec`
- F# Interactive execution via `Fake.DotNet.Fsi`
- `fsdocs` integration via `Fake.DotNet.Fsdocs`
- test-tool integration via `Fake.DotNet.Testing`
- coverage integration via Coverlet support and report generation support
- file discovery and filesystem utilities via `Fake.IO` and globbing modules
- structured logging/tracing and CI integration via `Fake.Core.Trace` and build-server modules

The most important new implication is this:

FAKE is not just a generic build script tool here. It is a strong candidate for the **execution engine behind the extension's verify/fix cycle**, because it gives you named targets, incremental scope control, typed access to `dotnet` and FSI, coverage thresholds, docs generation, and CI-friendly trace output.

That strengthens the case for a paired architecture:

- Spec Kit preset = doctrine and artifact shape
- Spec Kit extension = F# commands and hooks
- FAKE = deterministic target execution surface underneath the extension

## Why a Preset Alone Is Not Enough

A preset can do a lot:

- replace `constitution-template.md`
- reshape `spec-template.md`, `plan-template.md`, `tasks-template.md`, and `checklist-template.md`
- override `/speckit.specify`, `/speckit.plan`, `/speckit.tasks`, and `/speckit.constitution`
- force planning artifacts to mention `.fsi`, API baselines, FSI scripts, packaging, and docs

This is strong for governance, but limited for execution.

### Preset-only strengths

- Lowest implementation complexity
- Fits Spec Kit's intended customization path
- Easy to distribute and evolve
- Best place to encode non-negotiable project doctrine
- Good for teams that want stronger prompts but minimal tooling

### Preset-only weaknesses

- Cannot add new capability cleanly
- Cannot directly provide a rich F#-specific command namespace
- Cannot reliably enforce real checks like:
  - API surface baseline validation
  - FAKE target orchestration
  - `dotnet pack` validation
  - `fsdoc` generation/update workflows
  - FSI example execution
- Risks becoming "prompt law" without tool-backed evidence

Conclusion:

A preset is necessary, but by itself it will under-deliver on the constitution's structural and behavioral gates.

## Why an Extension Alone Is Not Enough

An extension can add new F#-specific commands and hooks, but it is the wrong primary vehicle for your constitution.

### Extension-only strengths

- Adds genuine new capabilities
- Good place for automation and generated reports
- Good place for FAKE integration
- Good place for optional hooks after `plan`, `tasks`, or `implement`
- Good place to centralize F# workflow commands

### Extension-only weaknesses

- Weaker control over the main Spec Kit artifact shapes unless you also ship templates
- More likely to feel bolted-on than foundational
- Harder to ensure every core artifact is infused with the F# constitution
- Risks leaving core `/specify`, `/plan`, and `/tasks` too generic

Conclusion:

An extension alone can automate, but it cannot establish the F# worldview as cleanly as a preset.

## Recommended Architecture: Paired Preset + Extension

## Package Model

### A. Preset: `fsharp-opinionated`

Purpose:

- make pure F# constitutional rules the default planning model
- reshape all core artifacts around your governance and design constraints

Should include:

- `preset.yml`
- template overrides for:
  - `constitution-template`
  - `spec-template`
  - `plan-template`
  - `tasks-template`
  - `checklist-template`
- command overrides for:
  - `speckit.constitution`
  - `speckit.specify`
  - `speckit.plan`
  - `speckit.tasks`
  - optionally `speckit.analyze`

What the preset should enforce:

- explicit public API inventory
- `.fsi` planning for every public module
- API surface baseline update tasks
- test evidence plan per user story
- semantic public-surface test design after `.fsi` contracts are defined
- observability tasks for operationally significant paths
- FSI script/prelude deliverables where a public API exists
- packaging and documentation obligations

### B. Extension: `fsharp`

Purpose:

- add operational F# commands and optional hooks
- automate validation and evidence generation

Should include namespaced commands such as:

- `speckit.fsharp.contracts`
  - inspect planned/changed modules and generate a `.fsi` contract checklist
- `speckit.fsharp.surface`
  - generate or validate public API baseline artifacts
- `speckit.fsharp.verify`
  - run the F# quality gate bundle
- `speckit.fsharp.examples`
  - validate `scripts/prelude.fsx` and numbered examples
- `speckit.fsharp.pack`
  - verify `dotnet pack` and local NuGet output policy
- `speckit.fsharp.docs`
  - run/document `fsdoc` update workflow
- `speckit.fsharp.fake`
  - optional FAKE-aware orchestration command
- `speckit.fsharp.report`
  - summarize compliance gaps after implementation

Hooks worth considering:

- `after_plan`
  - suggest `.fsi`, API baseline, packaging, and script tasks if missing
- `after_tasks`
  - validate task coverage for constitution obligations
- `after_implement`
  - run a compliance summary prompt

### C. FAKE-Backed Execution Layer

Purpose:

- provide a canonical execution surface for build, test, coverage, pack, docs, examples, and baseline checks
- give the extension a stable target model for repair and verification loops

This should be treated as the **preferred strict-mode architecture** in v1, while remaining optional for adoption.

Reason:

- FAKE already covers most of the concrete operations your constitution cares about:
  - target orchestration
  - `dotnet build/test/pack`
  - FSI execution
  - docs generation
  - coverage tooling
  - structured logs
- It is a better fit for pure F# than ad hoc shell wrappers.
- A hard FAKE dependency still raises adoption friction, so the extension should degrade gracefully when FAKE is absent.

## Decision Matrix

| Option | Fit to Constitution | Engineering Cost | User Friction | Real Enforcement | Recommendation |
|---|---|---:|---:|---:|---|
| Preset only | High on doctrine | Low | Low | Medium-Low | Good starter, insufficient end state |
| Extension only | Medium | Medium | Medium | High | Useful, but misses core artifact shaping |
| Preset + Extension | Very High | Medium-High | Medium | High | Good baseline |
| Preset + Extension + mandatory FAKE | Very High | High | High | Very High | Too strict for v1 |
| Preset + Extension + optional FAKE | Very High | Medium-High | Medium | Very High in strict mode | Best phased rollout |

## How the Constitution Maps into Spec Kit

### Principle I. Spec-First Delivery

Best implemented in the **preset**.

Actions:

- strengthen `spec-template` to require:
  - user value
  - acceptance criteria
  - scope boundaries
  - public API impact
  - dependency impact
- strengthen `plan-template` to require:
  - traceability chain
  - public surface classification
  - Tier 1 change detection

Extension assist:

- `speckit.fsharp.report` can verify the presence of required sections and flag gaps.

### Principle II. Compiler-Enforced Structural Contracts

Requires **both** preset and extension.

Preset role:

- force planners to define:
  - changed public modules
  - required `.fsi` work
  - baseline updates

Extension role:

- inspect repo/module layout
- generate a contract checklist
- optionally produce baseline regeneration guidance or wrapper scripts

This is the clearest example where preset-only is not enough.

### Principle III. Test Evidence Is Mandatory

Mostly preset, with extension support.

Preset role:

- make test evidence a required section in spec, plan, and tasks
- force each story to define verification mode
- require semantic correctness tests for the public API surface whenever `.fsi` files are added or changed

Extension role:

- aggregate evidence after implementation
- run named verification targets
- emit a compliance report showing missing or skipped verification

FAKE fit:

- `DotNet.test` gives a typed route for test execution
- Coverlet integration can enforce coverage thresholds
- Report generation gives human-readable verification artifacts
- FAKE targets can make semantic public-API tests a first-class quality gate

This is one of the strongest reasons to incorporate FAKE sooner rather than later.

### Principle IV. Observability and Safe Failure Handling

Best implemented through prompt shaping plus checklist items.

Preset role:

- require diagnostics/failure handling sections in spec and plan

Extension role:

- optional post-implementation audit prompt that asks whether operational paths log actionable context and fail explicitly

### Principle V. Scripting Accessibility

Requires extension support to be convincing.

Preset role:

- require a `scripts/prelude.fsx` deliverable for libraries with public APIs
- require numbered examples in tasks

Extension role:

- validate presence and naming
- run or stage FSI-backed example validation

FAKE fit:

- `Fake.DotNet.Fsi` gives a direct, typed way to execute `scripts/prelude.fsx` and numbered examples
- this makes the constitution's scripting requirement significantly more enforceable

## FAKE: Where It Helps and Where It Hurts

FAKE is a stronger fit than the initial version of this report suggested. The docs show it is already broad enough to be the main execution substrate for strict pure-F# workflows, especially around verification and repair loops.

### Advantages of incorporating FAKE

- Native F# automation language, consistent with the pure F# premise
- Strong way to codify repeatable targets:
  - build
  - test
  - coverage
  - pack
  - docs
  - examples
  - API baseline verification
- Better long-term maintainability than ad hoc shell scripts in a pure F# shop
- Easier to encode strict gates as named targets
- Good fit for CI and local developer execution parity
- Supports targeted execution instead of full-pipeline reruns
- Gives the extension a deterministic interface for "run this exact repair loop"

### Why FAKE is specifically good for test/fix cycles

This is where the docs changed the practical recommendation most.

FAKE gives you:

- named targets, so an agent can run `Verify`, `Examples`, `Docs`, or `Pack` instead of guessing shell commands
- typed wrappers over `dotnet test`, `dotnet pack`, `fsdocs`, and FSI
- coverage threshold enforcement through Coverlet integration
- report generation for readable outputs
- structured tracing for CI and agent-visible logs

That means the extension can implement a much better repair loop:

1. Run the narrowest failing target.
2. Read structured output.
3. Make a fix.
4. Re-run only the affected target or dependency chain.
5. Escalate to `Verify` only when local repair passes.

Spec Kit itself does not provide that deterministic execution layer. FAKE does.

### Risks of incorporating FAKE too early or too aggressively

- Adds another opinionated dependency and project convention
- Some F# teams already have `dotnet`/shell/CI workflows and will resist FAKE adoption
- Can blur the role boundary:
  - Spec Kit = spec/workflow/orchestration
  - FAKE = build automation substrate
- If the extension assumes FAKE is present everywhere, install friction increases

### Recommended FAKE posture

Use FAKE as the **preferred execution engine**, not as the entire product identity.

Recommended stance:

- v1:
  - extension works without FAKE
  - extension detects FAKE and prefers it when present
  - docs define a "strict mode" using FAKE targets
- v2:
  - provide a FAKE bootstrap template or companion repo
  - add `speckit.fsharp.fake` for repos adopting the standard target layout

### Good FAKE target candidates

If you standardize FAKE, define targets like:

- `Clean`
  - remove generated build, test, docs, and report outputs
- `Restore`
  - restore tools and packages deterministically
- `Build`
  - build the solution or selected projects
- `Test`
  - execute the standard automated test suite
- `Coverage`
  - run tests with Coverlet thresholds and emit coverage reports
- `Contracts`
  - verify `.fsi` / public API expectations
- `Surface`
  - generate or validate API baselines
- `SemanticApi`
  - execute tests that validate the semantic correctness of the exposed public API after `.fsi` files define the intended surface
- `Examples`
  - validate `scripts/prelude.fsx` and `scripts/examples/NN-*.fsx`
- `Pack`
  - `dotnet pack` into the required local NuGet store
- `Docs`
  - `fsdocs` generation/update in strict mode
- `Verify`
  - aggregate all of the above

### Most relevant FAKE modules for this project

- `Fake.Core.Target`
  - target graph and dependency orchestration
- `Fake.Core.TargetOperators`
  - declarative dependencies between targets
- `Fake.DotNet.DotNet`
  - typed wrappers for `restore`, `build`, `test`, `pack`, and raw `exec`
- `Fake.DotNet.Fsi`
  - execution of F# scripts for prelude/examples validation
- `Fake.DotNet.Fsdocs`
  - docs generation with strict options
- `Fake.DotNet.Testing`
  - test runner integrations and Coverlet support for semantic API test suites
- `Fake.Testing.ReportGenerator`
  - readable coverage report generation
- `Fake.Core.Trace`
  - structured logging and CI publication
- `Fake.IO.Globbing`
  - disciplined project and script discovery

This gives the extension a stable execution layer:

- the extension prompts the agent to run named targets
- the preset ensures those targets are planned and referenced

That is a clean separation.

## Product Shapes You Could Ship

## Option 1. Preset First

Ship only:

- `spec-kit-preset-fsharp-opinionated`

Pros:

- fastest path to value
- easiest to publish and maintain
- immediately useful for greenfield projects

Cons:

- no new operational capability
- limited enforcement
- relies heavily on model compliance

Best for:

- proving the constitution-to-Spec-Kit mapping
- validating demand

## Option 2. Extension First

Ship only:

- `spec-kit-ext-fsharp`

Pros:

- impressive automation story
- enables future growth
- better for validations and reports

Cons:

- weaker constitution embedding
- risks feeling like a toolbox instead of a methodology

Best for:

- teams that already have a strong constitution and just need mechanics

## Option 3. Coupled Preset + Extension

Ship both, separately versioned.

Pros:

- best architectural fit
- lets users adopt governance alone or governance plus automation
- preset can override extension templates and commands later
- strong path for community adoption

Cons:

- more to build
- requires careful compatibility/versioning

Best for:

- your stated goal

## Option 4. "Strict F# Platform" Distribution

Ship:

- preset
- extension
- FAKE bootstrap
- sample repo

Pros:

- strongest experience
- easiest for teams to copy wholesale

Cons:

- highest maintenance
- most opinionated
- highest adoption barrier

Best for:

- later, after the core pair stabilizes

## Suggested v1 Scope

Build the smallest version that still expresses the constitution honestly.

### v1 preset scope

- custom `constitution-template`
- custom `spec-template`
- custom `plan-template`
- custom `tasks-template`
- override `/speckit.plan` so it explicitly asks for:
  - public API delta
  - `.fsi` delta
  - API baseline delta
  - test evidence plan
  - FSI script deliverables
  - packaging/docs impact

### v1 extension scope

- `speckit.fsharp.verify`
- `speckit.fsharp.surface`
- `speckit.fsharp.examples`
- `speckit.fsharp.pack`
- `speckit.fsharp.report`
- `speckit.fsharp.fake`

Minimal hook:

- `after_tasks` to flag missing constitution obligations

### v1 FAKE scope

- still no hard requirement in the manifest
- publish a conventional `build.fsx` target set
- support at least:
  - `Build`
  - `Test`
  - `SemanticApi`
  - `Examples`
  - `Pack`
  - `Verify`
- make `speckit.fsharp.verify` prefer `fake build -t Verify` when available
- make `.fsi` work incomplete until corresponding semantic public-surface tests are specified and wired into FAKE targets
- make `speckit.fsharp.examples` prefer a FAKE `Examples` target when available

## Suggested v2 Scope

- add `speckit.fsharp.contracts`
- add `speckit.fsharp.surface`
- add `speckit.fsharp.docs`
- deepen FAKE-aware orchestration with coverage/docs/contracts targets
- add sample repo and publishing docs
- possibly add preset variants:
  - `fsharp-opinionated`
  - `fsharp-opinionated-fake`
  - `fsharp-opinionated-library`
  - `fsharp-opinionated-service`

## Risks and Tradeoffs

### Risk: overfitting to one house style

Your constitution is coherent, but it is not generic "F# best practice." Some positions are strong:

- mandatory `.fsi` for every public module
- mandatory API baselines
- mandatory semantic tests for the public API surface after `.fsi` contracts are introduced
- FSI prelude/examples as a governance rule

That is fine, but it argues for marketing this as:

- **opinionated F#**

not:

- **the F# preset**

### Risk: conflating governance with tool enforcement

If too much enforcement is pushed into prompts, users will get brittle compliance theater.

If too much is pushed into tooling, adoption becomes difficult.

The paired architecture avoids that:

- preset defines policy
- extension provides operational support

### Risk: FAKE becomes a gate instead of a helper

Requiring FAKE immediately would make the project more robust for aligned teams, but less broadly usable. Since you already accept that usefulness is limited to pure F# projects, that may be acceptable later, but it is still a material adoption cost.

My recommendation is:

- **support FAKE strongly**
- **do not require FAKE initially**

## Naming and Positioning

Good names should signal:

- pure F#
- opinionated governance
- constitution-first engineering

Reasonable naming patterns:

- Preset:
  - `fsharp-opinionated`
  - `fsharp-constitution`
  - `fsharp-contract-first`
- Extension:
  - `fsharp`
  - `fsharp-quality-gates`
  - `fsharp-governance`

I would avoid a name that implies universal F# consensus.

## Recommended Final Direction

Build a **preset + extension pair**, with **FAKE as the preferred execution substrate and optional adoption dependency**.

### Why this is the best fit

- It matches Spec Kit's intended architecture.
- It preserves the constitution as the center of gravity.
- It gives you a place to add actual F# capability instead of only prompt wording.
- It lets FAKE provide deterministic verification and repair targets without collapsing the whole product into "just a build script."
- It keeps the project honest about being opinionated and pure-F# specific.

### Concrete recommendation

1. Ship the preset first if you want a quick proof of value.
2. Start the extension immediately after, even if it only contains 3-4 commands at first.
3. Make FAKE the preferred strict-mode execution path from the start, but keep the extension installable without FAKE in v1.
4. Publish a sample repository that demonstrates:
   - `.fsi` discipline
   - surface baselines
   - semantic public API tests integrated with FAKE
   - `scripts/prelude.fsx`
   - numbered examples
   - `dotnet pack`
   - `fsdocs`
   - FAKE verification targets

## Sources

- Spec Kit repository: https://github.com/github/spec-kit
- Spec Kit extensions overview: https://github.com/github/spec-kit/tree/main/extensions
- Spec Kit extension development guide: https://raw.githubusercontent.com/github/spec-kit/main/extensions/EXTENSION-DEVELOPMENT-GUIDE.md
- Spec Kit extension publishing guide: https://raw.githubusercontent.com/github/spec-kit/main/extensions/EXTENSION-PUBLISHING-GUIDE.md
- Spec Kit extension user guide: https://raw.githubusercontent.com/github/spec-kit/main/extensions/EXTENSION-USER-GUIDE.md
- Spec Kit presets overview: https://github.com/github/spec-kit/blob/main/presets/README.md
- Spec Kit preset architecture: https://raw.githubusercontent.com/github/spec-kit/main/presets/ARCHITECTURE.md
- Spec Kit preset scaffold manifest: https://raw.githubusercontent.com/github/spec-kit/main/presets/scaffold/preset.yml
- F# constitution: https://github.com/EHotwagner/Constitutions/blob/main/fsGeneral/constitution.md
- Raw constitution text used for analysis: https://raw.githubusercontent.com/EHotwagner/Constitutions/main/fsGeneral/constitution.md
- FAKE homepage: https://fake.build/
- FAKE getting started: https://fake.build/guide/getting-started.html
- FAKE guide index: https://fake.build/guide.html
- FAKE API reference index: https://fake.build/reference/index.html
- FAKE targets guide: https://fake.build/guide/core-targets.html
- FAKE dotnet CLI guide: https://fake.build/guide/dotnet-cli.html
- FAKE FSI reference: https://fake.build/reference/fake-dotnet-fsi.html
- FAKE fsdocs reference: https://fake.build/reference/fake-dotnet-fsdocs.html
- FAKE testing namespace: https://fake.build/reference/fake-dotnet-testing.html
- FAKE Coverlet article: https://fake.build/articles/dotnet-testing-coverlet.html
- FAKE Trace guide: https://fake.build/guide/core-trace.html

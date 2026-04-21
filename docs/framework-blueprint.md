# Framework Blueprint

This document turns the research into an operational model.

It defines:

- feature classes
- evidence types
- obligations
- target mappings
- adoption layers

## Evidence Types

The framework should treat evidence as separate categories instead of one undifferentiated notion of "tests passed".

### 1. Planning Evidence

Artifacts:

- feature spec
- implementation plan
- task breakdown
- explicit verification design

Proves:

- the work is intentional
- scope is understood
- obligations were considered before implementation

### 2. Structural Evidence

Artifacts:

- `.fsi` files
- public API surface baselines
- contract-oriented checks

Proves:

- the public surface is explicit
- accidental API drift is visible

### 3. Semantic Evidence

Artifacts:

- semantic API tests
- behavior-focused assertions
- failure and edge-case assertions

Proves:

- the public surface behaves correctly
- public behavior is not merely present but meaningful

### 4. Usability Evidence

Artifacts:

- `scripts/prelude.fsx`
- numbered example scripts
- consumer smoke paths

Proves:

- the API can actually be used by a consumer
- the usage story is not hypothetical

### 5. Release Evidence

Artifacts:

- package verification
- docs generation
- packaged consumer validation

Proves:

- the deliverable is consumable outside the build tree

## Feature Classes

The framework should classify work before deciding what obligations apply.

### Internal-Only Change

Definition:

- no public API change
- no package-facing behavior change

Typical obligations:

- planning evidence if non-trivial
- normal tests

Usually not required:

- `.fsi` changes
- surface baselines
- examples
- package verification

### Public API Addition

Definition:

- new public types, modules, or callable surface

Required obligations:

- planning evidence
- `.fsi` updates
- surface baseline updates
- semantic API tests
- examples if consumer-facing
- package/docs review

### Public API Modification

Definition:

- behavioral or structural change to existing public surface

Required obligations:

- all public API addition obligations
- compatibility review
- migration notes when relevant

### Example Or Script Change

Definition:

- change to prelude, examples, or script-facing ergonomics

Required obligations:

- usability evidence
- example validation
- semantic review if usage semantics change

### Packaging / Docs / Release Change

Definition:

- package metadata, docs generation, or consumer-facing release changes

Required obligations:

- release evidence
- consumer or package validation as applicable

### Service Or Contract Change

Definition:

- gRPC, OpenAPI, or service contract changes

Required obligations:

- planning evidence
- explicit contract examples
- integration verification
- observability review

## Obligation Matrix

| Feature class | Planning | `.fsi` | Surface baseline | Semantic API tests | Examples | Pack/Docs | Consumer check |
|---|---|---|---|---|---|---|---|
| Internal-only | Usually | No | No | Contextual | No | No | No |
| Public API addition | Yes | Yes | Yes | Yes | Usually | Yes | Recommended |
| Public API modification | Yes | Yes | Yes | Yes | Usually | Yes | Recommended |
| Example/script change | Yes if non-trivial | Contextual | Contextual | Contextual | Yes | No | Optional |
| Packaging/docs/release | Yes if non-trivial | No | No | No | Optional | Yes | Yes when package behavior matters |
| Service/contract change | Yes | Contextual | Contextual | Contextual | Optional | Contextual | Yes |

## Triggered Vs Always-On Rules

### Always-On

These should always be present for non-trivial work:

- explicit feature intent
- verification approach
- traceability between plan and implementation
- observable failure expectations for operationally meaningful paths

### Triggered

These should activate only when the change class requires them:

- `.fsi` work for public-surface changes
- surface baselines for public-surface changes
- semantic API tests for public-surface changes
- examples for public usability changes
- package verification for release-facing changes
- consumer verification when packaged use or downstream consumption matters

This split is important. Without it, the framework becomes noisy and performative.

## Definition Of Semantic API Test

A semantic API test is not just a unit test near a public function.

It should prove one or more of:

- invariants promised by the API
- success semantics
- failure semantics
- edge-case semantics
- formatting or serialization guarantees
- consumer-observable side effects
- behavior promised by the specification or examples

It should not be considered sufficient merely because:

- the public symbol exists
- the return type matches
- the implementation compiles

## Target Matrix

The framework should map evidence to deterministic targets.

| Target | Main evidence type | Purpose |
|---|---|---|
| `Build` | Structural | compile and basic structural correctness |
| `Test` | Semantic/Internal | standard automated test suite |
| `Contracts` | Structural | enforce `.fsi` obligations and public-surface intent |
| `Surface` | Structural | generate or verify API baselines |
| `SemanticApi` | Semantic | prove public-surface behavior |
| `Examples` | Usability | verify prelude and example scripts |
| `Pack` | Release | verify package output and local consumption path |
| `Docs` | Release/Usability | verify docs generation and alignment |
| `Verify` | All required | aggregate merge-ready proof |

## Adoption Layers

The framework is easier to adopt in layers.

### Layer 1: Contracted Planning

- spec
- plan
- `.fsi` expectations

### Layer 2: Structural Discipline

- surface baselines
- explicit public-surface review

### Layer 3: Semantic Proof

- semantic API tests
- explicit failure semantics

### Layer 4: Usability Proof

- prelude
- examples
- consumer smoke paths

### Layer 5: Deterministic Orchestration

- FAKE targets
- aggregate `Verify`
- narrow repair-loop targets

### Layer 6: Delivery Discipline

- merge readiness contracts
- squash-merge policy
- release evidence

## Operator Dashboard Model

If the optional TUI is implemented, its primary dashboard should be a DAG view over normalized work items and verification obligations.

The DAG should:

- model dependency edges explicitly rather than infer order from document position
- show blockers and downstream impact in one screen
- let operators trace from a failing target or missing obligation back to the items preventing readiness

The initial node state model should be intentionally small:

- blocking nodes are red
- working nodes are green
- to-do nodes are white

This keeps the dashboard aligned with readiness triage instead of turning it into a full project-management system.

## Recommended v1 Focus

For a realistic first version, the blueprint suggests prioritizing:

1. `library` profile
2. planning evidence
3. `.fsi` + surface discipline
4. semantic API tests
5. FAKE `Build/Test/SemanticApi/Examples/Verify`

That is the smallest slice that still feels like a distinct framework.

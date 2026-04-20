# Operational Contracts

This document defines the key operational workflows the framework should eventually enforce.

## Repair Loop Contract

The local repair loop exists to keep iteration fast without weakening final merge discipline.

### Inputs

- changed modules
- affected `.fsi` files
- affected semantic API tests
- affected examples or prelude files

### Narrow Targets

The default narrow loop should prefer the smallest meaningful proof surface:

- `Test`
- `SemanticApi`
- `Examples`

Not every change should rerun full packaging or docs generation.

### Expected Flow

1. classify the change
2. identify affected public modules
3. identify changed or newly required `.fsi` files
4. identify required semantic test updates
5. run the narrowest relevant targets
6. fix failures
7. rerun narrow targets
8. escalate to `Verify` once local repair passes

### Dotnet Watch Position

`dotnet watch` fits here as a local trigger mechanism.

Recommended uses:

- `dotnet watch test`
- `dotnet watch --no-hot-reload test` when restart behavior is preferable
- watch loops around semantic test projects or focused projects

Recommended non-uses:

- as the final merge authority
- as a substitute for FAKE `Verify`
- as a requirement for all repos

### Success Condition

The repair loop succeeds when:

- narrow targets are green
- changed public-surface obligations are satisfied
- the feature is ready for full `Verify`

## Merge Readiness Contract

The framework should separate "implemented" from "merge ready".

### A feature is merge ready only if:

- planning evidence is complete
- structural evidence is complete
- semantic evidence is complete
- usability evidence is complete when applicable
- release evidence is complete when applicable
- no unresolved blockers remain from adversarial research or readiness review

### Merge Readiness Questions

Before squash merge, the framework should be able to answer:

- Was the feature class identified correctly?
- Were all triggered obligations handled?
- Did `.fsi` changes receive semantic API test coverage?
- Do examples still prove the current public API?
- Does `Verify` pass for the required targets?
- Are packaging/docs checks satisfied when relevant?

If any of these cannot be answered confidently, the feature is not merge ready.

## Public Surface Review Contract

Whenever public surface changes, the framework should require review of:

- the intended public contract
- the actual `.fsi` change
- surface baseline delta
- semantic API coverage
- examples and consumer impact

This review is not the same thing as a normal code review.

## Example Honesty Contract

Examples are not decorative.

They are acceptable only if they:

- run against the current code or packaged output
- represent real supported usage
- stay aligned with the public API contract

Broken or stale examples should be treated as framework defects.

## Consumer Readiness Contract

For package-facing features, the framework should eventually verify that:

- a consumer can reference the output package
- the public API is discoverable through `.fsi`
- examples still reflect real usage
- semantic behavior still matches expectations from the consumer side

This can initially be a smoke path and become stricter over time.

## Squash Merge Contract

When the project uses squash merges, the merge process should assume:

- the feature branch is complete
- the branch passed merge-readiness review
- the resulting single commit represents one coherent feature outcome

Squash merging should not be used to hide unresolved planning or verification gaps.

# Spec Kit for Opinionated Pure F# Projects

Research report on how to build a Spec Kit extension and/or preset for strict, opinionated pure F# development, including the role of FAKE as the preferred verification and execution substrate.

## Contents

- [constitutions/fsharp-streamlined-constitution.md](./constitutions/fsharp-streamlined-constitution.md)
- [docs/architecture.md](./docs/architecture.md)
- [docs/framework-blueprint.md](./docs/framework-blueprint.md)
- [docs/operational-contracts.md](./docs/operational-contracts.md)
- [docs/decisions.md](./docs/decisions.md)
- [spec-kit-fsharp-opinionated-report.md](./spec-kit-fsharp-opinionated-report.md)

## Summary

The report concludes that the strongest design is:

- a Spec Kit preset for constitution and artifact shaping
- a Spec Kit extension for F#-specific commands and hooks
- FAKE as the preferred strict-mode execution engine for verification, examples, docs, packaging, and test/fix loops
- an optional Spectre.Console TUI as an operator console over structured artifacts, repo state, and verification status

## Sources

Primary sources are listed in the report itself.

# Architecture

The Windows edition targets Windows 10 version 1809 or later and Windows 11 on x64 and ARM64.

## Core Shape

- Native C++20 semantic core.
- Static library output: `ash_core.lib`.
- Visual Studio/MSBuild project files under `windows/build/`.
- PowerShell build and test wrappers.
- No third-party runtime dependencies in the semantic core.

## Implemented Modules

- `StateModel`
- `RecoveryEngine`
- `TransitionRegistry`
- `Diagnostics`
- `RealmEncoder`
- `TopologyGenerator`
- `AxiomEvaluator`
- `GenerationPlanner`
- `ArtifactEmitter`

## Materialization Boundary

`GenerationPlanner` produces an inspectable in-memory plan. `ArtifactEmitter` consumes that plan and returns traceable artifact descriptors. The current semantic core does not write files.

## Release Boundary

The repository currently provides the semantic core and tests. Product UI, signed packaging, clean install validation, and final release approval remain open gates.

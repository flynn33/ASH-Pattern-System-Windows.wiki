# ASH Pattern System - Windows Edition

This wiki documents the Windows edition of the ASH Pattern System.

The Windows edition provides a native C++20 semantic core, Visual Studio/MSBuild project files, PowerShell build and test wrappers, conformance documentation, and release-readiness evidence for supported Windows desktop targets.

## Current Status

`NOT_SHIPPABLE`

The semantic core is implemented, but the Windows product still requires release evidence for Visual Studio/MSBuild release builds, packaging, signing, clean install validation, UI/accessibility validation after a product UI exists, SBOM/checksum artifacts, and final owner-controlled release approval.

## Key Pages

- [Architecture](Architecture)
- [Build and Test](Build-and-Test)
- [Conformance and Release Status](Conformance-and-Release-Status)

## Repository Areas

- `windows/src/` - C++20 semantic core implementation.
- `windows/build/` - Visual Studio solution, MSBuild project files, and PowerShell build wrapper.
- `windows/tests/` - C++ test harness and module tests.
- `windows/conformance/` - module mapping, verification plan, diagnostics plan, materialization boundary, deviation log, and acceptance judgment.
- `completion-evidence/` - current audit and release-readiness evidence.

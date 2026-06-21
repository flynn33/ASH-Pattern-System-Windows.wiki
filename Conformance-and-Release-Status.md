# Conformance And Release Status

## Semantic Coverage

The Windows edition maps all nine APS semantic modules to native C++ headers, implementations, and tests. The detailed mapping lives in `windows/conformance/module-mapping.md`.

## Verification Evidence

The verification plan is documented in `windows/conformance/verification-plan.md` and covers:

- 512-state normalization behavior;
- codeword set closure and transition behavior;
- diagnostic envelope validation and chain integrity;
- recovery, fallback, containment, and safe halt behavior;
- realm and orbit identity;
- topology generation;
- axiom evaluation;
- generation planning;
- artifact descriptor traceability.

## Current Judgment

`NOT_SHIPPABLE`

Release remains blocked by:

- MSVC/MSBuild release matrix evidence;
- Windows packaging and signing evidence;
- clean install, launch, upgrade, repair, and uninstall validation;
- product UI and accessibility validation;
- SBOM, checksums, release manifest, and final owner-controlled approvals.

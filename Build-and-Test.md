# Build And Test

## Prerequisites

- Windows 10 version 1809 or later, or Windows 11.
- Visual Studio 2022 or Build Tools for Visual Studio 2022 with the C++ workload.
- PowerShell 5.1 or PowerShell 7.

## Debug Build

```powershell
cd windows\build
.\build.ps1 -Configuration Debug -Platform x64 -Test
```

## Release Matrix

```powershell
cd windows\build
.\build.ps1 -Configuration Release -Platform x64 -Test
.\build.ps1 -Configuration Release -Platform ARM64 -Test
```

## Test Executables

- `ash-test-statemodel`
- `ash-test-transitionregistry`
- `ash-test-diagnostics`
- `ash-test-recoveryengine`
- `ash-test-completionmodules`

The PowerShell test runner executes all test binaries and exits with a nonzero status if any test fails.

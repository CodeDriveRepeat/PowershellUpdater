# PowerShell 7 Updater

This repository contains a local Windows updater script and a separate script intended to be imported as an Azure Automation PowerShell runbook.

## Files

- `powershellupdater.ps1`: checks the latest PowerShell GitHub release and installs the x64 MSI when the installed version differs. It requests elevation through UAC.
- `powershellupdaterrunbook.ps1`: performs the same check from an Automation runbook and writes progress to the runbook output stream.

Both scripts download and install software. Review the scripts and test on a non-production machine before using them broadly.

## Run locally

Requirements: Windows, network access to GitHub Releases, and permission to install software.

Open Windows PowerShell and run:

```powershell
.powershellupdater.ps1
```

Accept the UAC prompt to continue. The script installs the latest x64 MSI silently and may update the machine-wide PowerShell 7 installation.

## Use with Azure Automation

1. Create an Automation account with a Windows Hybrid Runbook Worker for the target machine. The runbook script reads and updates the worker's local PowerShell installation; a cloud sandbox does not update your workstation.
2. Import `powershellupdaterrunbook.ps1` as a PowerShell runbook and publish it.
3. Test it on a worker that can reach GitHub and install MSI packages.
4. Create and review a schedule in Azure Automation if recurring updates are desired.

The script itself does not create schedules or send logs to Log Analytics; Azure Automation owns scheduling and can be configured separately for diagnostic forwarding.

## License

See [LICENSE](LICENSE).

[View this repository on GitDiagram](https://gitdiagram.com/CodeDriveRepeat/PowershellUpdater)

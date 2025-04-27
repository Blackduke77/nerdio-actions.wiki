# 🛠 Best Practices for Script Creation

Follow these best practices when creating or submitting scripts for the Nerdio Actions repository.

---

## 📚 General Guidelines

- Keep scripts **modular**: each script should do one clear task.
- Use **Write-Output** for all status messages (for clean Nerdio Scripted Action logs).
- Always include **error handling** (`try/catch`) where possible.
- Use **parameters** (`param()`) instead of hardcoding values.
- Use **default values** for parameters when it makes sense (e.g., DriveLetter = "C").
- Keep scripts **idempotent**: re-running them should not cause errors.
- Scripts should work **without requiring manual user input**.

---

## 🖋 Script Documentation Standards

At the top of each `.ps1` script, include a standard documentation block:

```powershell
<#
.SYNOPSIS
Brief summary of what the script does.

.DESCRIPTION
A detailed explanation of the script's purpose and behavior.

.PARAMETER <ParameterName>
Description of each parameter.

.NOTES
- Execution Context: System
- Intended for use in Nerdio Manager for Enterprise (NME) or MSP (NMM).
#>

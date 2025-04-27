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
```

✅ This improves script readability and helps others understand usage quickly.

---

## 🛠 Nerdio Scripted Actions Setup Tips

When uploading scripts to Nerdio Manager:

| Setting | Recommendation |
|:--------|:----------------|
| Execution Context | **System** (unless user context is absolutely needed) |
| Operating System | Windows |
| Has Parameters | Yes/No depending on script |
| Enable Logging | Use Write-Output for internal logging |

---

## 🔥 Common Patterns to Use

- Use `Get-Partition`, `Resize-Partition`, and `Get-Volume` for disk management tasks.
- Use `New-GPRegistryValue`, `Set-ItemProperty`, or `Get-ItemProperty` for registry-based tweaks.
- Use `Test-Path` before modifying or deleting any files or folders.
- Use `Write-Output` for all messages instead of `Write-Host`.
- Use `ErrorAction Stop` on critical cmdlets to allow `try/catch` blocks to catch errors properly.

---

## 🚫 Things to Avoid

- ❌ Do not use `Write-Host` — Nerdio Scripted Actions will not capture it in logs.
- ❌ Avoid hardcoding values unless absolutely necessary.
- ❌ Do not assume Administrator privileges — always run in System context if needed.
- ❌ Avoid making destructive changes (like deleting files/folders) without appropriate checks and balances.
- ❌ Avoid using Azure-specific modules unless the script is very clearly labeled and intended for Azure resources.

---

## ✍️ Contributing Notes

- Test all scripts in a **lab environment** before contributing.
- Match the existing **folder structure**:
  - `tweaks/`
  - `applications/`
  - `optimise/`
  - `azure-runbooks/`
- Add a corresponding `INSTRUCTIONS.md` file if the script is complex or needs special usage notes.
- Update the category `README.md` to list your script under "Available Scripts" after adding it.
- Write clean commit messages, for example:
  ```
  Add: Enable Entra Authentication for RDP script
  Docs: Add Instructions.md for Extend Disk Partition
  Fix: Correct parameter handling in Extend Disk Partition script
  ```

---

# ✍️ How to Submit a New Script

This guide explains how to contribute a new Scripted Action script to the Nerdio Actions repository.

---

## 🛠 Contribution Process

1. **Fork the Repository**

   - Click the **Fork** button at the top right of the repository page.
   - This creates a copy of the repository under your own GitHub account.

2. **Create a New Branch**

   - Always create a new branch for your changes.
   - Naming convention:
     ```
     feature/<short-description>
     ```
   - Example:
     ```
     feature/extend-disk-partition
     ```

3. **Add Your Script**

   - Place your `.ps1` script into the correct folder:
     - `tweaks/`
     - `applications/`
     - `optimise/`
     - `azure-runbooks/`
   - Follow the [Best Practices for Script Creation](https://github.com/Blackduke77/nerdio-actions/wiki/Best-Practices-for-Script-Creation).

4. **Create Documentation**

   - Update the appropriate `README.md` in the script's folder (under Available Scripts).
   - Create an `INSTRUCTIONS.md` file for the script if it is complex or has parameters.
   - Follow the [Standard Instructions Template](https://github.com/Blackduke77/nerdio-actions/wiki/Standard-Instructions-Template).

5. **Commit Changes**

   - Use clear and professional commit messages.
   - Example commit messages:
     ```
     Add: Extend Disk Partition script
     Docs: Add Instructions.md for Extend Disk Partition
     Fix: Correct minimum size logic in Extend Disk Partition
     ```

6. **Push and Create a Pull Request (PR)**

   - Push your branch to your fork.
   - Open a Pull Request (PR) against the `main` branch of the original Nerdio Actions repository.
   - In the PR description:
     - Briefly explain what the script does.
     - List any parameters it uses.
     - Confirm it follows repository standards.

---

## 📋 Checklist Before Submitting

- [ ] Script uses `Write-Output` for logging.
- [ ] Script uses `param()` for parameters with defaults where appropriate.
- [ ] Script includes a `.SYNOPSIS`, `.DESCRIPTION`, and `.PARAMETER` block at the top.
- [ ] Error handling (`try/catch`) is implemented where needed.
- [ ] Appropriate folder and README.md are updated.
- [ ] An `INSTRUCTIONS.md` is added if necessary.

---

## 🤝 Code Review and Merge

- All Pull Requests (PRs) will be reviewed for:
  - Code quality
  - Proper logging and error handling
  - Correct folder placement
  - Clear documentation
- After approval, the PR will be merged into the main branch.

---

## 🧠 Notes

- Keep scripts modular and focused.
- Follow the repo style guide for naming and documentation.
- Help maintain a clean, high-quality library of Nerdio Scripted Actions.

---

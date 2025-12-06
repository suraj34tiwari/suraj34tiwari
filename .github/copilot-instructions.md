**Purpose**
: Provide succinct, actionable guidance to an AI coding agent so it can be immediately productive in this repository.

**Repository Snapshot**
- **Root files**: `README.md` — this repo is currently a minimal GitHub-profile repo (single README). Treat the repo as small and mutable.
- **Branch**: `main` — assume work will be opened on feature branches and PRs created against `main`.

**Big Picture / Architecture**
- **What to expect**: There are no obvious services, modules, or frameworks present. The repo currently contains only the profile `README.md`. When new components are added, prefer small, focused changes and add tests.

**Developer Workflows & Build**
- **VS Code Tasks**: The workspace defines a `build` task that runs `msbuild`. Use the VS Code task named `build` or run `msbuild` directly when asked to build.
- **Command example**: `msbuild /property:GenerateFullPaths=true /t:build /consoleloggerparameters:NoSummary`
- **Dev container / Environment**: The workspace devcontainer runs on `Ubuntu 24.04.3 LTS`. Keep shell commands compatible with `bash`.

**Conventions & Patterns (project-specific)**
- **Small-scope edits**: Because this repo is minimal, keep changes minimal and well-scoped (single responsibility per PR).
- **File references**: When referring to repo files, always use the relative path (for example, `README.md`, `.github/copilot-instructions.md`).

**Integration Points & External Dependencies**
- None discovered in the current tree. If new integrations (APIs, cloud services, packages) are added, document them in `README.md` and reference credentials/config locations.

**When you need more context**
- If a task requires running or testing code that is not present, ask the human for:
  - missing files or a description of the intended component
  - target framework/runtime and any CI details

**Edit / PR Guidance for AI agents**
- Create small PRs with clear titles and descriptions referencing the issue or user request.
- Include a short testing checklist in the PR description when adding executable code (how to run, expected results).

**If you modify the repo structure**
- Update this file (`.github/copilot-instructions.md`) and the `README.md` to explain the new layout and build/test steps.

**Contact / Next steps**
- If something in the instructions is unclear or you expect other patterns (language/framework), ask the repo owner for examples or a target roadmap.

---
If you'd like, I can: (a) run a repo scan again after you add more files, or (b) expand this file with examples for a specific language/framework you plan to add. Which do you prefer?

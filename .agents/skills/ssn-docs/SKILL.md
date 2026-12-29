---
name: ssn-docs
description: Technical GitHub README documentation authoring and synchronization by repository archetype using fact-verified claims, plain English, zero hype copy, accurate commands, and clean relative links.
license: MIT
---

# SSN Documentation Craft

Use this skill when creating, redesigning, or synchronizing `README.md` or localized `README.*.md` files.

## 1. Ground Rules

- Every claim, command, flag, directory path, and feature must match the current repository files and verified tool output.
- Write plain, concise English. Omit marketing superlatives, inflated adjectives, unverified benchmarks, and vague promises.
- Keep navigation readable: short sections, scannable tables for reference data, and copy-pasteable commands without hidden prerequisites.
- Use relative links for repository files and confirm every linked path exists before finishing.

## 2. Select Repository Archetype

Choose the minimal structure matching the repository:

### A. Template or Starter Repository
1. One-sentence purpose statement and what is included
2. Requirements (exact runtime versions, zero-dependency guarantees if true)
3. Quick start (clone/init, first verification command)
4. Directory layout (real top-level paths only)
5. Governance and customization workflow
6. Verification commands table
7. License

### B. CLI Tool or Package
1. Purpose and core problem solved
2. Requirements and install/invocation command
3. Usage examples with real flags and expected output
4. Configuration options and environment variables
5. Exit codes and error handling
6. Testing and contributing notes
7. License

### C. Application or Service
1. Overview and architecture summary
2. Prerequisites and local setup
3. Configuration reference (env var names only, never secret values)
4. Run, build, and test commands
5. Deployment and operations notes
6. License

### D. Library or SDK
1. Purpose and API design scope
2. Installation and runtime requirements
3. Minimal runnable example
4. Exported API summary table
5. Error semantics and compatibility policy
6. License

## 3. Sync Checklist

When updating an existing `README.md`:

- Compare documented scripts, flags, and file trees directly against the repo.
- Remove references to deleted tools, renamed directories, or unused packages.
- Verify no internal draft notes, personal filesystem paths, or placeholder values remain.
- Run Markdown link verification (`blood run --read-only-store ssn_tools.worktree.main -- --strict`) after editing.

---
name: ssn-dev
description: Engineering workflow for repository mapping, proportional L0-L3 planning, Socratic frontier interviews, architecture seam auditing, TDD red-green-refactor, scientific root-cause debugging, brownfield onboarding with ssn-spec-miner, contract-first interfaces, blast-radius diff review, worktree merge-tree conflict boards, and skill routing evaluation.
license: MIT
---

# SSN Engineering Workflow

Use this skill for code changes, refactors, bug diagnosis, brownfield onboarding, architecture seam audits, pure-state prototyping, diff reviews, and multi-worktree coordination.

## 1. Repository Orientation & Ubiquitous Domain Language

Start read-only before changing files:

```bash
blood run --read-only-store ssn_tools.repo_map.main -- --json
blood run --read-only-store ssn_tools.seam.main -- --strict
```

- **Brownfield Onboarding:** Pair `ssn-spec-miner` with `ssn_tools.repo_map.main` and `ssn_tools.seam.main` to extract live entrypoints, dependency seams, and runtime invariants before populating `.ai/01-architecture.md` through `.ai/05-patterns.md`.
- **Domain Glossary & Rejected-Scope Ledger:** Read `.ai/06-domain-glossary.md` (when present) plus `.ai/01-architecture.md` and `.ai/04-decisions.md`. Enforce canonical domain terms consistently (avoiding listed synonyms), check the Rejected-Scope Ledger before proposing previously ruled-out features, and record ADRs in `.ai/04-decisions.md` only when a choice is **hard to reverse**, **non-obvious without context**, and **born of a genuine trade-off** (pruning superseded ADRs when code moves on).

## 2. Proportional L0-L3 Planning & Socratic Frontier Interviews

Scale planning ceremony to blast radius:

- **L0 Discovery (read-only):** Answer questions, trace call paths, and cite exact files and line numbers without mutating disk.
- **L1 Local Change:** Single module, settled contract, low risk. State the edit and verification command inline.
- **L2 Multi-File Feature or Fix:** Run a **Socratic Frontier Interview** whenever trade-offs branch: look up all codebase facts autonomously first (`ssn-explorer`), then ask only the unblocked human decision frontier in one round (attaching a recommended default to each question). Once aligned, decompose work into end-to-end **tracer-bullet vertical slices** with explicit `blocked_by` DAG edges.
- **L3 Architectural or Wide Refactor:** Evaluate candidate module seams via `ssn-architect` (3-constraint parallel interface competition). If a risky state machine or UI layout is hard to judge on paper, build a throwaway **Pure-State HTML Prototype** and inspect it in `ssn-canvas` before committing production interfaces. Route wide cross-codebase renames or signature changes through **Expand -> Batched Migrate -> Contract** so CI stays green at every step.

## 3. Deep Modules & Contract-First Seams

Design deep modules that hide substantial complexity behind narrow public entrypoints (`<= 240` lines per `.blood` file without fragmenting into shallow pass-through wrappers). External callers and tests must cross public namespaces rather than private `priv` internals. Verify cycle freedom, hub/concentration metrics, and `.ai/02-blackbox-rules.md` layer rules with `blood run --read-only-store ssn_tools.seam.main -- --strict`.

## 4. Public-Seam TDD & 5-Gate Scientific Bug Diagnosis

1. **Vertical-Slice TDD:** Confirm the public seam under test first. Execute one slice at a time (`Red -> Green -> Refactor`), asserting independent expected values through public interfaces using `provide { std.sys.MemFs } { ... }` for deterministic I/O.
2. **5-Gate Scientific Bug Loop (for hard bugs, flakes, and regressions):**
   - **Gate 1 (Observed Red Command):** Refuse to theorize or patch until one fast, deterministic command (`blood test pkg/<name>`) reproduces the exact symptom red.
   - **Gate 2 (Load-Bearing Minimization):** Strip inputs, config, and steps one by one until removing any remaining element turns the loop green.
   - **Gate 3 (Ranked Falsifiable Predictions):** State 3 to 5 ranked hypotheses.
   - **Gate 4 (Single-Variable Tagged Probes):** Test one variable at a time using grep-removable diagnostic prefixes (or `git bisect run`), and strip all temporary diagnostic probes before committing.
   - **Gate 5 (Public-Seam Lock):** Convert the minimal repro into a permanent test at the public seam; if no clean seam exists to lock the defect down, surface that missing seam as an architectural finding.

## 5. Dual-Axis Diff Review, Worktrees, Routing & Environment Retro

Run repo-pinned checks and blast-radius diff review fresh in the current turn:

```bash
blood run --read-only-store ssn_tools.diff_review.main -- --staged --strict
blood run --read-only-store ssn_tools.worktree.main -- --board --strict
blood run --read-only-store ssn_tools.routing.main
```

- **Dual-Axis Review (`ssn-code-reviewer`):** Keep **Axis 1 (Spec & Scope Conformance)** and **Axis 2 (Standards, Seams & Failure Safety)** separate without cross-ranking, and keep `>= 0.8` skeptic verification on blocking findings.
- **Delegation Completion Contract:** Any delegating agent owns collection, verification, and synthesis—subagent reports must cite modified files, fresh command outputs, open risks, and interface changes.
- **Post-Session Environment Retro:** When an agent hits recurring friction or makes a mechanical slip, convert mechanical rules into deterministic checks (`ssn.gov.main`, `ssn_tools.seam.main`, or `*_tests.blood`) rather than bloating `AGENTS.md`.

## Companion Tools and References

- [workflows.md](./references/workflows.md) - L0-L3 matrix, Socratic frontier protocol, 5-gate bug loop, expand-contract refactors, prototyping, and environment retro
- `blood run --read-only-store ssn_tools.repo_map.main` - Read-only topology, manifests, and CI step mapper
- `blood run --read-only-store ssn_tools.seam.main -- --strict` - Tarjan SCC cycle, entrypoint-leak, hub/concentration, and blackbox layer auditor
- `blood run --read-only-store ssn_tools.diff_review.main -- --staged --strict` - High-risk, size, blast-radius, and diff reviewer
- `blood run --read-only-store ssn_tools.worktree.main -- --board --strict` - Repo link audit and zero-touch merge-tree worktree board
- `blood run --read-only-store ssn_tools.routing.main` - BM25F plus hashed char n-gram RRF skill routing evaluator

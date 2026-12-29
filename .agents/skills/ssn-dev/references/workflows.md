# SSN Development Reference Workflows

Companion playbook for `ssn-dev`.

## 1. L0-L3 Proportional Planning Matrix

| Level | Scope | Required Pre-Edit Alignment | Verification Gate |
| --- | --- | --- | --- |
| **L0** | Read-only trace, audit, research | State question and target modules | Cite exact files, lines, and command outputs |
| **L1** | Single-module localized fix | 1-2 line contract summary inline | Targeted `blood test pkg/<name>` plus `ssn.gov.main` |
| **L2** | Multi-file feature, fix, or refactor | Socratic frontier check + tracer-bullet slice DAG | `blood test --all-reaching`, `ssn_tools.diff_review.main`, and `ssn_tools.seam.main` |
| **L3** | Architecture, schema, or wide refactor | 3-constraint seam competition, ADR, migration plan | Full suite, strict seam/diff review, and `.ai/` sync |

## 2. Socratic Frontier Interview Protocol (`init` & `L2`/`L3`)

1. **Fact Lookup First:** Never ask the user a factual question the repository already answers. Dispatch `ssn-explorer` or run `blood run --read-only-store ssn_tools.repo_map.main` first.
2. **Unblocked Decision Frontier:** Map open design choices as a dependency tree. Ask **only** the unblocked frontier questions in the current round—defer dependent sub-questions until their parent decision lands.
3. **Recommended Default Per Question:** Pair every numbered question with a concrete recommended answer so a single confirmation resolves the default path.
4. **Inline Domain & ADR Capture:** As terms and irreversible trade-offs settle, update `.ai/06-domain-glossary.md` (canonical terms + disallowed synonyms + rejected-scope ledger) and `.ai/04-decisions.md` (only when hard to reverse, non-obvious, and a real trade-off).

## 3. Brownfield Onboarding Protocol

1. Run `blood run --read-only-store ssn_tools.repo_map.main -- --json` and `blood run --read-only-store ssn_tools.seam.main -- --json`.
2. Dispatch `ssn-spec-miner` (read-only) to extract `[REQ-XXX]` (`WHEN -> THEN`) behaviors and `[BB-XXX]` invariants anchored to source and test files.
3. Populate `.ai/01-architecture.md` through `.ai/05-patterns.md` (plus `.ai/06-domain-glossary.md` when `--role architect` is active) strictly from verified facts, flagging untested critical paths explicitly.

## 4. Tracer-Bullet Slicing vs Expand-Contract Wide Refactors

- **Default (Tracer-Bullet Vertical Slices):** Cut narrow, end-to-end slices through schema, domain logic, interface/UI, and public-seam tests so each slice is independently verifiable within one context window and declares its `blocked_by` prerequisites.
- **Wide-Refactor Exception (Expand -> Batched Migrate -> Contract):** When renaming or retyping a high-fan-in symbol whose blast radius spans many modules:
  1. **Expand:** Introduce the new interface or field alongside the legacy form while keeping callers green.
  2. **Batched Migrate:** Migrate call sites in bounded, independently green batches.
  3. **Contract:** Remove the legacy form only after zero callers remain and `blood test --all-reaching` passes.

## 5. Pure-State HTML & Variant Prototyping (`ssn-canvas`)

When business state transitions or UI hierarchy cannot be settled reliably in prose:
- **Logic / State Prototype:** Author a pure, DOM-free state reducer or state machine inside a standalone offline HTML harness (zero external CDNs) with domain-language action buttons and guided scenario tabs, then review it interactively in `ssn-canvas`. Lift only the validated pure reducer into production.
- **UI Structural Prototype:** Compare 2 to 3 structurally distinct layouts aligned with `UX.md` and `DESIGN.md`.

## 6. Five-Gate Scientific Bug Diagnosis & Regression Bisect

1. **Red Signal Gate:** Construct and run one fast command (`blood test pkg/<name>`, CLI fixture, or `git bisect run`) that fails deterministically on the exact reported symptom.
2. **Minimize:** Remove non-essential inputs one at a time until every remaining element is load-bearing.
3. **Hypothesize (3-5 Ranked):** Formulate 3 to 5 falsifiable predictions before instrumenting code.
4. **Single-Variable Probes:** Instrument one boundary at a time with a unique diagnostic prefix (or use `git bisect start HEAD <good-ref> && git bisect run <cmd>`), then remove all temporary probes before committing.
5. **Seam Regression Lock:** Turn the minimal repro into a public-seam test before or alongside the fix; if no public seam can exercise the bug realistically, report the shallow/coupled seam as an architectural defect.

## 7. Post-Green Simplify Pass & Environment Retro

1. **Simplify:** Flatten unnecessary nesting, delete dead exports, keep cohesive `.blood` modules `<= 240` lines without creating shallow pass-through wrappers, and re-run tests + `blood run --read-only-store ssn_tools.diff_review.main -- --strict`.
2. **Environment Retro:** After sessions that hit friction, promote mechanical checks into `ssn.gov.main`, `ssn_tools.seam.main`, or `*_tests.blood`; keep `AGENTS.md` concise, positively phrased, and pointer-driven.

---
role: architect
version: "1.0"
status: active
---

# 06 — Domain Glossary & Architecture Contract

Defines bounded contexts, canonical terminology, seam rules, and explicit non-goals for `SolidStateNetwork/ux.md`.

## 1. Bounded Contexts & Ownership

- **Specification & Schema (`docs/spec.md`, `schema/ux-md.schema.json`, `examples/`):** Canonical definition of the `UX.md` v1.0 hybrid format (YAML frontmatter + 12 ordered Markdown sections) and 5 reference archetype blueprints.
- **Pure UX Core (`pkg/ux_core/`):** Zero-capability (`caps: []`) frontmatter parser, section parser, 12 document linter rules, 5 archetypes, 8 product presets, pure Blood layout primitive scaffold generator, offline preview HTML renderer, and document diff engine.
- **UX Host Adapter (`pkg/ux/`):** CLI (`ux.cli.main`), stdio MCP server (`ux.mcp.main`: 6 tools, 2 resources), Blood UI stack/route extractor, `--check-code` Blood rule scanner, scaffold writer, and static showcase builder (`ux.showcase.main`).
- **Pure SSN Core (`pkg/ssn_core/`):** Zero-capability (`caps: []`) Unicode/CJK safety, 15 secret detectors, personal-path scanner, strict YAML/JSON duplicate-key parsers, role contract validator, shell guard, Tarjan SCC seam auditor, BM25F+RRF routing evaluator, offline SVG diagram compiler, and WCAG/SEO analyzer.
- **SSN Host & Governance (`pkg/ssn/`):** Governance merge gate (`ssn.gov.main`), 6-harness Blood compiler (`ssn.init.main`), `bsqlite` FTS5/WAL memory MCP (`ssn.memory_mcp.main`), and `PreToolUse` / lifecycle hooks.
- **SSN Engineering Tools (`pkg/ssn_tools/`):** Standalone Blood CLIs for `seam`, `repo_map`, `diff_review`, `worktree`, `routing`, `deps_ci`, `pr_merge`, `canvas`, and `visual_audit`.
- **CI Integration (`action.yml`, `.github/workflows/`):** Composite Action wrapper around `blood run --frozen ux.cli.main -- validate` and SHA-pinned GitHub Actions workflows installing SHA-256-verified Blood `v0.0.26`.

## 2. Canonical Domain Terms & Avoided Synonyms

| Canonical term | Definition | Avoided synonym(s) |
| :--- | :--- | :--- |
| **`UX.md` v1.0** | Hybrid structural UI/UX specification pairing YAML frontmatter with 12 ordered sections (`0..11`). | Wireframe doc, UI notes |
| **Skin vs. Skeleton** | Separation between visual tokens (`DESIGN.md` v2 = skin) and spatial/interaction contracts (`UX.md` = skeleton). | Theme doc, style guide |
| **Page Archetype** | Reusable named screen blueprint defined in Section 3 (`### Archetype: <ID>`) referenced by routes in Section 4. | Template page, layout variant |
| **Shell Budget** | Mathematical proof that `left_nav_px + right_panel_px + outer_padding_px + content_min_px <= desktop_viewport` (or valid `collapse_priority`). | Grid size, screen fit |
| **4-State Matrix** | Mandatory Section 6 contract covering `Loading`, `Empty`, `Error`, and `Populated` states per view. | Edge cases, fallback states |
| **Layout Primitives** | Pure `caps: []` Blood modules (`ux_tokens.blood`, `app_shell.blood`, `page_header.blood`, `page_section.blood`, `data_state_boundary.blood`) enforced by `missing-layout-primitive`. | Container divs, wrapper helpers |
| **Product Preset** | CLI alias (`--preset linear`, `stripe-dashboard`, etc.) mapping to one of the 5 core archetypes. | Theme preset, starter kit |
| **Ghost Control** | Interactive element lacking a real handler or route (`on_click` `.Noop`, `=> {}`, `href="#"`, `javascript:void(0)`). | Placeholder button, dummy link |
| **Pure Core** | Blood workspace package declaring `caps: []` with zero host I/O effects. | Helper lib, utils package |

## 3. Layer & Entrypoint Seam Rules

- `ux-core` (`pkg/ux_core/**`) and `ssn-core` (`pkg/ssn_core/**`) declare `Allowed: none` and `caps: []`.
- `ux-host` (`pkg/ux/**`) depends only on `ux-core` (and locked `.Blood` stdlib/companion packages).
- `ssn-host` (`pkg/ssn/**`) depends only on `ssn-core` and `ux-core` (plus `bsqlite` direct-edge `caps: [.Clock, .Fs, .Stdio]`).
- `ssn-tools` (`pkg/ssn_tools/**`) depends only on `ssn-core`.
- Cross-layer calls happen in-process via explicit Blood namespaces and `pub` interfaces.
- `action.yml` installs SHA-256-verified Blood `v0.0.26` and runs `blood run --frozen ux.cli.main -- validate`.

## 4. Rejected-Scope & Non-Goals Ledger

- **No non-Blood runtimes:** Alternative language toolchains, interpreted runtimes, and external UI frameworks are excluded from this workspace.
- **No external visual/design frameworks bundled:** `UX.md` governs structure and interaction contracts, not component libraries or external CSS frameworks.
- **No undocumented FFI grants:** Only the audited 10-callback `diff` package grant recorded in ADR-003 is permitted; unapproved `allow_ffi: true` edges are rejected.
- **No remote package runners in MCP configs:** Mutable remote runners and hosted third-party MCP endpoints are rejected for project-local configs.
- **No unbundled extra skills:** Extra domain skills outside the 8 bundled SolidStateNetwork skills are excluded from this repository.
- **No destructive or bypassable safety hooks:** Disabling or altering `.agents/hooks.json` or `pkg/ssn/pre_tool.blood` is explicitly rejected.

# AGENTS.md — SolidStateNetwork/ux.md

Governance, engineering workflow, and public contract rules for AI coding agents working in `SolidStateNetwork/ux.md`.

## 1. Repository Identity & Native Blood Workspace Rule

- **Purpose:** `UX.md` v1.0 structural UI/UX specification, native Blood CLI (`ux.cli.main`), stdio MCP server (`ux.mcp.main`), GitHub Composite Action (`action.yml`), JSON Schema Draft 2020-12 (`schema/ux-md.schema.json`), offline showcase builder (`ux.showcase.main`), and installable agent skill (`skills/ux-md-generator/`).
- **Runtime:** Native Blood `v0.0.26` pinned in `workspace.blood` and locked in `package.lock` (5 workspace packages: `pkg/ux_core`, `pkg/ux`, `pkg/ssn_core`, `pkg/ssn`, `pkg/ssn_tools`).
- **Dependencies:** 9 locked `.Blood` stdlib/companion packages (`ansi`, `yaml`, `regex`, `md`, `html`, `diff`, `mcp`, `jsonrpc`, `bsqlite`). Pure core packages (`pkg/ux_core`, `pkg/ssn_core`) declare `caps: []`.
- **Language:** 100% English in all repository files, comments, commit messages, and documentation.
- **Paths:** Never write personal filesystem paths into repository files. Always use repository-relative paths.
- **Safety hooks:** Never modify, disable, or bypass `.agents/hooks.json` or `pkg/ssn/pre_tool.blood`. Never run destructive cleanup commands (`git reset --hard`, `git clean -fd`, `rm -rf .`).

## 2. Memory Bank (`.ai/`)

Read the relevant file before changing contracts, architecture, or governance:

- [`.ai/01-architecture.md`](.ai/01-architecture.md) — 5-package Blood workspace, module map, and 4 public blackbox contracts
- [`.ai/02-blackbox-rules.md`](.ai/02-blackbox-rules.md) — Stable interfaces, capability isolation, and layer/entrypoint rules
- [`.ai/03-roadmap.md`](.ai/03-roadmap.md) — Current baseline and planned milestones
- [`.ai/04-decisions.md`](.ai/04-decisions.md) — Architectural decision records (ADRs) including `diff` FFI callbacks
- [`.ai/05-patterns.md`](.ai/05-patterns.md) — Recurring Blood `v0.0.26`, effect, CLI, MCP, and testing conventions
- [`.ai/06-domain-glossary.md`](.ai/06-domain-glossary.md) — Bounded contexts, canonical terms, seam rules, and non-goals

## 3. Bundled Skills & Subagents

Use only the 8 bundled SolidStateNetwork skills under `.agents/skills/`:

- `ssn-dev` — Architecture seam auditing (`ssn_tools.seam.main`), repo mapping, routing eval, and test hygiene
- `ssn-ship` — Pre-release checks, PR summaries, and `Two-Way Door` / `One-Way Door` review framing
- `ssn-security` — Dependency and CI auditing (`ssn_tools.deps_ci.main`), workflow hardening, and secret hygiene
- `ssn-design` — Visual token and `DESIGN.md` v2 structural alignment
- `ssn-ux` — `UX.md` v1.0 specification validation (`ux.cli.main -- validate`) and interaction review
- `ssn-visual-audit` — Layout, contrast, and responsive geometry inspection (`ssn_tools.visual_audit.main`)
- `ssn-canvas` — Offline SVG architecture diagram and wireframe rendering (`ssn_tools.canvas.main`)
- `ssn-docs` — Documentation accuracy, link checking, and concise technical writing

Project-local MCP servers are configured in `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, and `opencode.json`:

- `ssn-memory` — Local `bsqlite` FTS5/WAL memory MCP (`blood run --read-only-store ssn.memory_mcp.main`)
- `ux-md` — Local `UX.md` v1.0 MCP server (`blood run --read-only-store ux.mcp.main`: 6 tools, 2 resources)

## 4. UI & UX Architecture Contract

- **Canonical specification:** 12 ordered sections (`0..11`) backed by YAML frontmatter schema [`schema/ux-md.schema.json`](schema/ux-md.schema.json) (Draft 2020-12) and [`docs/spec.md`](docs/spec.md).
- **Public entrypoints (preserve CLI flags, stdout/stderr, JSON outputs, and exit codes):**
  - CLI: `blood run ux.cli.main -- <cmd>` (`init`, `extract`, `generate`, `validate`, `scaffold`, `preview`, `diff`, `mcp`)
  - MCP server: `blood run --read-only-store ux.mcp.main` (`ux_extract`, `ux_generate`, `ux_validate`, `ux_scaffold`, `ux_preview`, `ux_diff` + spec/schema resources)
  - Composite Action: [`action.yml`](action.yml) invoking `blood run --frozen ux.cli.main -- validate`
  - Schema: [`schema/ux-md.schema.json`](schema/ux-md.schema.json)
- **Layout primitives:** Pure `caps: []` Blood modules scaffolded from `UX.md`: `ux_tokens.blood`, `app_shell.blood`, `page_header.blood`, `page_section.blood`, `data_state_boundary.blood`.
- **Stack rules:** Follow [`.agents/stacks/blood.md`](.agents/stacks/blood.md) for zero-RC 24B ownership, `//` comments, explicit `pub`/`priv`, `fails { Error }`, and least-privilege `caps`.
- **Change discipline:** Whenever modifying UI/UX rules, presets, or archetypes, validate all 5 blueprints under `examples/*/UX.md` with `--strict` and rebuild the showcase (`blood run --read-only-store ux.showcase.main`).

## 5. Dev profile

- quick-test: `blood run --read-only-store ssn.gov.main`
- full-test: `blood test --all-reaching`
- merge-gate: `blood run --read-only-store ssn.gov.main`
- high-risk: `workspace.blood`, `pkg/ssn/gov.blood`, `pkg/ssn/init_project.blood`, `.agents/hooks.json`, `.ai/06-roe-scope.md`, `.github/workflows/**`, `action.yml`, `schema/ux-md.schema.json`
- file-limit: `240`

## 6. Verification Checklist Before Finishing

1. Run `blood check` and `blood lint`.
2. Run `blood test --all-reaching`.
3. Run `blood run --read-only-store ssn.gov.main` (0 errors).
4. Run `blood run --read-only-store ssn_tools.seam.main -- --strict`, `blood run --read-only-store ssn_tools.routing.main`, and `blood run --read-only-store ssn_tools.deps_ci.main -- --strict`.
5. Validate all 5 `examples/*/UX.md` blueprints with `blood run --read-only-store ux.cli.main -- validate <file> --strict`.
6. Keep every `.blood` file modular and within `file-limit` (`240` lines).

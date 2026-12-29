# UX.md

<p align="center">
  <img src="./assets/hero.svg?v=2" alt="UX.md: Structural UI/UX specification, Native Blood CLI linter, MCP server, and AI agent skill" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/SolidStateNetwork/ux.md/actions/workflows/validate.yml"><img src="https://github.com/SolidStateNetwork/ux.md/actions/workflows/validate.yml/badge.svg" alt="UX.md Spec & Linter CI" /></a>
  <a href="docs/spec.md"><img src="https://img.shields.io/badge/Specification-v1.0-0284c7" alt="Spec v1.0" /></a>
  <a href="schema/ux-md.schema.json"><img src="https://img.shields.io/badge/JSON_Schema-2020--12-0369a1" alt="JSON Schema Draft 2020-12" /></a>
  <a href="skills/ux-md-generator/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-ux--md--generator-0f172a" alt="Agent Skill" /></a>
  <a href="pkg/ux/mcp_server.blood"><img src="https://img.shields.io/badge/MCP_Server-stdio-0369a1" alt="MCP Server" /></a>
  <a href="llms.txt"><img src="https://img.shields.io/badge/llms.txt-ready-1e293b" alt="llms.txt" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-334155" alt="MIT License" /></a>
</p>

`UX.md` is a structural UI/UX format specification, Native Blood `v0.0.26` CLI toolkit (`init`, `extract`, `generate`, `validate`, `scaffold`, `preview`, `diff`, `mcp`), Model Context Protocol (MCP) server, GitHub Composite Action, and installable AI agent skill.

While `AGENTS.md` defines engineering rules and `DESIGN.md` defines visual tokens (the skin), `UX.md` defines the application skeleton and interaction contracts: app shells, viewport budget math, scroll and z-index ownership, page archetypes, route reachability graphs, URL state persistence, 4-state view matrices, and mandatory pure Blood layout primitives.

---

## Why `UX.md` exists (skin vs. skeleton)

Giving an AI coding agent a `DESIGN.md` ensures every screen uses the right colors, fonts, and border radii. Across multi-session prompts, however, the interface still fractures structurally:

- **Session 1** builds `/issues` with a `1280px` container, places `+ New Issue` in the top-right header, edits items in a right-hand slide-over drawer, and renders a geometry-matched skeleton loader.
- **Session 2** builds `/cycles` with an `896px` container, places the creation button underneath the table, opens a centered modal for an 8-field form, and renders plain `"Loading..."` text.
- **Session 3** omits empty and error states, stores active filters only in ephemeral memory (so pressing `F5` or Browser `Back` resets the screen), and leaves an `Export` button wired to a `.Noop` handler.

| File standard | Role | What it governs |
| :--- | :--- | :--- |
| **`AGENTS.md`** | **Brain & governance** | Module boundaries, build and test commands, capability grants, security constraints |
| **`DESIGN.md`** | **Skin & visual tokens** | Color palette, typography scale, border radii, shadows, spacing units |
| **`UX.md`** | **Skeleton & behavior** | App shell geometry, page archetypes, route graph, modal vs. drawer thresholds, 4-state view matrix (`Loading / Empty / Error / Populated`), URL state persistence, and pure Blood layout primitives |

<p align="center">
  <img src="./assets/triad-workflow.svg?v=3" alt="UX.md three-phase pipeline: Phase 1 Extract, Phase 2 Synthesize, Phase 3 Enforce and Scaffold" width="100%" />
</p>

---

## Quickstart

### 1. Prerequisites

Install **Blood `v0.0.26`** (the workspace pins `toolchain: "0.0.26"` in [`workspace.blood`](workspace.blood) and locks 9 verified `.Blood` dependencies in [`package.lock`](package.lock)).

```bash
blood --version
blood check
blood lint
blood test --all-reaching
```

### 2. Run the Native Blood CLI (`ux.cli.main`)

```bash
# 1. Initialize UX.md from an archetype or product preset (linear, chatgpt-canvas, stripe-dashboard, shopify-storefront, supabase-studio, vercel-console)
blood run ux.cli.main -- init --preset linear --project "Acme Workspace"

# 2. Scan an existing Blood repository (UI stack, DESIGN.md tokens, and .blood routes)
blood run ux.cli.main -- extract . --output ux-scan.json

# 3. Validate UX.md against 16 structural and live Blood code-contract rules
blood run --read-only-store ux.cli.main -- validate UX.md --strict --check-code

# 4. Scaffold pure caps: [] Blood layout primitives (ux_tokens.blood, app_shell.blood, page_header.blood, page_section.blood, data_state_boundary.blood)
blood run ux.cli.main -- scaffold UX.md --out-dir src/ux

# 5. Render an offline interactive HTML wireframe & breakpoint simulator (1280px / 768px / 375px)
blood run ux.cli.main -- preview UX.md --output ux-preview.html

# 6. Diff two UX.md versions for route, budget, or threshold regressions
blood run --read-only-store ux.cli.main -- diff UX.old.md UX.md --json
```

### 3. Add the `UX.md` contract to `AGENTS.md` or `CLAUDE.md`

Drop this block into your project's `AGENTS.md` or `CLAUDE.md` so every AI coding session checks structural rules before editing UI routes:

```markdown
## UI & UX Architecture Contract
- Visual tokens (colors, typography, radii, shadows, spacing): see `DESIGN.md`.
- Structural skeleton (app shell budget, page archetypes, route graph, modal vs. drawer thresholds, 4-state view matrix, and `AppShell` / `PageHeader` / `PageSection` / `DataStateBoundary` Blood primitives): see `UX.md`.
- Whenever adding or modifying UI routes, update `UX.md` and run `blood run --read-only-store ux.cli.main -- validate UX.md --strict --check-code`.
```

### 4. Connect the MCP servers or GitHub Action

#### Model Context Protocol (MCP) configuration (`.mcp.json`)

Configures two local stdio MCP servers built on `pkg/mcp` and `pkg/bsqlite` (zero external package runners):

```json
{
  "mcpServers": {
    "ssn-memory": {
      "command": "blood",
      "args": ["run", "--read-only-store", "ssn.memory_mcp.main"]
    },
    "ux-md": {
      "command": "blood",
      "args": ["run", "--read-only-store", "ux.mcp.main"]
    }
  }
}
```

#### GitHub Actions CI enforcement (`.github/workflows/ux.yml`)

```yaml
- name: Validate UX.md structural contract
  uses: SolidStateNetwork/ux.md@main
  with:
    file: UX.md
    strict: 'true'
    check-code: 'true'
```

### 5. Build the offline interactive showcase

```bash
blood run --read-only-store ux.showcase.main
```

### 6. Build native release binaries

```bash
blood build --release ux.cli.main -o dist/ux-md-linux-x86_64
blood build --release ux.mcp.main -o dist/ux-md-mcp-linux-x86_64
```

---

## Reference blueprints (5 core archetypes & product presets)

Each blueprint in [`examples/`](examples/) passes all strict checks in `ux.cli.main -- validate <file> --strict` and can be initialized by archetype ID or `--preset` alias:

| Example | Archetype | `--preset` aliases | Key structural contracts |
| :--- | :--- | :--- | :--- |
| [`examples/b2b-saas-workspace/UX.md`](examples/b2b-saas-workspace/UX.md) | `b2b-saas-workspace` | `linear` | Keyboard-first issue workspace with `240px` rail, `?inspect=` slide-over drawer (`540px`), and `Cmd+K` command palette |
| [`examples/ai-chat-canvas/UX.md`](examples/ai-chat-canvas/UX.md) | `ai-chat-canvas` | `chatgpt-canvas`, `claude-artifacts` | Split-pane conversational thread with synchronized artifact code/preview stage (`?artifact=`) and streaming scroll-lock rules |
| [`examples/analytics-dashboard/UX.md`](examples/analytics-dashboard/UX.md) | `analytics-dashboard` | `stripe-dashboard`, `datadog` | Global URL-persisted time and environment filter bar (`?from=&to=&env=`), `CLS = 0` chart reservations, and `600px` JSON event drawer |
| [`examples/ecommerce-storefront/UX.md`](examples/ecommerce-storefront/UX.md) | `ecommerce-storefront` | `shopify-storefront` | Faceted discovery catalog, `4:5` aspect-reserved media, slide-over cart drawer (`?cart=open`), and guest-first checkout funnel |
| [`examples/developer-tool/UX.md`](examples/developer-tool/UX.md) | `developer-tool` | `supabase-studio`, `vercel-console` | Split SQL workbench, streaming build-log drawer (`?log=`), inline `2000ms` copy checkmarks, and tier-2 slug-confirm modals |

---

## The `UX.md` v1 format (YAML frontmatter + 12 sections)

Paired with a 17-section `DESIGN.md` v2 visual token specification and `AGENTS.md`, `UX.md` combines machine-verifiable YAML frontmatter (backed by [`schema/ux-md.schema.json`](schema/ux-md.schema.json)) with 12 ordered Markdown sections (see [`docs/spec.md`](docs/spec.md), [`PHILOSOPHY.md`](PHILOSOPHY.md), and [`llms.txt`](llms.txt)):

| Section | Enforced contract |
| :--- | :--- |
| **`0. Product & Domain Topology`** | Core user loop, auth/RBAC boundary, and input modality aligned with system architecture |
| **`1. Spatial Architecture & App Shell`** | ASCII app-shell wireframe, zone dimensions (`px`), and verified viewport budget math at `1280px`, `768px`, and `375px` |
| **`2. Scroll, Viewport & Z-Index Contract`** | Single scroll owner (prevents double scrollbars), sticky regions, `CLS = 0` reservations, and monotonic Z-Index table |
| **`3. Core Page Archetypes (Blueprints)`** | 3 to 5 named screen templates (`### Archetype: <ID>`) with ASCII wireframes and fixed primary CTA coordinates |
| **`4. Navigation, Route Graph & URL Persistence`** | Mermaid `flowchart LR` route map, bi-directional route reachability table, and URL state persistence matrix |
| **`5. Overlay & Feedback Decision Matrix`** | Numeric thresholds separating `Modal` (`<= 4` fields), `Drawer` (`5 to 12` fields / inspect), `Dedicated Route` (`> 12` fields), `Popover`, and `Toast` |
| **`6. Mandatory View States (4-State Matrix)`** | Every view mapped across `Loading (Skeleton)`, `Empty (Copy + CTA)`, `Error (Reason + In-Place Retry)`, and `Populated` |
| **`7. Mutation, Form & Permission Ergonomics`** | Validation timing, double-submit locking, `is_dirty` backdrop/`Esc` guard, 2-tier destructive rules, and 3-way permission gates |
| **`8. Real-Data Stress, Density & Truncation`** | Single collection scaling strategy, truncation rules, `-` null fallback token, and right-aligned `tabular-nums` |
| **`9. Responsive Reflow & Input Choreography`** | Breakpoint collapse sequence, table-to-card conversion below `768px`, touch targets (`>= 44px` with `>= 8px` gap), hover parity, and focus trapping |
| **`10. Mandatory Layout Primitives (Code Contract)`** | Pure `caps: []` Blood modules (`ux_tokens.blood`, `app_shell.blood`, `page_header.blood`, `page_section.blood`, `data_state_boundary.blood`) |
| **`11. Project Do's, Don'ts & Agent Prompt Guide`** | Negative constraints with measurable numbers and a pre-commit verification checklist |

---

## Automated linter rules (`ux.cli.main -- validate`)

| Rule ID | Severity | What it verifies |
| :--- | :--- | :--- |
| `missing-frontmatter` | `error` | Required YAML frontmatter keys (`spec_version`, `shell_budget`, `z_index_scale`, `thresholds`, `layout_primitives`) |
| `missing-sections` | `error` | All 12 canonical sections (`## 0.` through `## 11.`) exist |
| `section-order` | `warning` | Sections appear in canonical order `0` through `11` |
| `viewport-overflow` | `error` | `left_nav_px + right_panel_px + outer_padding_px + content_min_px <= desktop_viewport` (or valid `collapse_priority`) |
| `z-index-collision` | `error` | Strictly ascending scale (`base < sticky < navigation < drawer < modal < popover < toast < tooltip`) |
| `broken-route-ref` | `error` | Every route in Section 4 references an `<ArchetypeID>` defined in Section 3 |
| `orphaned-archetype` | `warning` | Flags any page archetype defined in Section 3 that is never used by a route in Section 4 |
| `dead-end-flow` | `error` | Flags routes missing an `Entry Trigger`, `Primary Action`, or `Exit / Cancel Fallback` |
| `incomplete-state-matrix` | `error` | Verifies Section 6 defines all 4 mandatory states (`Loading`, `Empty`, `Error`, `Populated`) per view |
| `vague-prose` | `warning` | Flags non-deterministic adjectives (*"modals for small forms"*, *"clean layout"*) and unresolved `TODO`/`TBD` markers |
| `design-md-mismatch` | `warning` | Verifies `token_source: "DESIGN.md"` alignment when a sibling `DESIGN.md` is present |
| `route-parity` | `warning` | With `--check-code`, verifies that discovered routes in `.blood` route/view modules are registered in Section 4 |
| `missing-code-route` | `warning` | With `--check-code`, flags routes documented in Section 4 that have no matching `.blood` route file |
| `missing-layout-primitive` | `warning` | With `--check-code`, verifies that discovered `.blood` route files reference at least one declared layout primitive |
| `dead-handler` | `error` | With `--check-code`, scans `.blood` UI source files for no-op handlers (`.Noop`, `=> {}`, `href="#"`, `javascript:void(0)`) |
| `rogue-z-index` | `warning` | With `--check-code`, flags arbitrary z-index literals above `z_index_scale.tooltip` outside `ux_tokens.blood` |

---

## Repository structure

```text
ux.md/
├── .github/workflows/
│   ├── validate.yml
│   ├── pages.yml
│   └── release.yml
├── action.yml
├── workspace.blood
├── package.lock
├── AGENTS.md
├── CLAUDE.md
├── GEMINI.md
├── llms.txt
├── README.md
├── PHILOSOPHY.md
├── assets/
│   ├── hero.svg
│   └── triad-workflow.svg
├── schema/
│   └── ux-md.schema.json
├── docs/
│   └── spec.md
├── examples/
│   ├── b2b-saas-workspace/UX.md
│   ├── ai-chat-canvas/UX.md
│   ├── analytics-dashboard/UX.md
│   ├── ecommerce-storefront/UX.md
│   └── developer-tool/UX.md
├── pkg/
│   ├── ux_core/          (pure caps: [] core: frontmatter, sections, rules, presets, scaffold, preview, diff)
│   ├── ux/               (CLI, MCP server, extract, --check-code, showcase builder)
│   ├── ssn_core/         (pure caps: [] core: shield, parsers, roles, shell guard, seam, routing, SVG, WCAG/SEO)
│   ├── ssn/              (governance gate, 6-harness compiler, bsqlite memory MCP, hooks)
│   └── ssn_tools/        (seam, repo_map, diff_review, worktree, routing, deps_ci, pr_merge, canvas, visual_audit)
└── skills/
    └── ux-md-generator/
        ├── LICENSE
        ├── SKILL.md
        └── resources/
            ├── ux-md-format.md
            ├── archetype-taxonomy.md
            ├── layout-primitives.md
            ├── anti-patterns.md
            ├── quality-checklist.md
            └── writing-style-guide.md
```

---

## Governance & verification

| Command | Purpose |
| :--- | :--- |
| `blood check` | Typecheck and capability-check all 5 Blood workspace packages |
| `blood lint` | Run Blood static lint rules across all packages |
| `blood test --all-reaching` | Execute all unit and integration tests across the workspace |
| `blood run --read-only-store ssn.gov.main` | Run SolidStateNetwork governance, Shield, and contract verification |
| `blood run --read-only-store ssn_tools.seam.main -- --strict` | Verify Tarjan SCC cycle freedom and `.ai/02-blackbox-rules.md` layers |
| `blood run --read-only-store ssn_tools.routing.main` | Evaluate BM25F + RRF skill routing accuracy across the 8 bundled skills |
| `blood run --read-only-store ssn_tools.deps_ci.main -- --strict` | Audit `workspace.blood`, `package.lock`, FFI grants, and GitHub Actions SHA pinning |

---

## License

MIT © [SolidStateNetwork](https://github.com/SolidStateNetwork)

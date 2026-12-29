---
name: ssn-ux
description: "Author and validate 12-section UX.md v1 structural UI/UX specifications covering app shells, page archetypes, route graphs, 4-state view matrices, layout primitives, and responsive breakpoint reflow."
license: MIT
---

# SSN UX (`UX.md` v1)

Define application structure, navigation, states, and layout mechanics in `UX.md` before building views. Visual tokens (colors, typography, radii, shadows) live in `DESIGN.md` (`ssn-design`).

## When to Use

- Designing a multi-view app, dashboard, or workflow before writing UI code.
- Reviewing an existing Blood UI package (`pkg/ui`, `pkg/ui/web`, `pkg/tui`) to surface missing routes, states, or breakpoint rules.
- Validating a `UX.md` specification offline with `blood run --read-only-store ux.cli.main -- validate`.

Do not use this skill for visual color/type systems (use `ssn-design`) or backend API schemas alone.

## Frontmatter Contract

Start every `UX.md` with strict YAML frontmatter (no duplicate keys, no block scalars, quote strings containing `: `):

```yaml
---
spec_version: "1.0"
project: "Acme Workspace"
platform_profile: "web-app"
archetype: "b2b-saas-workspace"
token_source: "DESIGN.md"
scroll_owner: "inner-canvas"
breakpoints:
  mobile_max: 767
  tablet_max: 1023
  desktop_min: 1280
shell_budget:
  desktop_viewport: 1280
  left_nav_px: 240
  right_panel_px: 0
  outer_padding_px: 48
  content_min_px: 720
  collapse_priority:
    - panel: "left_nav"
      below_px: 1024
z_index_scale:
  base: 0
  sticky: 10
  navigation: 20
  drawer: 30
  modal: 40
  popover: 50
  toast: 60
  tooltip: 70
thresholds:
  modal_max_fields: 4
  no_spinner_below_ms: 150
  skeleton_min_ms: 150
  toast_auto_dismiss_ms: 4000
  min_touch_target_px: 44
layout_primitives:
  - "AppShell"
  - "PageHeader"
  - "PageSection"
  - "DataStateBoundary"
---
```

## 12 Canonical Sections (`0..11`)

Use exact numbered level-2 headings (`## 0.` through `## 11.`):

0. `## 0. Product & Domain Topology` — Core user loop, auth/RBAC boundary, and platform profile constraints.
1. `## 1. Spatial Architecture & App Shell` — ASCII wireframe and verified viewport budget math (`left_nav_px + right_panel_px + outer_padding_px + content_min_px <= desktop_viewport`).
2. `## 2. Scroll, Viewport & Z-Index Contract` — Scroll owner, sticky rules, `CLS = 0` reservations, and monotonic z-index scale.
3. `## 3. Core Page Archetypes (Blueprints)` — Named screen templates (`### Archetype: <ID>`) with ASCII wireframes and fixed CTA coordinates.
4. `## 4. Navigation, Route Graph & URL Persistence` — Mermaid `flowchart LR`, reachability table, and URL/state persistence matrix.
5. `## 5. Overlay & Feedback Decision Matrix` — Field-count and pixel thresholds separating Modal, Drawer, Popover, Toast, and Dedicated Route.
6. `## 6. Mandatory View States (4-State Matrix)` — Explicit `Loading`, `Empty`, `Error`, and `Populated` coverage for every view.
7. `## 7. Mutation, Form & Permission Ergonomics` — Validation timing, `is_dirty` guard, 2-tier destructive rules, and 3-way permission gates.
8. `## 8. Real-Data Stress, Density & Truncation` — List scaling strategy, truncation rules, `-` null fallback token, and `tabular-nums`.
9. `## 9. Responsive Reflow & Input Choreography` — Breakpoint collapse sequence, `>= 44x44px` touch targets, hover parity, and keyboard focus rules.
10. `## 10. Mandatory Layout Primitives (Code Contract)` — Pure `caps: []` Blood modules (`ux_tokens.blood`, `app_shell.blood`, `page_header.blood`, `page_section.blood`, `data_state_boundary.blood`).
11. `## 11. Project Do's, Don'ts & Agent Prompt Guide` — Measurable negative constraints and verification checklist.

## Offline Validation

Run the native Blood validator from the repository root:

```bash
blood run --read-only-store ux.cli.main -- validate path/to/UX.md --strict
blood run --read-only-store ux.cli.main -- validate path/to/UX.md --json
blood run --read-only-store ux.cli.main -- validate path/to/UX.md --strict --check-code
```

The validator checks strict YAML frontmatter, all 12 numbered `## 0.`..`## 11.` sections (ignoring fenced code blocks), budget math, z-index monotonicity, route reachability, Section 6 coverage of `Loading`/`Empty`/`Error`/`Populated`, and optional Blood source parity.

## Authoring Rules

- Reference every route consistently using lowercase leading-`/` paths.
- Keep Section 4 routes mapped to valid `### Archetype: <ID>` definitions in Section 3.
- State concrete recovery actions for every `Error` and `Empty` state rather than placeholders.
- Keep `UX.md` free of brand hex palettes and font families so visual styling changes cleanly in `DESIGN.md`.

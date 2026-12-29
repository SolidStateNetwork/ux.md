# 03 — Roadmap

Tracks the current baseline and planned non-breaking improvements for `SolidStateNetwork/ux.md`.

## Current Baseline (v2.0.0 — Native Blood `v0.0.26`)

- 5-package Blood workspace (`pkg/ux_core`, `pkg/ux`, `pkg/ssn_core`, `pkg/ssn`, `pkg/ssn_tools`) locked via `package.lock` with 9 verified `.Blood` dependencies.
- Formal `UX.md` v1.0 specification (`docs/spec.md`) and Draft 2020-12 JSON Schema (`schema/ux-md.schema.json`).
- 16 deterministic linter rules covering YAML frontmatter, 12 canonical sections (`0..11`), spatial viewport math, monotonic z-index scale, route reachability, 4-state view matrices, and optional `--check-code` live Blood source checks.
- Native Blood CLI (`ux.cli.main`) and stdio MCP server (`ux.mcp.main`) with 6 tools and 2 resources over `pkg/mcp`.
- Pure `caps: []` Blood layout primitive scaffolding (`ux_tokens.blood`, `app_shell.blood`, `page_header.blood`, `page_section.blood`, `data_state_boundary.blood`).
- Local `bsqlite` FTS5/WAL memory server (`ssn.memory_mcp.main`), governance gate (`ssn.gov.main`), and 9 architecture/security/UX tools (`pkg/ssn_tools`).
- GitHub Composite Action (`action.yml`), native release binaries (`release.yml`), and static interactive showcase (`ux.showcase.main`) deployed to GitHub Pages.
- 5 strict-validated reference blueprints under `examples/*/UX.md` and 8 product preset aliases.

## Near-Term Milestones

- [ ] Expand Blood unit tests for `ux_diff` regressions and `--check-code` route parity edge cases across `pkg/ui`, `pkg/ui/web`, and `pkg/tui` route trees.
- [ ] Add fixture-based integration tests validating scaffolded `ux_tokens.blood` constants against `DESIGN.md` v2 token references.
- [ ] Add automated `package.lock` integrity and capability audit checks in `ssn_tools.deps_ci.main`.
- [ ] Expand interactive showcase keyboard navigation and screen-reader announcements in the breakpoint simulator.

## Future Considerations (Requires ADR)

- Additional platform profile templates (`mobile-native`, `desktop-app`, `terminal-tui`) without breaking `web-app` defaults.
- Structured SARIF output mode in `ux.cli.main -- validate` for native GitHub Code Scanning annotations.
- Optional `UX.md` v1.1 schema additions only under backward-compatible minor evolution or a new major `spec_version`.

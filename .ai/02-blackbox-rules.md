# 02 — Blackbox Rules

Preserves backward compatibility across the 4 public contracts and enforces strict capability and layer boundaries across the Blood workspace.

## Stable Public Interfaces

1. **`ux.cli.main` CLI**
   - Keep command names (`init`, `extract`, `generate`, `validate`, `lint`, `scaffold`, `preview`, `diff`, `mcp`), flags (`--preset`, `--archetype`, `--project`, `--profile`, `--from-scan`, `--output`, `--out-dir`, `--strict`, `--check-code`, `--json`, `--list-presets`, `--version`), stdout/stderr shapes, and exit codes (`0` pass, `1` fail).
2. **`ux.mcp.main` (6 Tools + 2 Resources)**
   - Tool names and input schemas remain backward compatible: `ux_extract`, `ux_generate`, `ux_validate`, `ux_scaffold`, `ux_preview`, `ux_diff`.
   - Resource URIs expose `docs/spec.md` (`text/markdown`) and `schema/ux-md.schema.json` (`application/schema+json`).
   - Support both newline-delimited JSON-RPC 2.0 and `Content-Length` framed stdio transport with zero bytes on `stderr`.
3. **`action.yml` Composite Action**
   - Keep input names (`file`, `strict`, `check-code`, `source-dir`) and defaults.
   - Install SHA-256-verified Blood `v0.0.26` and execute `blood run --frozen ux.cli.main -- validate`.
4. **`schema/ux-md.schema.json` & `UX.md` v1.0 Spec**
   - Maintain Draft 2020-12 compatibility and `"additionalProperties": false` invariants.
   - Never silently remove or reorder required frontmatter keys, canonical sections (`0..11`), or any of the 16 linter rule IDs.
5. **Scaffolded Layout Primitives (`ux_tokens.blood` .. `data_state_boundary.blood`)**
   - Generated modules remain pure `caps: []` Blood `v0.0.26` files under `namespace ux` that pass `blood check` and `blood lint` inside a standalone package.

## Layer & Entrypoint Rules

| Layer | Globs | Allowed | Entrypoint |
| :--- | :--- | :--- | :--- |
| ux-core | `pkg/ux_core/**` | `none` | |
| ux-host | `pkg/ux/**` | `ux-core` | |
| ssn-core | `pkg/ssn_core/**` | `none` | |
| ssn-host | `pkg/ssn/**` | `ssn-core`, `ux-core` | |
| ssn-tools | `pkg/ssn_tools/**` | `ssn-core` | |

## Forbidden Changes

- Do not grant host capabilities (`caps`) to `pkg/ux_core` or `pkg/ssn_core`.
- Do not add `allow_ffi: true` or `allow_callbacks` without an ADR in `.ai/04-decisions.md`.
- Do not invoke mutable remote package runners in MCP configs (`.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `opencode.json`).
- Do not modify `.agents/hooks.json` or `pkg/ssn/pre_tool.blood`.
- Do not commit personal filesystem paths, secrets, or unpinned GitHub Actions tags.

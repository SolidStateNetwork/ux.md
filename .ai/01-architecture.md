# 01 — Architecture

`SolidStateNetwork/ux.md` is a 100% Native Blood `v0.0.26` workspace that defines, generates, validates, scaffolds, previews, and diffs structural UI/UX contracts (`UX.md` v1.0).

## Five-Package Blood Workspace (`workspace.blood`)

```text
  [ux.cli.main]              [ux.mcp.main]                  [action.yml]
        |                          |                              |
        | subcommands              | JSON-RPC 2.0 (stdio)         | composite step
        v                          v                              v
  pkg/ux/ (host adapter: Fs, Stdio, Env, Process, Clock)  -->  pkg/ux_core/ (pure, caps: [])
        |-- cli.blood             (init, extract, generate, validate, scaffold, preview, diff, mcp)
        |-- mcp_server.blood      (6 tools, 2 resources over pkg/mcp)
        |-- showcase.blood        (offline static site builder targeting ./dist/)
        |-- extract.blood         (Blood UI stack & route discovery)
        +-- code_rules.blood      (route-parity, layout primitives, dead-handler, z-index)

  pkg/ssn/ (host adapter)  -->  pkg/ssn_core/ (pure, caps: []) + pkg/ux_core/
        |-- gov.blood             (ssn.gov.main governance merge gate)
        |-- init_project.blood    (ssn.init.main 6-harness Blood compiler)
        |-- memory_mcp.blood      (ssn.memory_mcp.main bsqlite FTS5/WAL MCP)
        +-- hooks (pre_tool, lifecycle)

  pkg/ssn_tools/ (CLI tools)  -->  pkg/ssn_core/ (pure, caps: [])
        +-- seam, repo_map, diff_review, worktree, routing, deps_ci, pr_merge, canvas, visual_audit
```

Supporting repository assets:

- **Locked dependencies (`package.lock`):** 9 verified `.Blood` packages pinned to `refs/tags/v0.0.26`: `cli`, `yaml`, `regex`, `md`, `ansi` (transitive via `md`), `html`, `diff`, `mcp`, and `bsqlite`.
- **Reference corpus (`examples/*/UX.md`):** 5 strict-validated blueprints (`b2b-saas-workspace`, `ai-chat-canvas`, `analytics-dashboard`, `ecommerce-storefront`, `developer-tool`).
- **Governance & skills (`.agents/`):** 8 bundled SolidStateNetwork skills, 11 subagent specs, Blood stack rules (`.agents/stacks/blood.md`), and safety hooks (`.agents/hooks.json`).

## Four Public Blackbox Contracts

1. **CLI Contract (`ux.cli.main`)** — Native Blood entrypoint supporting `init`, `extract`, `generate`, `validate` (alias `lint`), `scaffold`, `preview`, `diff`, `mcp`, `--help`, and `--version`.
2. **Stdio MCP Server (`ux.mcp.main`)** — Exposes 6 tools (`ux_extract`, `ux_generate`, `ux_validate`, `ux_scaffold`, `ux_preview`, `ux_diff`) and 2 resources (`docs/spec.md`, `schema/ux-md.schema.json`) over newline-delimited or `Content-Length`-framed JSON-RPC 2.0 using `pkg/mcp`.
3. **GitHub Composite Action (`action.yml`)** — Accepts `file`, `strict`, `check-code`, and `source-dir` inputs, installs SHA-256-verified Blood `v0.0.26`, and invokes `blood run --frozen ux.cli.main -- validate`.
4. **Schema & Specification (`schema/ux-md.schema.json` + `docs/spec.md`)** — JSON Schema Draft 2020-12 (`https://solidstatenetwork.github.io/ux.md/schema.json`) plus 12 ordered canonical Markdown sections (`0..11`) and 16 deterministic linter rules.

## Runtime & Capability Constraints

- **Toolchain:** Blood `v0.0.26` pinned in `workspace.blood` and locked with `package.lock`.
- **Pure cores:** `pkg/ux_core` and `pkg/ssn_core` declare `caps: []` with zero host I/O.
- **Memory store:** Local `bsqlite` database with WAL mode and FTS5 full-text search at `.ai/.local/memory.sqlite`.
- **Module ceiling:** Every `.blood` source file stays at or below `240` lines (`wc -l`).

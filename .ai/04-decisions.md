# 04 — Decisions (ADRs)

Concise architectural decision log for `SolidStateNetwork/ux.md`.

## ADR-001: Native Blood `v0.0.26` Five-Package Workspace

- **Status:** Accepted
- **Decision:** Implement the entire CLI, MCP server, linter, scaffold generator, preview renderer, showcase builder, governance engine, memory database, and tooling suite in pure Native Blood `v0.0.26` across 5 workspace packages (`pkg/ux_core`, `pkg/ux`, `pkg/ssn_core`, `pkg/ssn`, `pkg/ssn_tools`) locked via `package.lock`.
- **Rationale:** Provides zero-RC 24-byte ownership safety, compile-time capability isolation (`caps: []` for core packages), algebraic effect testability (`std.sys.MemFs`), single-binary native distribution, and reproducible locked builds.

## ADR-002: Pure Core / Host Adapter Separation

- **Status:** Accepted
- **Decision:** Keep all parsing, linting, preset generation, scaffolding, preview HTML rendering, diffing, seam analysis, routing evaluation, and security scanning inside pure `caps: []` packages (`pkg/ux_core`, `pkg/ssn_core`). Host I/O lives strictly in `pkg/ux`, `pkg/ssn`, and `pkg/ssn_tools`.
- **Rationale:** Guarantees deterministic testing under `std.sys.MemFs`, eliminates ambient authority, and lets CLI and MCP entrypoints call domain logic in-process with zero subprocess overhead.

## ADR-003: Approved `diff` FFI Callback Grant

- **Status:** Accepted
- **Decision:** Approve `allow_ffi: true` on the locked `diff` dependency edge (`0 c_sources, 0 libs`) with an explicit allowlist of 10 C-ABI callbacks: `blood_diff_abi_version`, `blood_diff_lines`, `blood_diff_patch`, `blood_diff_unified`, `blood_differ_free`, `blood_differ_lines`, `blood_differ_new`, `blood_differ_unified`, `blood_edit_find`, `blood_edit_replace`.
- **Rationale:** Required by `blood pkg lock` for the verified `v0.0.26` `diff` package (`refs/tags/v0.0.26`, commit `5e39bf1df33b6f948a10ad29dc8060682bf0233d`). No external C libraries or native source files are linked.

## ADR-004: Direct-Edge Capability Grant for `bsqlite`

- **Status:** Accepted
- **Decision:** Grant `Dep { name: "bsqlite", source: .Blood, caps: [.Clock, .Fs, .Stdio] }` directly in `pkg/ssn/package.blood` rather than via workspace-level transitive grants.
- **Rationale:** Matches Blood `v0.0.26` `blood pkg lock` semantics where direct dependencies hold authority on their own dependency edge. Enables WAL-mode FTS5 local memory storage.

## ADR-005: Hardened CI, SHA-Verified Toolchain & Local-Only MCP Configs

- **Status:** Accepted
- **Decision:** Pin all GitHub Actions to 40-hex commit SHAs, install Blood `v0.0.26` using SHA-256 checksum verification inline, set `persist-credentials: false` on every checkout, keep top-level permissions `contents: read` (job-scoping `pages: write`, `id-token: write`, and `contents: write`), and configure only local `blood run --read-only-store` MCP servers.
- **Rationale:** Prevents supply-chain drift, credential leakage, and ambient privilege escalation.

## ADR-006: Bundled Skill Subset (8 Skills) & `240` LOC Ceiling

- **Status:** Accepted
- **Decision:** Bundle only the 8 SolidStateNetwork skills relevant to specification engineering and verification (`ssn-dev`, `ssn-ship`, `ssn-security`, `ssn-design`, `ssn-ux`, `ssn-visual-audit`, `ssn-canvas`, `ssn-docs`) and enforce a `240`-line ceiling on every `.blood` file.
- **Rationale:** Keeps repository footprint minimal, modules cohesive, and review diffs focused.

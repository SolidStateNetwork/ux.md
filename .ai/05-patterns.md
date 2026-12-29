# 05 — Patterns

Recurring Blood `v0.0.26` engineering patterns and conventions used across `SolidStateNetwork/ux.md`.

## Module & File Structure

- Use `//` and `///` comments only (never block `/* */` comments).
- Declare explicit `pub` or `priv` visibility on every top-level item and struct field.
- Keep production `.blood` files modular and at or below `240` lines (`wc -l`).
- Call methods explicitly (`.len()`, never bare `.len`) and omit trailing semicolons on return expressions.
- Bind locals with `let` (mutable by default; never `let mut`) and annotate `mut`, `move`, or `view T` explicitly at call sites.
- Quote reserved words when used as identifiers (`r#test`, `r#from`).

## Effects, Errors & Capabilities

- Declare host effects explicitly with `needs` and satisfy them with `provide { std.sys.Host } { ... }` only at binary `main` entrypoints.
- Model fallible boundaries with `fails { Error }` rather than hidden exceptions or silent sentinels.
- Consume `linear struct` handles explicitly (for example, `close(move db)` for `bsqlite.Database`).
- Keep `pkg/ux_core` and `pkg/ssn_core` pure (`caps: []`); use `std.SecureMap` for untrusted key maps.

## CLI & Exit Code Conventions

- Print human-readable diagnostics by default and structured JSON when `--json` is passed.
- Return exit code `0` when checks pass and `1` on validation errors (or warnings under `--strict`).
- Report actionable diagnostics with rule IDs, section names, and repository-relative paths.

## MCP Protocol Pattern

- Use `pkg/mcp` (`Catalog`, `Session`, `Tool`, `Resource`, `Schema`, `LineFramer`) over `std.sys.Stdio`.
- Support both newline-delimited JSON-RPC 2.0 and `Content-Length` framing.
- Keep `stderr` completely empty (0 bytes) during normal stdio MCP operation.
- Sanitize all `ssn-memory` writes through `ssn_core.sanitize_memory_payload` before writing to `bsqlite`.

## Validation & Documentation Rules

- Express behavioral UX rules with measurable numeric thresholds (`px`, `ms`, field counts) rather than subjective adjectives.
- Ensure every relative Markdown link resolves on disk inside the repository.
- Keep all repository text 100% English with zero personal filesystem paths or foreign branding.
- Run `blood check`, `blood lint`, `blood test --all-reaching`, and `blood run --read-only-store ssn.gov.main` after editing code, docs, or workflows.

## Testing Pattern

- Keep deterministic unit tests in `*_tests.blood` modules using `provide { std.sys.MemFs } { ... }` wherever filesystem behavior is exercised.
- Isolate temporary host filesystem writes inside ephemeral temp directories cleaned up before test return.
- Never execute destructive Git commands or leave untracked build artifacts (`dist/`, `target/`) behind.

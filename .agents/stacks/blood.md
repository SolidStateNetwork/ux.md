---
name: blood
description: "SolidStateNetwork Native Blood v0.0.26 rules for zero-RC 24B ownership, algebraic effects, least-privilege capabilities, and modular <= 240 LOC packages."
paths:
  - "**/*.blood"
  - "**/package.blood"
  - "**/workspace.blood"
  - "**/package.lock"
---

# Native Blood v0.0.26 Stack Rules

## Compiler & Module Standards

- Target **Blood `v0.0.26`** pinned in `workspace.blood` and locked with `package.lock`.
- Use `//` and `///` comments only (never block `/* */` comments).
- Declare explicit `pub` or `priv` visibility on every top-level item and struct field.
- Keep every `.blood` module focused and at or below `240` lines (`wc -l`).
- Call methods explicitly (`.len()`, never bare `.len`) and avoid trailing semicolons on final expressions.
- Quote reserved keywords when used as identifiers (`r#test`, `r#from`).

## Zero-RC 24B Ownership & Type Design

- Blood uses zero-reference-counting 24-byte ownership semantics.
- Bind locals with `let` (mutable by default; never write `let mut`).
- Mark call-site borrows and transfers explicitly with `mut`, `move`, and `view T` parameters.
- Use `linear struct` (such as `bsqlite.Database`) for scarce resources that must be consumed by `close(move db)`.
- Model finite states with closed enums and exhaustive `match` arms rather than nullable boolean bags.
- Declare fallible operations with `fails { Error }` instead of silent sentinel failures or hidden exceptions.

```blood
pub struct PortError {
    pub message: str
}

pub fn parse_port(raw: u64) -> u64 fails { PortError } {
    if raw < 1 || raw > 65535 {
        fail PortError { message: "Port must be between 1 and 65535" }
    }
    raw
}
```

## Effects, Capabilities & Security Hygiene

- Isolate host I/O behind algebraic effects (`needs` / `provide`) and pass `std.sys.Host` only at binary `main` entrypoints.
- Test pure logic and filesystem flows deterministically using `std.sys.MemFs` inside `provide { std.sys.MemFs } { ... }` blocks.
- Keep domain core packages (`pkg/ux_core`, `pkg/ssn_core`) pure with `caps: []`.
- Assign least-privilege `caps` per dependency edge in `package.blood` (only granting `.Fs`, `.Stdio`, `.Clock`, `.Env`, or `.Process` where required).
- Document every `allow_ffi: true` and `allow_callbacks` grant in `.ai/04-decisions.md`.
- Prefer `std.SecureMap` for untrusted key lookups to resist hash-collision denial of service.
- Spawn external tools only with explicit argv arrays via `std.sys.command(...)` and `Process.run`, never shell interpolation.

## UI & Layout Primitives (`pkg/ui`, `pkg/ui/web`, `pkg/tui`)

- Declare UI stacks via Blood workspace packages: `pkg/ui` (native UI), `pkg/ui/web` (web UI), or `pkg/tui` (terminal UI).
- Implement all 4 mandatory view states (`Loading`, `Empty`, `Error`, `Populated`) via `DataStateBoundary` and `AppShell`, `PageHeader`, `PageSection` primitives generated in pure `caps: []` `.blood` modules.
- Reference spacing, breakpoint, shell-budget, and z-index constants from `ux_tokens.blood` rather than hardcoded layer literals.
- Keep `DataState.Empty` actionable and `DataState.Loading` skeleton-gated after `150ms`.

## Verification Discipline

- Run `blood check`, `blood lint`, and `blood test --all-reaching` after every change.
- Run `blood pkg lock --check` (or `blood pkg lock` when updating dependencies) to keep `package.lock` reproducible.
- Run `blood run --read-only-store ssn.gov.main` as the governance merge gate.

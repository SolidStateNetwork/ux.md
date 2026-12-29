---
name: ssn-security
description: Security audit and hardening for secure defaults, diff-focused vulnerability review, auth and input validation, cryptography hygiene, property-based testing, false-positive filtering, supply-chain lockfile dependencies, and GitHub Actions pull_request_target SHA pinning.
license: MIT
---

# SSN Security Audit and Hardening

Use this skill when modifying authentication, authorization, cryptography, command execution, file I/O, untrusted input parsing, dependencies, capability grants, or GitHub Actions workflows.

## 1. Secure Defaults and Input Boundaries

- Fail closed on malformed, missing, oversized, or ambiguous input.
- Use argv-array process spawning via `std.sys.command(...)` and `Process.run`; avoid shell interpolation of untrusted data.
- Validate paths before reading or writing: resolve against the allowed root, reject traversal (`..`), and reject symbolic links on sensitive targets.
- Use parameterized queries (`exec_params`, `query_params`) with `bsqlite`; never concatenate untrusted strings into SQL queries.
- Keep secrets strictly in environment variables or untracked `.env` files. Never print, commit, or embed credentials in logs or tests.

## 2. Diff-Focused Security Audit

Prioritize the attack surface touched by the current diff:

1. Entrypoints: CLI flags, HTTP handlers, MCP tools, hooks, and file parsers.
2. Trust boundaries: user input, repository files, git metadata, external API responses, and CI event payloads.
3. Privilege transitions: file writes, deletions, process launches, capability grants (`caps`), `allow_ffi: true`, GitHub write tokens, and credential persistence.
4. Cryptography: prefer standard library hashes (`std.hash.blake3` / SHA-256) and constant-time comparisons. Never implement custom ciphers.

## 3. Property-Based Testing for Security Invariants

For parsers, validators, path normalizers, and access-control logic, test invariants across edge cases:

- Empty strings, max-length payloads, control characters, bidi overrides, null bytes, and duplicate object keys.
- Case variants, trailing slashes, encoded separators, and relative parent escapes.
- Idempotence and round-trip stability on canonicalized identifiers.

## 4. False-Positive Filtering

Before reporting a security issue, verify reachability and exploitability:

- Trace whether untrusted input actually reaches the sink without prior validation.
- Distinguish test fixtures, documentation examples, and intentionally dead strings from executable paths.
- Keep blocking findings when disproof is uncertain; explain exact exploit preconditions and concrete remediation.

## 5. Supply-Chain and CI Action Hardening

Run the Blood workspace lockfile and GitHub Actions auditor:

```bash
blood run --read-only-store ssn_tools.deps_ci.main -- --strict
```

Key checks performed:

- Missing or unpinned `toolchain` version in `workspace.blood` and unverified `package.lock` entries.
- Unpinned `.Git` dependency URLs lacking a 40-hex commit `rev`.
- Undocumented `allow_ffi: true` or `allow_callbacks` grants lacking an ADR record.
- `pull_request_target` or `workflow_run` jobs checking out untrusted pull request head refs.
- GitHub Actions `uses:` references not pinned to a 40-hex commit SHA.
- Write-permission jobs missing `persist-credentials: false` on checkout steps.

## Tool Command

- `blood run --read-only-store ssn_tools.deps_ci.main -- --strict` - Native Blood lockfile, capability, and GitHub Actions security auditor

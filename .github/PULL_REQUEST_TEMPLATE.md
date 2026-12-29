## Summary

<!-- Describe what changed and why. Link the related issue or ADR if applicable. -->

## Change Classification

- [ ] `Two-Way Door` — Easily reversible change (docs, tests, internal refactor, non-breaking CLI/showcase improvement)
- [ ] `One-Way Door` — Hard to reverse or breaks an external contract (frontmatter schema, CLI flags, MCP tool signatures, `action.yml` inputs, `package.lock` FFI grants, governance/CI policy)

## Affected Public Contracts

- [ ] `ux.cli.main` CLI
- [ ] `ux.mcp.main` MCP server (6 tools, 2 resources)
- [ ] `action.yml` Composite Action
- [ ] `schema/ux-md.schema.json` (Draft 2020-12) / `UX.md` v1.0 12-section spec
- [ ] `workspace.blood` / `package.lock` dependencies or capability grants
- [ ] None (internal / docs / governance only)

## Verification

- [ ] `blood check` and `blood lint` passed
- [ ] `blood test --all-reaching` passed
- [ ] `blood run --read-only-store ssn.gov.main` passed (0 errors)
- [ ] `blood run --read-only-store ssn_tools.seam.main -- --strict` passed (`layers=clean`)
- [ ] `blood run --read-only-store ssn_tools.deps_ci.main -- --strict` passed
- [ ] All 5 `examples/*/UX.md` blueprints validate with `--strict`
- [ ] `blood run --read-only-store ux.showcase.main` succeeded (if showcase, presets, or examples changed)

## High-Risk File Notice

- [ ] Does not modify high-risk files listed in `AGENTS.md` (`workspace.blood`, `pkg/ssn/gov.blood`, `pkg/ssn/init_project.blood`, `.agents/hooks.json`, `.ai/06-roe-scope.md`, `.github/workflows/**`, `action.yml`, `schema/ux-md.schema.json`)
- [ ] Modifies high-risk files — rationale and rollback plan documented above

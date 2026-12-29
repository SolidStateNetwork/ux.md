# GEMINI.md

Read and follow [`AGENTS.md`](AGENTS.md) as the single source of truth for engineering governance, the `Dev profile`, bundled skills, and public contracts in `SolidStateNetwork/ux.md`.

## Session Startup

1. Check [`AGENTS.md`](AGENTS.md) for verification commands and high-risk paths.
2. Consult `.ai/01-architecture.md`, `.ai/02-blackbox-rules.md`, `.ai/06-domain-glossary.md`, and `.agents/stacks/blood.md` before changing module boundaries, CLI flags, MCP tools, `action.yml`, or `schema/ux-md.schema.json`.
3. Use only the 8 bundled skills in `.agents/skills/` (`ssn-dev`, `ssn-ship`, `ssn-security`, `ssn-design`, `ssn-ux`, `ssn-visual-audit`, `ssn-canvas`, `ssn-docs`) and the local MCP servers (`ssn-memory`, `ux-md`).

## Core Constraints

- Native Blood `v0.0.26` workspace (`workspace.blood`, `package.lock`, 5 packages under `pkg/`).
- Preserve CLI, MCP, Composite Action, and JSON Schema contracts.
- Keep every `.blood` file at or below `240` lines, with `//` comments only, explicit `pub`/`priv`, and least-privilege `caps`.
- Never modify or bypass `.agents/hooks.json` or `pkg/ssn/pre_tool.blood`.
- Before concluding, run `blood check`, `blood lint`, `blood test --all-reaching`, and `blood run --read-only-store ssn.gov.main`.

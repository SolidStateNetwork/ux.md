# GitHub Copilot Instructions — SolidStateNetwork/ux.md

Follow [`AGENTS.md`](../AGENTS.md) for all repository conventions, verification commands, and security boundaries.

- **Stack:** Native Blood `v0.0.26` (`workspace.blood`, `package.lock`, 5 packages: `pkg/ux_core`, `pkg/ux`, `pkg/ssn_core`, `pkg/ssn`, `pkg/ssn_tools`).
- **Rules:** Follow [`.agents/stacks/blood.md`](../.agents/stacks/blood.md) (`//` comments only, `let` without `let mut`, explicit `pub`/`priv`, `caps: []` for core packages, `<= 240` LOC per file).
- **Contracts:** Preserve `ux.cli.main`, `ux.mcp.main`, [`action.yml`](../action.yml), and [`schema/ux-md.schema.json`](../schema/ux-md.schema.json).
- **Architecture:** Respect the layer boundaries defined in [`.ai/02-blackbox-rules.md`](../.ai/02-blackbox-rules.md) and domain glossary in [`.ai/06-domain-glossary.md`](../.ai/06-domain-glossary.md).
- **Safety:** Never write personal filesystem paths, add unapproved `allow_ffi: true` grants, or alter `.agents/hooks.json` / `pkg/ssn/pre_tool.blood`.
- **Verification:** Run `blood check`, `blood lint`, `blood test --all-reaching`, and `blood run --read-only-store ssn.gov.main`.

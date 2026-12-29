---
name: ssn-canvas
description: "Offline loopback human review, annotation canvas, and zero-CDN interactive SVG architecture and PR-delta diagram renderer for plans, UX.md, DESIGN.md, and HTML mockups."
license: MIT
---

# SSN Offline Review, Annotation & Diagram Canvas

Launch a 100% offline `127.0.0.1` loopback review surface for Markdown plans (`.ai/` specs, `DESIGN.md`, `UX.md`), local HTML mockups, and `.diagram.json` / `.diagram.md` architecture specs, or compile `< 35 KiB` zero-CDN interactive SVG/HTML diagrams directly from compact pipe-row definitions via the native Blood `ssn_tools.canvas.main` entrypoint.

## 1. CLI Workflow

Run `ssn_tools.canvas.main` (backed by `pkg/ssn_core/diagram_svg.blood`):

```bash
blood run --read-only-store ssn_tools.canvas.main -- render ./system.diagram.md --out ./system.html
```

### Supported Modes & Diagram Kinds

- `render <spec-file> --out <file.html>`: compile a pipe-row diagram spec (`A -> B : label`) into a `< 35 KiB` offline HTML Reach-Lens viewer with zero external CDNs.
- Annotation & verdict state file helpers support tracking reviewer notes and `approved` / `changes_requested` states.
- Loopback guard helpers validate `Host` and `Origin` headers strictly against `127.0.0.1` and the configured port.

## 2. Security & Offline Guarantees

1. **Loopback-only binding & DNS-rebinding defense**: `validate_loopback_request` validates `Host` and `Origin` headers against loopback allowlists.
2. **Strict offline Content Security Policy**: enforces `default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src 'self' data:; connect-src 'self'` — zero external scripts, fonts, logos, or network calls.
3. **Symlink-safe reads**: reads targets without following OS symlinks outside the workspace root.

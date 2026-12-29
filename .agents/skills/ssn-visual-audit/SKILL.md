---
name: ssn-visual-audit
description: "Offline WCAG 2.1 AA contrast checking, technical SEO HTML auditing, responsive viewport spec validation, and zero-CDN showcase card rendering."
license: MIT
---

# SSN Visual, WCAG & Technical SEO Auditor

Audit static HTML files for technical SEO metadata, verify WCAG 2.1 AA foreground/background contrast ratios, inspect responsive viewport presets, and render standalone zero-CDN HTML showcase cards via the native Blood `ssn_tools.visual_audit.main` entrypoint.

## 1. CLI Workflow

Run `ssn_tools.visual_audit.main` (backed by `pkg/ssn_core/wcag_seo.blood`):

```bash
blood run --read-only-store ssn_tools.visual_audit.main -- --seo ./dist/index.html
blood run --read-only-store ssn_tools.visual_audit.main -- --contrast "#111827" "#FFFFFF"
blood run --read-only-store ssn_tools.visual_audit.main -- --size desktop,tablet,mobile --dry-run
```

### Supported Flags

- `--size <list>`: comma-separated viewports (`desktop`, `tablet`, `mobile`).
- `--seo <file.html>`: evaluate `<html lang>`, `<title>`, meta `description`, `viewport`, canonical URL, OpenGraph tags, heading hierarchy, image `alt` coverage, and crawlable links.
- `--contrast <fg-hex> <bg-hex>`: compute WCAG 2.1 contrast ratio (`4.5:1` body text, `3.0:1` large text and UI controls).
- `--dry-run`: validate arguments and target viewport configuration cleanly.

## 2. Offline Showcase Card Rendering

Render standalone zero-CDN hero or summary cards directly to HTML:

```bash
blood run --read-only-store ssn_tools.visual_audit.main -- card "UX.md" "Structural UI/UX Contracts" --out ./shots/card.html
```

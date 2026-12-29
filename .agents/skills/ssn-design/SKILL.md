---
name: ssn-design
description: "Author, extract, and validate 17-section DESIGN.md v2 visual system specifications with L1-L4 color tiers, typography scales, spacing/radius/elevation tokens, and integrated SSN Craft quality rules."
license: MIT
---

# SSN Design (`DESIGN.md` v2)

Create and maintain a measurable, framework-agnostic visual system specification in `DESIGN.md` using the SolidStateNetwork 17-section v2 contract. Pair this skill with `ssn-ux` for structural routes and view states and `ssn-visual-audit` for contrast and layout checks.

## When to Use

- Defining a new product visual system in `DESIGN.md` before writing UI styles.
- Auditing or extracting existing CSS custom properties into a single canonical token spec.
- Upgrading ad-hoc component styling to enforceable L1-L4 surface/ink tiers and WCAG 2.1 AA contrast ratios.

Do not use this skill for route graphs, app shells, or loading/empty/error flows (use `ssn-ux`), or backend-only services.

## Authoring Workflow

1. **Inventory existing tokens:** Inspect stylesheets, theme files, and component primitives to record colors, fonts, spacing, radii, shadows, and breakpoints already in use.
2. **Choose polarity and tonal direction:** Define the primary surface polarity (light, dark, or dual-polarity) and establish neutral L1-L4 tiers before picking accent hues.
3. **Author all 17 sections:** Follow the exact section order and token grammar in [references/design-v2-sections.md](references/design-v2-sections.md). Replace placeholders with real hex/OKLCH values and CSS custom properties.
4. **Verify contrast and legibility:** Check every foreground/background pair against WCAG 2.1 AA (4.5:1 normal text, 3.0:1 large text and non-text UI boundaries).
5. **Apply SSN Craft checks:** Audit hierarchy, copy, accessibility, mobile reflow, and code comments using the rules below.

## Core Token Architecture

| Layer | Role | Naming Prefix | Requirement |
| --- | --- | --- | --- |
| L1 | Canvas / page background | `--ssn-surface-canvas` | Lowest visual elevation; base reading surface |
| L2 | Primary card / panel surface | `--ssn-surface-base` | Separates grouped content via subtle fill shift or hairline border |
| L3 | Raised / nested surface | `--ssn-surface-raised` | Interactive wells, inputs, sticky headers, active navigation items |
| L4 | Overlay / popover surface | `--ssn-surface-overlay` | Menus, dialogs, tooltips; paired with explicit scrim and elevation |

Every color tier defines matching ink tokens (`--ssn-ink-primary`, `--ssn-ink-secondary`, `--ssn-ink-muted`) and border tokens (`--ssn-border-subtle`, `--ssn-border-strong`). All layout spacing derives from a 4 px base unit (`--ssn-space-1` = `0.25rem`). Typography uses a fluid clamped scale with constrained reading measure (`<= 68ch`).

## SSN Craft Rules

Apply these five baseline rules whenever authoring `DESIGN.md` or implementing UI components:

### 1. Purposeful UI Hierarchy
- Assign one primary action per view or dialog; demote secondary actions to subtle outlines or ghost controls.
- Use whitespace, typography weight, and L1-L4 surface steps to communicate grouping instead of stacking nested heavy borders.
- Keep decorative effects strictly functional: avoid unrequested floating orbs, pulsing idle badges, fake telemetry widgets, or crowded glassmorphism layers that lower legibility.
- Render authentic empty, loading, error, and populated states rather than masking missing data with fabricated placeholder numbers.

### 2. Plain, Hype-Free Copy
- Write UI labels, headings, and helper text in plain, specific verbs and nouns (for example, "Save changes" and "Delete project", not "Supercharge workflow").
- Report real states, units, timestamps, and failure reasons; never invent metrics, testimonials, or urgency banners.
- Keep error messages actionable: state what failed and the concrete next step to recover.

### 3. Accessibility and WCAG 2.1 AA
- Enforce a minimum contrast ratio of **4.5:1** for body text (< 18 pt / 24 px regular, or < 14 pt / 18.67 px bold), **3.0:1** for large text, and **3.0:1** for active UI controls, input borders, and focus indicators.
- Never convey status by color alone; pair semantic hues with text labels, icons, or shape cues.
- Use semantic HTML landmarks (`header`, `nav`, `main`, `aside`, `footer`), native buttons/links, and visible `:focus-visible` outlines that never collapse to `outline: none` without a high-contrast replacement.
- Guarantee interactive touch targets of at least `44px x 44px` on pointer-coarse viewports and support complete keyboard traversal without focus traps.

### 4. Mobile and Responsive Reflow
- Design mobile-first starting from a single-column `320px` baseline with zero horizontal page scrolling.
- Use fluid `clamp()` sizing for display typography and container padding; prefer intrinsic CSS Grid (`minmax(min(100%, 16rem), 1fr)`) over brittle fixed pixel widths.
- Respect viewport safe areas (`env(safe-area-inset-*)`), prevent sticky bars from consuming excessive vertical screen height, and keep table overflow contained within scrollable wrappers rather than breaking document width.

### 5. Concise, Meaningful Code Comments
- Keep comments short and focused on *why* a token, z-index layer, media query, or browser workaround exists.
- Remove decorative ASCII banners, changelog headers, and comments that merely restate the style rule or view expression immediately below them.
- Document non-obvious invariants (for example, why a specific contrast pair is locked above 4.5:1 or why a layer sits above a sticky header).

## Completion Checklist

- [ ] All 17 sections from [references/design-v2-sections.md](references/design-v2-sections.md) are present and populated with real values.
- [ ] L1-L4 surface, ink, border, accent, and semantic tokens are defined for every supported polarity.
- [ ] Body, muted, accent, and error ink pairs pass WCAG 2.1 AA contrast ratios.
- [ ] Typography, spacing, radius, elevation, and breakpoint tokens follow consistent `--ssn-*` naming.
- [ ] Copy, hierarchy, keyboard focus, touch target size, and 320 px mobile reflow satisfy SSN Craft rules.
- [ ] No external preset site links or third-party CDN font dependencies are hardcoded without explicit approval.

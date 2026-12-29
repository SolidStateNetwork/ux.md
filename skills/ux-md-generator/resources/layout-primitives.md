# Mandatory Layout Primitives (Blood Code Enforcement Bridge)

A `UX.md` specification prevents UI drift only when every route module composes shared pure Blood layout primitives rather than ad-hoc container wrappers.

Running `blood run ux.cli.main -- scaffold UX.md --out-dir src/ux` emits five pure `caps: []` Blood `v0.0.26` modules under `namespace ux`:

- `ux_tokens.blood` — Breakpoints, shell budget, z-index scale, thresholds, and `ScrollOwner` enum
- `app_shell.blood` — `AppShell`, `NavItem`, `ViewportMode` (`Desktop`, `TabletSheet`, `MobileBar`)
- `page_header.blood` — `Breadcrumb`, `PageHeader`, `is_sticky_z_valid`
- `page_section.blood` — `SectionArchetype` (`ListIndex`, `WorkspaceDetail`, `FocusedForm`, `FullBleed`), `PageSection`, `max_width_px`
- `data_state_boundary.blood` — `DataState<T>` (`Loading`, `Empty`, `Error`, `Populated`), `show_skeleton`, `cell_fallback`

---

## 1. `AppShell` (`app_shell.blood`): Persistent frame and scroll owner

**Responsibility:** Enforces the sidebar, topbar, and inspector geometry from Section 1 and owns the primary scroll container from Section 2.

```blood
pub enum ViewportMode {
    Desktop,
    TabletSheet,
    MobileBar
}

pub struct AppShell {
    pub active_nav_id: str,
    pub inspector_open: bool,
    pub nav_items: Vec<NavItem>
}
```

**Invariants:**
- Owns responsive panel collapse below `shell_budget.collapse_priority` via `resolve_viewport(width_px: u64) -> ViewportMode`.
- Reserves scroll padding whenever a mobile bottom navigation bar is fixed.
- Closes open overlays/inspectors via `handle_escape`.

---

## 2. `PageHeader` (`page_header.blood`): Title, breadcrumb, and primary CTA slot

**Responsibility:** Places every page's title, breadcrumb trail, and primary CTA at consistent coordinates.

```blood
pub struct Breadcrumb {
    pub label: str,
    pub href: Option<str>
}

pub struct PageHeader {
    pub title: str,
    pub description: Option<str>,
    pub breadcrumbs: Vec<Breadcrumb>,
    pub primary_action_label: Option<str>
}
```

**Invariants:**
- Do not place a page's primary creation CTA at the bottom of a data table when `PageHeader` owns `primary_action_label`.
- Below `768px`, primary actions stay compact top-right or stack full-width below the title with `>= 8px` gap.

---

## 3. `PageSection` (`page_section.blood`): Max-width and rhythm wrapper

**Responsibility:** Enforces the page archetype's maximum width (`ListIndex: 1280px`, `WorkspaceDetail: 1280px`, `FocusedForm: 640px`, `FullBleed: 0`) via `max_width_px`.

```blood
pub enum SectionArchetype {
    ListIndex,
    WorkspaceDetail,
    FocusedForm,
    FullBleed
}

pub struct PageSection {
    pub archetype: SectionArchetype,
    pub has_toolbar: bool
}
```

---

## 4. `DataStateBoundary` (`data_state_boundary.blood`): Type-checked 4-state matrix

**Responsibility:** Forces every data-fetching view to model `Loading`, `Empty`, `Error`, and `Populated` exhaustively in Blood's type system.

```blood
pub enum DataState<T> {
    Loading { elapsed_ms: u64 },
    Empty { title: str, description: str, cta_label: Option<str> },
    Error { reason: str },
    Populated { value: T }
}
```

**Invariants:**
- `show_skeleton(elapsed_ms: u64) -> bool` suppresses shimmer skeletons below `150ms` and renders them at `>= 150ms` with reserved geometry (`CLS = 0`).
- `cell_fallback(raw: Option<str>) -> str` returns `"-"` for null or empty table cells.
- `DataState.Error` renders a persistent in-place retry action and does not auto-dismiss.

# Native Dashboard UX — QA Verification Gate & Common Traps

Run this checklist before declaring any dashboard task complete. Every item is a binary **PASS / FAIL** check. If any item fails, fix it before finishing.

---

## 1. Non-Negotiable Pass/Fail Checklist

### A. Shell & Navigation
- [ ] **Zero Desktop Top Bar**: At `>= 768px`, navigation lives in the left sidebar (`256px`) and `<main>` starts directly with the page `<h1>` (no redundant sticky desktop header bar).
- [ ] **Mobile Scroll Header**: At `< 768px`, header is transparent at scroll top (`y = 0`) and gains blur + hairline border when scrolled.
- [ ] **Mobile Bottom Nav Cap**: Fixed bottom tab bar has **<= 5 slots**, includes `env(safe-area-inset-bottom)`, and routes overflow items into a `More` `NativeSheet`.
- [ ] **Bottom Clearance**: Scrolling to the very bottom on `375px` mobile leaves the last card and pagination fully visible above the fixed Bottom Tab Bar (zero overlap).

### B. Surface Hierarchy & Anti-Card-Soup
- [ ] **Calm Canvas Separation**: Light mode canvas is subtly tinted relative to pure-white cards; Dark mode cards are visibly lifted above deep-charcoal canvas without neon borders.
- [ ] **Zero Box-in-Box**: Floating search, segmented controls, filter pills, and loading skeletons sit directly on the canvas—never wrapped in an extra bordered card.
- [ ] **Unified KPIs**: Secondary KPIs (3–6 figures) are grouped into a single `radius: 20px` divided strip rather than scattered separate stat cards.
- [ ] **External Section Headers**: `<h2>` section titles and `View all >` links sit *outside above* their card surfaces.
- [ ] **Consistent Radius Scale**: Stage (`24px`), Cards/Lists/Tables (`22px`), Strips/Banners (`20px`), Controls/Badges (`9999px`).

### C. Controls, Scrolling & Data Presentation
- [ ] **Unified Control Height**: Search input, Segmented Control, and Custom Select all match `44px` height and pill geometry (no raw unstyled `<select>`).
- [ ] **Unclipped, Scrollbar-Hidden Pill Strips**: Horizontal filter pill rows have **no visible scrollbar** in Chrome/Firefox/Safari and **zero clipped top/bottom borders or focus rings**.
- [ ] **True Dual-Mode Data**: At `375px` mobile, tabular collections render as a grouped inset list (`0` horizontal page overflow); at `1280px` desktop, they render as a spacious, aligned `<Table>`.
- [ ] **Tabular Numbers**: Every currency, count, KPI, percentage, and timestamp uses `font-variant-numeric: tabular-nums`.
- [ ] **Minimalist Status**: Status indicators use a `6px` dot + colored text label, not loud solid badge boxes.

### D. Modals, States, A11y & Preservation
- [ ] **Adaptive `NativeSheet`**: Inspect/create/confirm flows dock as a bottom sheet (`rounded-t 28px` + drag handle) on mobile and morph into a centered dialog (`rounded 24px`) on `>= 640px`, with `Escape` close and scroll lock.
- [ ] **All 3 Data States Implemented**: Loading (shaped skeletons), Empty (with Reset/CTA), and Error (with working Retry) are present and styled in the same design language.
- [ ] **Accessibility & Motion**: Interactive touch targets are `>= 40–44px`, keyboard `focus-visible` rings are visible, `prefers-reduced-motion` is respected, and contrast meets AA (`>= 4.5:1`).
- [ ] **Brownfield Preservation**: Existing project brand color, UI locale/language, data hooks, form validation, and business logic remain intact.

---

## 2. Verification Matrix (Must Check Before Done)

1. **Viewports**:
   - Mobile `375 x 812` — verify zero horizontal page overflow (`document.documentElement.scrollWidth <= window.innerWidth`), bottom nav clearance, inset list readability, and bottom sheet safe-area padding.
   - Desktop `1280 x 800` — verify sidebar + no desktop top bar, spacious table column alignment, and centered dialog morphing.
2. **Themes**:
   - Light Mode & Dark Mode — verify surface contrast, hairline borders, chart tooltips, and status badge legibility in both modes.
3. **Programmatic Checks**:
   - Run the project's typecheck, linter, unit/component tests, and production build. Zero new warnings or errors.

---

## 3. Common AI Agent Traps (DO vs DON'T)

| Trap | DON'T (Common Agent Failure) | DO (Native Dashboard UX Standard) |
| --- | --- | --- |
| **Undefined Theme Tokens** | Copy `bg-sidebar` or `text-brand-strong` blindly without checking if the project defines them (causes invisible text/backgrounds). | Inspect project tokens first; define `--nd-*` CSS variables or map strictly to verified existing tokens. |
| **Tailwind v4 `space-y-*` Collision** | Put `-my-1` on a horizontal pill strip inside a `space-y-3` wrapper (collapses bottom gap in Tailwind v4). | Use `flex flex-col gap-3` on the parent and `py-1` (no `-my-*`) on the scroll strip. |
| **Clipped Pill Focus/Borders** | Put `overflow-x-auto` directly on pills with outer `ring-1` and zero vertical padding (slices off top/bottom border). | Add `py-1` breathing room, use inside-box `border` on inactive pills, and hide scrollbars across all engines. |
| **Card Soup KPIs** | Render 4–6 separate bordered KPI cards stacked vertically on mobile (pushes real content below the fold). | Merge into one `radius: 20px` Unified Metrics Strip with `1px` internal hairline dividers (`2x2` mobile, `1x4` desktop). |
| **Redundant Headers** | Show page title in a sticky desktop top bar AND again as an `<h1>` inside `<main>`. | No desktop top bar at all; let `<h1>` sit cleanly at the top of `<main>`. |
| **Squeezed Mobile Tables** | Force users to horizontally scroll a 6-column table on a `375px` phone. | Render a grouped inset list on `< 768px` and switch to `<Table>` on `>= 768px`. |
| **Browser `confirm()` / Rigid Modal** | Use `window.confirm()` or a tiny centered box on mobile for forms/confirmations. | Use `NativeSheet` (bottom sheet on mobile with sticky footer, centered dialog on `sm+`). |
| **Locale & Brand Hijacking** | Redesign an Indonesian fintech app with English labels and generic Tailwind blue. | Preserve the project's exact language/i18n keys and brand primary color discovered during Audit. |

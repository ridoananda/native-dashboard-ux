# Native Dashboard UX — Component Blueprints & Interaction Spec

Stack-agnostic structural blueprints using semantic HTML and CSS Custom Properties (`--nd-*` from `tokens.md`). Translate classes/syntax directly into your project's styling system (Tailwind v3/v4, CSS Modules, MUI, Chakra, Vue/Svelte scoped CSS, etc.) while preserving exact geometry, spacing, states, and accessibility contracts.

---

## Motion & Accessibility Defaults (Apply Globally)

```css
/* Reduced motion: always respect user preference */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* Consistent focus ring for keyboard navigation */
:where(button, a, input, select, [tabindex]):focus-visible {
  outline: 2px solid var(--nd-brand-accent);
  outline-offset: 2px;
}
```
- **Minimum touch target**: `40px–44px` height/width on all mobile interactive elements.
- **Tactile feedback**: Primary/quick-action buttons use subtle press scale (`transform: scale(0.97)` on `:active`, `150ms var(--nd-ease-out)`).
- **Pending/Loading buttons**: Disable pointer events, set `aria-busy="true"`, preserve button width so layout does not jump, and swap icon for a compact spinner.

---

## 1. Adaptive App-Like Shell

**Rules**:
- **Desktop (`>= 768px`)**: Sticky left sidebar (`width: 256px`, `height: 100dvh`), **zero sticky top header bar**. Page `<h1>` breathes directly at the top of `<main>` (`padding-top: 32px`).
- **Mobile (`< 768px`)**: Sticky top header (`height: 56px`) that is **transparent at scroll `y <= 8px`** and transitions to blurred glass + hairline bottom border on scroll; fixed Bottom Tab Bar (`height: 66px + safe-area-inset-bottom`, **max 5 slots**). If `> 5` routes, slot 5 is `More` opening a `NativeSheet`.
- **Main bottom clearance**: `<main>` MUST have `padding-bottom: calc(96px + env(safe-area-inset-bottom))` on mobile so the fixed Bottom Tab Bar never covers the last card or pagination.

```html
<div class="nd-shell">
  <!-- Desktop Sidebar (hidden < 768px) -->
  <aside class="nd-sidebar" aria-label="Primary Navigation">
    <div class="nd-sidebar-brand"><!-- Logo + Workspace name (height: 64px) --></div>
    <div class="nd-sidebar-cta"><!-- Single primary pill CTA (height: 44px) --></div>
    <nav class="nd-sidebar-nav">
      <!-- Nav items: min-height 44px, radius 12px, active bg: var(--nd-primary-soft) -->
    </nav>
    <div class="nd-sidebar-footer"><!-- Account summary + Theme toggle + Status --></div>
  </aside>

  <!-- Main Column -->
  <div class="nd-main-col">
    <!-- Mobile-Only Header (hidden >= 768px) -->
    <header class="nd-mobile-header" data-scrolled="false">
      <div class="nd-mobile-header-left"><!-- Logo/Back + Page Title --></div>
      <div class="nd-mobile-header-right"><!-- Compact status/theme/action --></div>
    </header>

    <main class="nd-main">
      <!-- Page Content -->
    </main>
  </div>

  <!-- Mobile Bottom Tab Bar (hidden >= 768px, max 5 slots) -->
  <nav class="nd-bottom-nav" aria-label="Mobile Navigation">
    <!-- Up to 5 items; active icon sits inside a 48x28px pill with var(--nd-primary-soft) -->
  </nav>
</div>
```

```css
.nd-shell {
  display: flex;
  min-height: 100dvh;
  background: var(--nd-canvas);
  color: var(--nd-text);
}
.nd-sidebar {
  display: none;
  position: sticky;
  top: 0;
  height: 100dvh;
  width: var(--nd-sidebar-w);
  flex-shrink: 0;
  flex-direction: column;
  background: var(--nd-sidebar);
  border-right: 1px solid var(--nd-border);
}
.nd-main-col { display: flex; flex: 1; min-width: 0; flex-direction: column; }
.nd-mobile-header {
  position: sticky;
  top: 0;
  z-index: var(--nd-z-header);
  height: var(--nd-mobile-header-h);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 16px;
  border-bottom: 1px solid transparent;
  background: transparent;
  transition: background-color var(--nd-dur-base) ease, border-color var(--nd-dur-base) ease;
}
.nd-mobile-header[data-scrolled="true"] {
  background: var(--nd-glass);
  border-bottom-color: var(--nd-border);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}
.nd-main {
  width: 100%;
  max-width: var(--nd-content-max-w);
  margin: 0 auto;
  flex: 1;
  padding: 8px 16px calc(96px + env(safe-area-inset-bottom));
}
.nd-bottom-nav {
  position: fixed;
  inset: auto 0 0 0;
  z-index: var(--nd-z-bottom-nav);
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  align-items: center;
  min-height: var(--nd-bottom-nav-h);
  padding: 0 6px env(safe-area-inset-bottom);
  background: var(--nd-glass);
  border-top: 1px solid var(--nd-border);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
}
@media (min-width: 768px) {
  .nd-sidebar { display: flex; }
  .nd-mobile-header, .nd-bottom-nav { display: none; }
  .nd-main { padding: 32px 24px 48px; }
}
```
- **Scroll listener contract**: Toggle `data-scrolled="true"` when `window.scrollY > 8` using a `{ passive: true }` scroll listener (clean up on unmount).

---

## 2. Primary Stage Card, Actionable Alert Strip & Unified Metrics Strip

- **Primary Stage (`radius: 24px`)**: `padding: 20px` (`24px` on `>= 640px`), `background: var(--nd-surface)`, `border: 1px solid var(--nd-border)`, `box-shadow: var(--nd-shadow-card)`.
  - Headline grid: 2 columns separated by `border-left: 1px solid var(--nd-border)`. All figures use `font-variant-numeric: tabular-nums`.
  - **4-Action Circular Quick Bar** (optional for overview): `border-top: 1px solid var(--nd-border)`, `padding-top: 20px`, 4 equal columns; each icon sits in a `48x48px` circle (`radius: 9999px`). Slot 1 uses `var(--nd-primary)` fill; slots 2–4 use `var(--nd-surface-muted)` with hover `var(--nd-surface-hover)`.
- **Actionable Alert Strip (`radius: 20px`)**: Single full-width `<button>` or `<a>`, `display: flex; align-items: center; gap: 14px; padding: 14px 16px`, `background: var(--nd-surface)`, `border: 1px solid var(--nd-border)`. Left: `40px` circle tinted with semantic soft token (`--nd-warning-soft` / `--nd-info-soft`). Middle: bold `14px` title + `13px` muted subtitle. Right: `16px` chevron.
- **Unified Metrics Strip (`radius: 20px`)**: Single card containing 3–6 KPI cells (`grid-template-columns: repeat(2, 1fr)` on mobile; `repeat(4, 1fr)` on `>= 1024px`). Use `1px` internal hairline dividers (`var(--nd-border)`) instead of separate cards.

---

## 3. Floating Controls, Segmented Control, Custom Select & Unclipped Pill Strip

**Strict Rules**:
1. **Never wrap controls in an outer card**—place them directly on `--nd-canvas`.
2. **Unified control height**: Search input, Segmented Control, and Custom Select MUST share `height: 44px` and `border-radius: 9999px`.
3. **Clear button**: Floating Pill Search MUST show an accessible clear (`X`) button (`32x32px` hit area) whenever input is non-empty.
4. **Segmented Control**: Use only for **2–4 short mutually exclusive options** (e.g., `All / Paid / Pending`). If labels exceed 12 chars or count > 4, switch to the horizontal pill strip or Custom Select.
5. **Custom Select**: Never mix raw unstyled browser `<select>` beside `44px` rounded pills. Either style a custom popover/sheet select (preferred for multi-option/searchable lists) or wrap native `<select>` with `appearance: none`, `height: 44px`, `border-radius: 9999px`, `background: var(--nd-surface)`, `border: 1px solid var(--nd-border)`, and a custom trailing chevron icon.
6. **Horizontal Scrollable Pill Strip (Strict Anti-Clipping & Scrollbar Rule)**:
   - Always hide scrollbars cross-browser (`scrollbar-width: none; -ms-overflow-style: none;` and `::-webkit-scrollbar { display: none; }`).
   - Because CSS `overflow-x: auto` implicitly clips `overflow-y`, **always** give the strip vertical breathing room (`padding-block: 4px`) and use `border: 1px solid var(--nd-border)` (inside border-box) on inactive pills instead of outer `box-shadow`/`ring`.
   - **Tailwind v4 trap**: Never apply negative vertical margin (`-my-*`) to a direct child of a `space-y-*` container—Tailwind v4's `:where()`-scoped `space-y-*` has zero specificity and collapses the gap to the next card. Use `flex-col gap-*` on the parent instead.

```css
.nd-pill-strip {
  display: flex;
  gap: 6px;
  overflow-x: auto;
  padding: 4px 16px;
  margin-inline: -16px; /* Bleed edge-to-edge on mobile */
  scrollbar-width: none;
  -ms-overflow-style: none;
}
.nd-pill-strip::-webkit-scrollbar { display: none; }
@media (min-width: 640px) {
  .nd-pill-strip { padding: 4px 4px; margin-inline: -4px; }
}
.nd-pill {
  flex-shrink: 0;
  min-height: 38px;
  padding: 0 16px;
  border-radius: var(--nd-radius-pill);
  border: 1px solid var(--nd-border);
  background: var(--nd-surface);
  color: var(--nd-text-muted);
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color var(--nd-dur-fast), color var(--nd-dur-fast), border-color var(--nd-dur-fast);
}
.nd-pill[aria-selected="true"],
.nd-pill[aria-pressed="true"] {
  background: var(--nd-primary);
  border-color: var(--nd-primary);
  color: var(--nd-primary-foreground);
}
```

---

## 4. Dual-Mode Data Presentation (Mobile Inset List <-> Desktop Table) + External Pagination

### External Section Header
Place `<h2>` and optional `View all >` link **outside above** the surface (`margin-bottom: 10px; padding-inline: 4px; display: flex; justify-content: space-between; align-items: center`).

### Mobile Grouped Inset List (`< 768px`)
- Container: `border-radius: 22px`, `background: var(--nd-surface)`, `border: 1px solid var(--nd-border)`, `overflow: hidden`.
- Row (`<button>` or `<a>`, `width: 100%`, `padding: 14px 16px`, `border-bottom: 1px solid var(--nd-border)` except last):
  - **Left**: `40x40px` circular semantic icon/avatar (`background: var(--nd-surface-muted)`).
  - **Middle** (`min-width: 0; flex: 1`): Single-line truncated title (`14px`, `font-weight: 600`) + single-line muted metadata (`13px`).
  - **Right** (`flex-shrink: 0; text-align: right`): Bold `tabular-nums` primary figure (`14px`) + minimalist `StatusBadge`.
  - Active tap state: `background: var(--nd-surface-muted)`.

### Complete Desktop Table (`>= 768px`)
Never leave desktop table styling vague—follow this exact anatomy:
- **Container**: `border-radius: 22px`, `background: var(--nd-surface)`, `border: 1px solid var(--nd-border)`, `box-shadow: var(--nd-shadow-card)`, `overflow: hidden`.
- **Header (`<thead>`)**:
  - `height: 44px`, `border-bottom: 1px solid var(--nd-border)`, subtle tint or transparent background.
  - Text: `12px–13px`, `font-weight: 600`, `color: var(--nd-text-muted)`, left-aligned for text/status, **right-aligned for numbers/currency and actions**.
- **Rows (`<tbody> tr`)**:
  - `min-height: 56px`, `border-bottom: 1px solid var(--nd-border)` (none on last row), `padding: 14px 16px` per cell (`padding-left: 20px` on first cell, `padding-right: 20px` on last cell).
  - Hover state: `background: var(--nd-surface-muted)` (or subtle `rgba` hover), `cursor: pointer` when rows open a detail sheet/page.
  - Keyboard accessibility: If the row is clickable, either place a primary interactive link/button inside the primary cell or support `tabIndex={0}` + `Enter`/`Space` activation (avoiding nested interactive triggers firing twice via `stopPropagation()` on inline row buttons).
- **Row Actions (Rightmost Column)**:
  - Compact soft secondary pill buttons (`height: 34px–36px`, `padding: 0 12px`, `radius: 9999px`, `background: var(--nd-surface-muted)`, hover `var(--nd-surface-hover)`), never tiny unstyled outline boxes.

```html
<div class="nd-table-card">
  <table class="nd-table">
    <thead>
      <tr>
        <th scope="col">Customer</th>
        <th scope="col">Status</th>
        <th scope="col" class="nd-num">Amount</th>
        <th scope="col" class="nd-num">Date</th>
        <th scope="col" class="nd-actions"><span class="sr-only">Actions</span></th>
      </tr>
    </thead>
    <tbody>
      <tr tabindex="0">
        <td>
          <div class="nd-cell-primary">
            <span class="nd-avatar">AR</span>
            <div>
              <div class="nd-cell-title">Alya Rahma</div>
              <div class="nd-cell-meta">alya@company.com</div>
            </div>
          </div>
        </td>
        <td><!-- StatusBadge --></td>
        <td class="nd-num nd-strong">Rp 2.450.000</td>
        <td class="nd-num nd-muted">08 Dec 2026</td>
        <td class="nd-actions">
          <button type="button" class="nd-btn-soft">Inspect</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

### External Pagination
Placed **outside below** the list/table (`padding-inline: 4px`, `margin-top: 12px`):
- Left: `Page X of Y (N items)` (`13px`, `var(--nd-text-muted)`, `tabular-nums`).
- Right: `Previous` & `Next` secondary pill buttons (`height: 40px`, `padding: 0 14px`, `radius: 9999px`, disabled opacity `0.45`).

---

## 5. Adaptive `NativeSheet` (Mobile Bottom Sheet <-> Desktop Centered Dialog)

**Anatomy (All 4 parts mandatory)**:
1. **Backdrop**: Fixed inset `0`, `background: var(--nd-overlay)`, `backdrop-filter: blur(4px)`, clicking backdrop closes sheet (unless busy/unsaved guard).
2. **Mobile Drag Handle** (`hidden >= 640px`): Centered `40x4px` pill (`var(--nd-border-strong)`), `margin: 10px auto 4px`.
3. **Header (Non-scrolling)**: Title (`18px`, bold) + optional 1-line description + `36x36px` circular Close (`X`) button on top-right.
4. **Body (Scrollable)**: `overflow-y: auto; flex: 1; padding: 16px 20px`.
5. **Sticky Footer (Non-scrolling, when actions exist)**: `border-top: 1px solid var(--nd-border)`, `padding: 14px 20px`, `padding-bottom: max(16px, env(safe-area-inset-bottom))` on mobile. Secondary/Cancel pill on left, Primary/Destructive pill on right (full-width stacked or 50/50 on narrow mobile).

**Interaction & A11y Contract**:
- `role="dialog"`, `aria-modal="true"`, `aria-labelledby` pointing to sheet title.
- Lock body scroll while open; close on `Escape`; trap keyboard focus inside and restore focus to trigger element on close.
- Max height: `90dvh` on mobile (`85dvh` desktop), `max-width: 512px` (`640px` for wide forms) on `>= 640px`.

```css
.nd-sheet {
  position: fixed;
  inset: auto 0 0 0;
  z-index: var(--nd-z-sheet);
  display: flex;
  flex-direction: column;
  max-height: 90dvh;
  width: 100%;
  overflow: hidden;
  border-radius: var(--nd-radius-sheet-mobile) var(--nd-radius-sheet-mobile) 0 0;
  background: var(--nd-surface);
  border-top: 1px solid var(--nd-border);
  box-shadow: var(--nd-shadow-sheet);
}
@media (min-width: 640px) {
  .nd-sheet {
    inset: 50% auto auto 50%;
    transform: translate(-50%, -50%);
    max-width: 512px;
    max-height: 85dvh;
    border-radius: var(--nd-radius-stage);
    border: 1px solid var(--nd-border);
  }
}
```

---

## 6. Minimalist Status Badge, Copy Button & Toast Feedback

### Minimalist Status Badge
Tiny semantic dot (`6px`) + colored label (`13px`, `font-weight: 500`), **avoiding noisy solid-filled rectangular pill boxes**:
```html
<span class="nd-status" data-tone="success">
  <span class="nd-status-dot" aria-hidden="true"></span>
  Paid
</span>
```
- `success`: text `--nd-success`, dot `--nd-success-dot`
- `warning`: text `--nd-warning`, dot `--nd-warning-dot`
- `danger`: text `--nd-danger`, dot `--nd-danger-dot`
- `info`: text `--nd-info`, dot `--nd-info-dot`
- `neutral`: text `--nd-text-muted`, dot `--nd-text-subtle`

### Copy Button
Inline `32–36px` circular icon button next to IDs/addresses/keys. On click, swap Copy icon -> Check icon (`--nd-success`) for `1800ms` with `aria-label="Copied"` live feedback.

### Toast / Transient Feedback
Floating pill/rounded-20px banner (`z-index: var(--nd-z-toast)`), positioned `bottom: 24px; right: 24px` on desktop and `top: 64px` (or above bottom nav) centered on mobile. Auto-dismiss non-critical toasts in `3–4s`; include `role="status"` (`aria-live="polite"`).

---

## 7. Three Mandatory Data States

Every async section or page MUST implement all three states cleanly:

1. **Loading (Shaped Skeleton — Zero Extra Outer Wrappers)**:
   - Render shaped pulse/shimmer blocks directly on `--nd-canvas` matching the exact radius of the real content (`24px` stage, `20px` metrics strip, `22px` list/table block). Never wrap a skeleton inside an extra bordered card.
2. **Empty State (`radius: 22px` card)**:
   - Centered inside `--nd-surface` (`padding: 40px 24px`): `48px` circular muted icon badge, concise title (`16px` bold), 1–2 line helpful description (`14px` muted), and a clear action pill (`Reset filters` when filtered, or primary create CTA when collection is truly empty).
3. **Error State (`radius: 22px` card)**:
   - Centered inside `--nd-surface` (`padding: 36px 24px`): `48px` circular `--nd-danger-soft` icon badge, human-readable error message (never raw stack traces), and a working secondary/primary `Retry` pill button (`height: 40–44px`).

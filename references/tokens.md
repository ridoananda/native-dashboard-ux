# Native Dashboard UX — Universal Semantic Token Spec

A stack-agnostic token architecture so any AI agent (Vanilla CSS, Tailwind v3/v4, CSS Modules, MUI, Chakra, AntD, Vue, Svelte, Blade, etc.) produces the same calm surface hierarchy, organic geometry, and crisp contrast across Light and Dark modes.

---

## 1. Adaptation Rule (Read Before Defining Tokens)

1. **Brownfield (Existing Project)**:
   - Inspect the project's existing theme file (`globals.css`, `tokens.css`, `tailwind.config.*`, MUI `createTheme`, etc.) first.
   - **Preserve the project's brand color** (`--nd-primary`, `--nd-primary-foreground`, `--nd-brand-accent`). Never overwrite an established brand palette with generic blue/indigo.
   - Map `--nd-*` roles onto the project's existing CSS variables or theme keys if they already exist; only add missing surface, border, or status tokens.
2. **Greenfield (New Project)**:
   - Use the neutral baseline tokens below and plug the user's requested brand hue into `--nd-primary` and `--nd-brand-accent`.

---

## 2. Surface Elevation & Contrast Formula

The "calm, native" look relies on **subtle surface separation** rather than heavy drop shadows or thick borders:

- **Light Mode**:
  - Canvas (`--nd-canvas`) is **2–4% darker** than elevated cards (`--nd-surface`).
  - Cards (`--nd-surface`) are pure or near-pure white, separated from the canvas by a delicate `1px` hair-line border/ring (`--nd-border`) and a barely perceptible micro-shadow (`--nd-shadow-card`).
  - Inset/control surfaces (`--nd-surface-muted`) sit slightly recessed (`3–6%` darker than white) for segmented control tracks, icon badges, and secondary pill buttons.
- **Dark Mode**:
  - Canvas (`--nd-canvas`) is a deep neutral charcoal (never harsh `#000000` unless OLED-requested; target ~`#0B0C0F`–`#101216`).
  - Cards (`--nd-surface`) are **4–7% lighter** than the canvas so hierarchy is felt without glowing neon borders.
  - Hair-line borders (`--nd-border`) use low-opacity white (`rgba(255, 255, 255, 0.08–0.11)`).
- **Accessibility Floor**:
  - Primary text (`--nd-text`) vs surface: **>= 7:1** (AAA target, minimum 4.5:1).
  - Muted text (`--nd-text-muted`) vs surface: **>= 4.5:1** (AA).
  - Status text & interactive borders/focus rings: **>= 3:1** for non-text UI, **>= 4.5:1** for status labels.

---

## 3. Baseline CSS Custom Properties (Copy-Ready Starter)

Provide both **Hex/RGBA fallbacks** and **OKLCH** values so it works in every browser and preprocessor.

```css
:root {
  /* === Surfaces === */
  --nd-canvas: #f4f5f7;                 /* Page background (subtle neutral tint) */
  --nd-surface: #ffffff;                /* Primary cards, tables, sheets, floating inputs */
  --nd-surface-muted: #eceef2;          /* Segmented tracks, secondary pills, icon badges */
  --nd-surface-hover: #e4e7ed;          /* Hover state for secondary controls & table rows */
  --nd-sidebar: #ffffff;                /* Desktop sidebar surface (can match --nd-surface) */
  --nd-glass: rgba(244, 245, 247, 0.85);/* Mobile scrolled header & bottom bar backdrop */
  --nd-overlay: rgba(15, 23, 42, 0.45); /* Sheet / dialog backdrop */

  /* === Borders === */
  --nd-border: rgba(15, 23, 42, 0.09);        /* Hair-line card ring & dividers */
  --nd-border-strong: rgba(15, 23, 42, 0.16); /* Input borders on hover, active dividers */

  /* === Typography === */
  --nd-text: #0f172a;                   /* Primary ink */
  --nd-text-muted: #5b6474;             /* Secondary labels, timestamps, metadata */
  --nd-text-subtle: #7c8596;            /* Placeholders, disabled captions */

  /* === Brand (Replace with project brand color) === */
  --nd-primary: #18181b;                /* Primary CTA fill, active filter pill */
  --nd-primary-foreground: #ffffff;     /* Text/icon on --nd-primary */
  --nd-primary-soft: rgba(24, 24, 27, 0.10); /* Active nav pill, soft highlight */
  --nd-brand-accent: #2563eb;           /* Links ("View all"), highlighted key figure, focus ring */

  /* === Semantic Status (Dot + Label, never noisy solid boxes) === */
  --nd-success: #15803d;
  --nd-success-dot: #22c55e;
  --nd-success-soft: rgba(34, 197, 94, 0.12);

  --nd-warning: #b45309;
  --nd-warning-dot: #f59e0b;
  --nd-warning-soft: rgba(245, 158, 11, 0.14);

  --nd-danger: #b91c1c;
  --nd-danger-dot: #ef4444;
  --nd-danger-soft: rgba(239, 68, 68, 0.12);

  --nd-info: #1d4ed8;
  --nd-info-dot: #3b82f6;
  --nd-info-soft: rgba(59, 130, 246, 0.12);

  /* === Geometry (Organic Radius Scale) === */
  --nd-radius-sheet-mobile: 28px;       /* Top corners of mobile bottom sheet */
  --nd-radius-stage: 24px;              /* Primary hero/stage card, desktop dialog */
  --nd-radius-card: 22px;               /* Inset lists, tables, forms, empty/error states */
  --nd-radius-strip: 20px;              /* Unified metrics strips, alert banners, skeletons */
  --nd-radius-item: 12px;               /* Sidebar nav items, compact menu rows */
  --nd-radius-pill: 9999px;             /* Search, segmented controls, pills, CTAs, icon badges */

  /* === Elevation === */
  --nd-shadow-card: 0 1px 2px rgba(15, 23, 42, 0.04);
  --nd-shadow-control: 0 1px 2px rgba(15, 23, 42, 0.06);
  --nd-shadow-sheet: 0 24px 48px -12px rgba(15, 23, 42, 0.22);

  /* === Layout & Z-Index === */
  --nd-sidebar-w: 256px;                /* 16rem */
  --nd-mobile-header-h: 56px;           /* 3.5rem */
  --nd-bottom-nav-h: 66px;
  --nd-content-max-w: 1024px;           /* 64rem; up to 1280px for dense admin tables */
  --nd-control-h: 44px;                 /* 2.75rem touch-friendly control height */
  --nd-z-header: 30;
  --nd-z-bottom-nav: 40;
  --nd-z-sheet: 50;
  --nd-z-toast: 60;

  /* === Motion === */
  --nd-ease-out: cubic-bezier(0.22, 1, 0.36, 1);
  --nd-dur-fast: 150ms;
  --nd-dur-base: 200ms;
  --nd-dur-sheet: 260ms;
}

.dark,
[data-theme="dark"] {
  --nd-canvas: #0c0d10;
  --nd-surface: #15171c;
  --nd-surface-muted: #1e2128;
  --nd-surface-hover: #262a33;
  --nd-sidebar: #111318;
  --nd-glass: rgba(12, 13, 16, 0.86);
  --nd-overlay: rgba(0, 0, 0, 0.65);

  --nd-border: rgba(255, 255, 255, 0.09);
  --nd-border-strong: rgba(255, 255, 255, 0.16);

  --nd-text: #f3f4f6;
  --nd-text-muted: #9ca3af;
  --nd-text-subtle: #6b7280;

  --nd-primary: #f3f4f6;
  --nd-primary-foreground: #0c0d10;
  --nd-primary-soft: rgba(255, 255, 255, 0.11);
  --nd-brand-accent: #60a5fa;

  --nd-success: #4ade80;
  --nd-success-dot: #22c55e;
  --nd-success-soft: rgba(34, 197, 94, 0.16);

  --nd-warning: #fbbf24;
  --nd-warning-dot: #f59e0b;
  --nd-warning-soft: rgba(245, 158, 11, 0.16);

  --nd-danger: #f87171;
  --nd-danger-dot: #ef4444;
  --nd-danger-soft: rgba(239, 68, 68, 0.16);

  --nd-info: #60a5fa;
  --nd-info-dot: #3b82f6;
  --nd-info-soft: rgba(59, 130, 246, 0.16);

  --nd-shadow-card: 0 1px 2px rgba(0, 0, 0, 0.25);
  --nd-shadow-control: 0 1px 3px rgba(0, 0, 0, 0.35);
  --nd-shadow-sheet: 0 24px 48px -12px rgba(0, 0, 0, 0.6);
}
```

---

## 4. Typography & Numeric Discipline

- **Font stack**: Inherit project sans-serif (`Inter`, `Plus Jakarta Sans`, `Geist`, or native system stack `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`).
- **Type Scale**:
  - Page `<h1>`: `24px` mobile -> `28px` desktop (`font-weight: 700`, `letter-spacing: -0.025em`, `line-height: 1.2`).
  - Section `<h2>` (external, above cards): `16px` (`font-weight: 700`, `letter-spacing: -0.015em`).
  - Stage Hero Metric: `22px` mobile -> `28px–32px` desktop (`font-weight: 700`, `letter-spacing: -0.025em`).
  - Body / Table Cell / Row Title: `14px` (`0.875rem`).
  - Metadata / Badge / Pill / Table Header: `13px` (`0.8125rem`).
- **Mandatory `font-variant-numeric: tabular-nums`**: Apply to every currency amount, percentage, counter, KPI, rate, ID, and timestamp so numbers align vertically and never jitter on live updates.

---

## 5. Framework Mapping Quick Reference

| Semantic Role | Tailwind v4 / shadcn | Tailwind v3 | Vanilla CSS / MUI / Chakra |
| --- | --- | --- | --- |
| Canvas | `bg-muted/35 dark:bg-background` | `bg-slate-100/70 dark:bg-zinc-950` | `background: var(--nd-canvas)` |
| Elevated Card | `bg-card shadow-xs ring-1 ring-border/70` | `bg-white shadow-sm ring-1 ring-slate-900/10 dark:bg-zinc-900 dark:ring-white/10` | `background: var(--nd-surface); border: 1px solid var(--nd-border); box-shadow: var(--nd-shadow-card)` |
| Muted Control Track | `bg-secondary/80` | `bg-slate-200/70 dark:bg-zinc-800` | `background: var(--nd-surface-muted)` |
| Brand Accent Text | `text-primary` (or custom `--nd-brand-accent`) | `text-blue-600 dark:text-blue-400` | `color: var(--nd-brand-accent)` |
| Tabular Numbers | `tabular-nums` | `tabular-nums` | `font-variant-numeric: tabular-nums` |

> **Compatibility Warning (Tailwind v3 vs v4)**:
> - `shadow-xs` exists in Tailwind **v4**; in Tailwind **v3**, use `shadow-sm` or custom `var(--nd-shadow-card)`.
> - Never assume `bg-sidebar` or `text-brand-strong` exists unless you verified them in the project's CSS/theme config! Always define or map them explicitly.

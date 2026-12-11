---
name: native-dashboard-ux
description: >-
  Stack-agnostic design system and UX architecture for building calm, mobile-first,
  native-feeling web dashboards (SaaS portals, user panels, admin consoles, analytics
  hubs, fintech apps) in any frontend framework or CSS stack. Enforces calm surface
  hierarchy, zero card soup, adaptive app-like navigation, floating ergonomic controls,
  dual-mode mobile inset lists and desktop tables, adaptive bottom-sheet/dialog flows,
  and measurable QA verification. Use when creating a new dashboard, redesigning a
  cluttered or legacy admin/user dashboard, or establishing a cohesive UI/UX system
  across dashboard routes.
---

# Native Dashboard UX

A **stack-agnostic** UX concept and design system for building **calm, native-feeling, mobile-first web dashboards** that adapt cleanly to **any tech stack** (React, Next.js, Vue, Nuxt, Svelte, Angular, Laravel/Blade, Vanilla HTML/CSS, Tailwind v3/v4, CSS Modules, MUI, Chakra, AntD) across Light and Dark modes, mobile and desktop viewports, and both user-facing and admin-heavy workflows.

## Reference Library (Progressive Disclosure)

Read the relevant reference file(s) before writing code—never guess token values, component anatomy, or QA rules:

| Reference | When to Read |
| --- | --- |
| [references/tokens.md](./references/tokens.md) | **Always read first** for Light/Dark semantic tokens (`--nd-*`), contrast & elevation rules, typography scale, and framework mappings. |
| [references/archetypes.md](./references/archetypes.md) | When designing page layouts: **Overview** (SaaS/fintech/admin), **Collection/CRUD**, **Detail**, **Settings/Form**, **Analytics/Charts**, **Dense Admin/Bulk Ops**, or **Auth/Onboarding**. |
| [references/components.md](./references/components.md) | When building shared primitives: **Adaptive Shell**, **Stage/Metrics**, **Floating Controls & Unclipped Pill Strips**, **Dual-Mode List & Complete Desktop Table**, **`NativeSheet`**, **StatusBadge**, **Toast**, and **Loading/Empty/Error States**. |
| [references/qa-checklist.md](./references/qa-checklist.md) | **Always read before finishing** to run the binary Pass/Fail QA gate and avoid common AI agent traps. |

---

## Core Design Principles (Universal, Stack-Agnostic)

1. **App-Like Chrome, Zero Redundancy**
   - **Desktop (`>= 768px`)**: Fixed/sticky left sidebar (`width: 256px`) with brand masthead, one primary pill CTA near top, soft active nav highlight, and footer account/theme/status dock. **Never add a sticky top header bar on desktop**—let the page `<h1>` breathe directly at the top of `<main>` (`padding-top: 32px`).
   - **Mobile (`< 768px`)**: Sticky top header (`height: 56px`) that is **transparent at scroll top (`scrollY <= 8px`)** and transitions to blurred glass + hairline bottom border on scroll, paired with a **fixed Bottom Tab Bar** (`height: 66px + env(safe-area-inset-bottom)`, **max 5 slots**). If the app has `> 5` routes, dedicate slot 5 to `More` opening a `NativeSheet`.
2. **Calm Surface Hierarchy & Anti "Card Soup"**
   - Separate surfaces with subtle tint + `1px` hairline borders + micro-shadows—never heavy 2px borders, stacked drop shadows, or **box-in-box** wrappers.
   - **Light mode**: Canvas is 2–4% darker than pure-white cards. **Dark mode**: Cards are 4–7% lighter than deep-charcoal canvas (no glowing neon borders).
   - **Organic Radius Scale**:
     - `28px` (top corners) — Mobile bottom sheet
     - `24px` — Primary stage / hero card & desktop dialog
     - `22px` — Inset lists, data tables, form groups, chart cards, empty/error states
     - `20px` — Unified metrics strips, actionable alert banners, loading skeleton blocks
     - `9999px` (pill) — Search bars, segmented controls, filter pills, CTAs, icon badges
   - **External Section Headers**: Place `<h2>` titles and `View all >` links **outside above** their card (`padding-inline: 4px`, `margin-bottom: 10px`), never trapped inside bordered card headers.
3. **High-Signal Overview & Unified Metrics**
   - Lead with a **Primary Stage Card (`24px`)** adapted to the domain (live headline figures + 4-action circular quick bar, or primary status/usage summary + quick actions).
   - Render urgent queues/alerts as a single tappable **Actionable Alert Strip (`20px`)** with a `40px` circular icon badge and trailing chevron.
   - Merge 3–6 secondary KPIs into **one Unified Metrics Strip (`20px`)** separated by hairline dividers (`2x2` mobile, `1x4` desktop) instead of scattering separate stat cards.
4. **Floating, Ergonomic Controls (`44px` Height)**
   - Place Floating Pill Search, Connected Segmented Controls (2–4 short options), Custom Pill Selects, and Horizontal Filter Pill Strips **directly on the canvas** (no outer filter card wrapper).
   - **Strict Unclipped Pill Strip Rule**: Always hide scrollbars cross-browser, add vertical breathing room (`padding-block: 4px`), use inside-box `border` on inactive pills (not outer `ring`/`box-shadow`), and **never apply negative vertical margins (`-my-*`) inside a Tailwind v4 `space-y-*` parent**.
5. **Dual-Mode Data Presentation (`< 768px` Inset List <-> `>= 768px` Table)**
   - **Mobile**: Grouped inset list (`22px` card with hairline row dividers): `40px` circular icon/avatar left, truncated title + muted metadata middle, bold `tabular-nums` value + minimalist status right. Whole row is tappable; zero horizontal page overflow.
   - **Desktop**: Clean, spacious `<Table>` inside a `22px` card with right-aligned numeric/action columns, clickable rows, and soft secondary pill row actions.
   - **External Pagination**: Placed outside below the list/table with `40px` pill `Previous` / `Next` buttons.
6. **Adaptive `NativeSheet` Over Rigid Modals**
   - Detail inspection, create/edit forms, multi-filter panels, and destructive confirmations use `NativeSheet`: bottom sheet (`rounded-t 28px`, drag handle, sticky footer, safe-area padding) on `< 640px`, morphing into a centered `24px` dialog on `>= 640px`. Never use `window.confirm()`.
7. **Typography, States, Motion & Accessibility**
   - Apply `font-variant-numeric: tabular-nums` to **all** currency values, counts, KPIs, percentages, IDs, and timestamps.
   - **Minimalist Status Badges**: `6px` semantic dot + colored label (`13px`), avoiding loud solid rectangular boxes.
   - **Three Mandatory Data States**: Shaped Loading Skeletons (no outer card wrapper), Empty State (with Reset/CTA), and Error State (with working Retry).
   - Maintain `>= 40–44px` interactive touch targets, clear `focus-visible` outlines, AA contrast (`>= 4.5:1`), and `prefers-reduced-motion` support.

---

## Mandatory Workflow

### Step 0: Discovery & Audit (Required Before Writing Any UI Code)
Inspect the target codebase first and record:
1. **Tech Stack & Styling**: Framework (React/Vue/Svelte/Blade/etc.), CSS system (Tailwind v3 vs v4, CSS Modules, MUI, Vanilla CSS), icon library, and existing component primitives.
2. **Theme & Brand Identity**: Existing CSS variables / theme config, primary brand color, and Light/Dark toggle mechanism. **Preserve the project's brand color** unless explicitly asked to rebrand.
3. **Locale & Copy Language**: Match the exact language/i18n system already used in the project (e.g., Indonesian stays Indonesian, English stays English).
4. **Route & Logic Inventory**: List all primary routes (max 4–5 for mobile bottom nav) vs secondary routes (`More` sheet), and note existing data hooks, validation, and permissions to preserve.

### Step 1: Establish Tokens & Adaptive Shell
- Configure semantic tokens from [references/tokens.md](./references/tokens.md) mapped cleanly onto the project's styling stack (never reference undefined classes like `bg-sidebar` or `text-brand-strong`).
- Build or align the Adaptive Shell (desktop sidebar, mobile scroll-aware header, bottom tab bar + `More` sheet, auth loading skeleton) before refactoring individual pages.

### Step 2: Standardize Shared Primitives
- Implement or align reusable primitives from [references/components.md](./references/components.md): `NativeSheet`, `StatusBadge`, `ErrorState`, `EmptyState`, `CopyButton`, `Pagination`, and floating control primitives.

### Step 3: Build / Refactor Pages by Archetype
- Follow [references/archetypes.md](./references/archetypes.md) for each route type (Overview, Collection/CRUD, Detail, Settings/Form, Analytics/Charts, Dense Admin/Bulk Ops, Auth/Onboarding).
- Preserve all existing data fetching, mutations, form validation, keyboard support, and ARIA attributes.

### Step 4: Run the Non-Negotiable QA Gate
- Complete every binary check in [references/qa-checklist.md](./references/qa-checklist.md):
  - Verify `375px` mobile & `1280px` desktop viewports (zero horizontal overflow, bottom nav clearance, unclipped scrollbar-hidden pill strips).
  - Verify both Light and Dark themes + Loading, Empty, and Error states.
  - Run the project's typecheck, linter, tests, and build before finishing.

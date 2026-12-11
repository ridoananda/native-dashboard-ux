# Native Dashboard UX — Page Archetypes

Use this guide to structure every dashboard route consistently—whether building a fintech wallet, SaaS user portal, B2B analytics hub, or dense internal admin console. Every archetype sits inside the same **Adaptive Shell** and obeys the **Calm Surface Hierarchy** (no card soup, external section headers, 3 mandatory data states).

---

## 1. Overview Page (Adaptive: Fintech, SaaS, or Admin)

**Goal**: Surface the highest-signal state + immediate actions in the first viewport, followed by a calm metrics strip and recent activity.

**Vertical Stack (Top to Bottom, gap `20px–24px`)**:
1. **Page Header** (Desktop `md+` only; mobile shows title in sticky header):
   - Single `<h1>` + optional concise 1-line subtitle + optional single top-right secondary control (e.g., period switcher).
2. **Primary Stage Card (`radius: 24px`)** — adapt the interior to the domain:
   - *Fintech / Billing*: 1–2 headline figures (`tabular-nums`, `22–28px`) separated by a hairline vertical divider + **4-Action Circular Quick Bar** (`48px` circular buttons: 1 primary fill + 3 muted secondary).
   - *SaaS / Workspace*: Primary status/usage summary (e.g., active projects, plan quota bar, or primary KPI) + **2–4 Quick Actions** (circular quick bar on mobile or compact pill action row).
   - *Admin Console*: System health / live queue headline (e.g., Pending Reviews + Today's Volume) + 1 primary operational CTA + 3 secondary shortcut actions.
3. **Actionable Alert Strip (`radius: 20px`)** *(conditional — show only when urgent work exists)*:
   - Single tappable row (`min-height: 60px`): semantic `40px` circular icon badge on left, concise title + 1-line count/detail in middle, trailing chevron on right.
4. **Unified Metrics Strip (`radius: 20px`)**:
   - Merge 3–4 (up to 6) secondary KPIs into **one** unified surface divided by hairline borders (`2x2` grid on mobile, `1x4` on desktop). Never scatter 4–6 separate boxed KPI cards.
5. **Recent Activity / Priority Queue**:
   - **External `<h2>` header** (`Recent activity` + `View all >` link) placed *above* the card.
   - Grouped inset list on mobile ↔ clean table (or compact list) on desktop (`radius: 22px`).

---

## 2. Collection / CRUD Page (Orders, Users, Invoices, Tickets)

**Goal**: Fast search, effortless filtering, scannable dual-mode data, and frictionless inspection/creation.

**Vertical Stack**:
1. **Page Header**:
   - `<h1>` on left; single Primary Pill CTA (`height: 44px`, `radius: 9999px`, e.g., `+ New Invoice`) on right.
   - *(On mobile, if the Primary CTA is already in the Sidebar/Quick Bar or fits cleanly as a compact pill/icon button in the header, never duplicate it twice on the same screen.)*
2. **Compact Metrics Strip** *(optional — 2–4 summary counts in one `radius: 20px` strip, never separate cards)*.
3. **Floating Controls (Direct on Canvas — NO outer card wrapper!)**:
   - **Row 1**: Floating Pill Search (`height: 44px`, `flex: 1`) + Connected Segmented Control (2–4 mutually exclusive options, e.g., `All / Active / Archived`) or Custom Pill Select (`height: 44px`).
   - **Row 2**: Unclipped, scrollbar-hidden Horizontal Filter Pill Strip (`height: 38–40px` pills).
   - *If more than 4–5 filter dimensions exist*: Keep the top 1–2 filters inline and add a single `Filters (N)` pill button that opens a **`NativeSheet`** containing the remaining filter controls + `Reset` / `Apply` sticky footer.
4. **Dual-Mode Data Surface (`radius: 22px`)**:
   - **Mobile (`< 768px`)**: Grouped inset list (`divide-y`), circular icon/avatar left, title + muted metadata middle, `tabular-nums` value + minimalist `StatusBadge` right. Whole row is tappable.
   - **Desktop (`>= 768px`)**: Spacious `<Table>` inside `radius: 22px` surface, clickable rows, right-aligned numeric columns, soft secondary pill row actions.
5. **External Pagination** *(placed outside below the surface, `padding-inline: 4px`)*:
   - `Page X of Y (N items)` in `tabular-nums` on left; `Previous` / `Next` secondary pill buttons (`height: 40px`) on right.
6. **Create / Edit / Quick-Inspect**:
   - Open in `NativeSheet` (bottom sheet on mobile, centered dialog on `sm+`) unless the entity is complex enough to warrant a dedicated Detail Page.

---

## 3. Detail Page (Order Detail, User Profile, Ticket View)

**Goal**: Clear orientation back to the parent collection, scannable identity/status hero, and organized tabbed or stacked sections.

**Vertical Stack**:
1. **Back Navigation**:
   - Compact pill or inline back link (`<- Back to Orders`, `min-height: 36–40px`) above the header on desktop; integrated into the mobile header left slot on `< 768px`. Avoid deep multi-level breadcrumb clutter on mobile.
2. **Entity Hero Header (`radius: 24px` or clean canvas header + summary card)**:
   - Entity title + copyable ID (`tabular-nums` + `CopyButton`) + minimalist `StatusBadge`.
   - Right side (or bottom row on mobile): 1 primary contextual action pill + 1 secondary/overflow menu (`...` opening a `NativeSheet` or dropdown for destructive actions like Delete/Suspend).
3. **Key Facts Strip (`radius: 20px`)**:
   - Unified key-value strip (2–4 key attributes like Created Date, Owner, Total Amount, Plan) using hairline dividers.
4. **Section Tabs (if entity has multiple facets, e.g., Overview / Activity / Permissions)**:
   - Use a Connected Segmented Control (2–4 tabs) or unclipped horizontal pill strip directly on the canvas—never heavy underlined tab bars trapped inside card headers.
5. **Detail Sections (`radius: 22px`)**:
   - External `<h2>` section header above each grouped inset key-value list or activity timeline.
   - For Activity / Audit Logs: vertical grouped inset list with `32–40px` circular event icons, concise actor + action text, and right-aligned `tabular-nums` relative/absolute timestamps.

---

## 4. Settings & Form Pages (Account, Workspace, Integrations)

**Goal**: iOS/native-style grouped inset preference rows with zero form clutter and safe destructive flows.

**Vertical Stack (Narrower reading measure: `max-width: 720px` recommended)**:
1. **Category Navigation** *(if multiple settings areas)*:
   - Horizontal scrollable pill strip on mobile; vertical sub-nav or segmented tabs on desktop.
2. **Grouped Inset Form Sections (`radius: 22px`)**:
   - **External `<h2>` title + optional muted 1-line description** outside above each group (`padding-inline: 4px`, `margin-bottom: 10px`).
   - Inside the card: `divide-y` rows with generous padding (`16px 20px`).
   - **Toggle / Preference rows**: Label + 1-line helper on left; native-feeling pill switch (`>= 44x24px` hit area) or chevron link on right.
   - **Input fields**: Clean full-width inputs (`height: 44px`, `radius: 12px–14px` inside forms, or `9999px` for standalone search), clear top labels, inline validation error messages in `--nd-danger` directly beneath the field (never alert boxes).
3. **Dirty-State Save Bar**:
   - Show a clean action footer (`Reset` secondary pill + `Save changes` primary pill).
   - On mobile, when a form has unsaved changes, pin a floating/sticky save bar cleanly above the bottom nav (or hide bottom nav on dedicated edit routes) with safe-area padding so the user never has to scroll hunting for "Save".
4. **Danger Zone**:
   - External `<h2>` (`Danger zone`) + single `radius: 22px` surface with subtle `--nd-danger` hairline border tint, clear explanation, and a destructive pill button that opens a **`NativeSheet` confirmation** (never `window.confirm()`).

---

## 5. Analytics & Charts Page

**Goal**: Make data visualizations feel native to the calm surface system—high signal-to-noise, zero rainbow clutter.

**Rules**:
1. **Container**: Place each chart inside a `radius: 22px` (or `24px` for hero chart) `--nd-surface` card with hairline border (`--nd-border`) and `20–24px` padding.
2. **Header inside Chart Card**:
   - Top-left: Metric title + live headline total (`tabular-nums`, `22–26px` bold) + subtle delta badge (`+12.4%` in `--nd-success`).
   - Top-right: Compact period switcher (Segmented Control or Pill Select).
   - Keep legends minimalist (inline dots matching `--nd-brand-accent` / neutral series colors; max 3–4 series per chart).
3. **Chart Styling**:
   - Soft horizontal gridlines only (`--nd-border`), no vertical gridlines, no heavy axis spines.
   - Axis tick labels in `12px` `--nd-text-muted` with `tabular-nums`.
   - **Custom Tooltip**: Match `--nd-surface` + `--nd-border` + `radius: 14px` + `--nd-shadow-control`, `tabular-nums` values. Never leave default ugly white/black library tooltips unstyled in Dark Mode!
4. **Mobile Responsiveness**:
   - Never shrink a 12-month bar chart into unreadable 2px slivers. Reduce tick density, allow horizontal touch pan if needed, or default mobile to a shorter window (e.g., `7D` / `30D`) while keeping `90D` / `1Y` selectable.
5. **Chart States**:
   - *Loading*: Matching-height shaped skeleton block (`radius: 22px`) directly on canvas.
   - *Empty*: Centered inside the `radius: 22px` card with a faint baseline illustration/icon, explanation ("No data for this period"), and a quick reset action.

---

## 6. Dense Admin & Bulk Operations

**Goal**: Support power-user workflows (multi-select, batch approve/export/delete, complex filtering) without regressing into cramped legacy admin tables.

**Rules**:
1. **Content Width**: Standard dashboards use `max-width: 1024px`. Dense admin tables with 6+ columns may widen `<main>` to `max-width: 1280px` while keeping the same calm surface tokens and `radius: 22px` container.
2. **Multi-Select & Floating Bulk Action Bar**:
   - *Desktop*: Leading checkbox column (`44px` hit area) + select-all header checkbox.
   - *Mobile*: Toggle `Select` mode via a compact pill in the control bar (revealing row checkboxes) so normal tapping still opens detail inspection cleanly.
   - *Bulk Action Bar*: When `selectedCount > 0`, animate in a **floating pill dock** centered near the bottom of the viewport (`bottom: 24px` desktop; `bottom: 82px` above mobile bottom nav):
     - Shows `N selected` (`tabular-nums`), 1–2 primary bulk actions (e.g., `Approve`, `Export`), destructive action (`Delete`), and a `Clear` (`X`) button.
3. **Multi-Filter Sheet**:
   - When an admin view requires 5+ filters (date range, status, role, region, amount range), keep **Search + 1 primary filter** inline and place the rest inside a `Filters` **`NativeSheet`**. Show active filter count badge on the button and render removable active filter chips in the horizontal pill strip.

---

## 7. Auth, Onboarding & Empty Workspace (First-Run)

**Goal**: A brand-new user with zero data should still feel welcomed by a calm, intentional product—never a broken screen of `0`s and empty tables.

**Rules**:
1. **Auth Screens (Login / Register / Magic Link)**:
   - Centered single card (`max-width: 420px`, `radius: 24px`, `--nd-surface`, `--nd-border`) on `--nd-canvas`, with brand mark above the card, `44px`-tall inputs, full-width primary pill submit button (`height: 44px`), and clean inline error feedback.
2. **First-Run / Empty Workspace Overview**:
   - Replace dead `0` charts and empty tables with a **Guided Setup Stage (`radius: 24px`)** containing a calm 3–4 step **Onboarding Checklist** (each step as a tappable inset row with completion check circle, 1-line action title, and trailing chevron).
   - Once the user completes setup or creates their first record, transition seamlessly into the standard Overview archetype.
3. **Auth / Shell Loading State**:
   - While verifying session/auth on initial load, render a calm shell skeleton (sidebar placeholder on desktop, centered brand mark or shaped stage skeleton) so the layout never flashes or jumps when data hydrates.

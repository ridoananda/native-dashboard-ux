# Native Dashboard UX

An agent skill that teaches your AI coding agent to build calm, mobile-first dashboards that feel like native apps, in any frontend stack.

Without rules, AI-generated dashboards tend to look the same: six stat cards in a row, boxes inside boxes, a sticky header on desktop, and tables you have to scroll sideways on mobile. This skill gives the agent a concrete design system and a QA checklist so it produces something better.

![Preview](assets/preview-mobile.jpg)

## What the agent will do

- **Adaptive shell:** a sidebar on desktop, and on mobile a transparent-on-top header plus a bottom tab bar (max 5 slots, with a `More` sheet).
- **Calm surfaces:** subtle tints, 1px hairlines, a consistent radius scale, and no box-in-box wrappers.
- **One metrics strip:** secondary KPIs go in a single unified strip instead of separate stat cards.
- **Dual-mode data:** inset lists on mobile and full tables on desktop, with no horizontal page overflow.
- **`NativeSheet`:** a bottom sheet on small screens that becomes a centered dialog on larger ones (never `window.confirm()`).
- **Required states:** shaped loading skeletons, empty states, and error states with a working retry.
- **Accessibility:** tabular numbers, 44px touch targets, AA contrast, `focus-visible` styles, and `prefers-reduced-motion` support.
- **Pass/fail QA gate:** the agent runs this checklist before it calls the work done.

It works with React, Next.js, Vue, Nuxt, Svelte, Angular, Laravel/Blade, plain HTML/CSS, Tailwind v3/v4, CSS Modules, MUI, Chakra, and AntD. The agent keeps your existing brand color and copy language.

## Contents

```
SKILL.md                  # Core principles and mandatory workflow
references/
  tokens.md               # Light/Dark semantic tokens, typography, framework mappings
  archetypes.md           # Page layouts: overview, CRUD, detail, settings, analytics, admin, auth
  components.md           # Shell, metrics, controls, list/table, NativeSheet, badges, states
  qa-checklist.md         # Binary pass/fail QA gate
```

## Install

Copy this folder into your agent's skills directory as `native-dashboard-ux`:

| Agent | Location |
| --- | --- |
| Claude Code | `~/.claude/skills/native-dashboard-ux/` (or `.claude/skills/` in a project) |
| Antigravity | `~/.gemini/config/skills/native-dashboard-ux/` |
| Gemini CLI / others | your agent's skills folder |

```bash
git clone https://github.com/ridoananda/native-dashboard-ux.git ~/.claude/skills/native-dashboard-ux
```

If your agent doesn't support skills, add `SKILL.md` and the `references/` files to its context or rules.

## Usage

Ask your agent something like:

> Use the native-dashboard-ux skill to redesign the dashboard pages in this project.

---

Made by [@ridoananda](https://github.com/ridoananda).

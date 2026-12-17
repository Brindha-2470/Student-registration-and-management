---
name: "StudentHub Design System"
description: "A clean, modern SaaS administration design system pairing deep navy authority with soft lavender-blue surfaces and crisp typographic hierarchy."
---

## Overview

StudentHub is a modern college administration and student lifecycle platform built for registrars, department heads, and academic advisors. The visual language balances institutional trust with contemporary SaaS clarity: crisp white cards rest on whisper-soft lavender-tinted canvases, anchored by deep navy blue primary actions and accented with vibrant purple and sky-blue highlights. Every surface prioritizes scannability, generous breathing room, and effortless data entry.

## Colors

The palette pairs a **Deep Navy** primary (`#00154A` / `#1A2B5F`) for primary actions, active navigation, and institutional authority with **Royal Purple** (`#712EDD`) and **Sky Blue** (`#0080AD` / `#2DB7F2`) accents for analytics, department tags, and secondary highlights. Surfaces use clean white (`#FFFFFF`) elevated over soft lavender-gray (`#FBF8FE` / `#F5F3F8`) backgrounds.

- **Primary:** Deep navy blue for primary buttons, active sidebar indicators, and key headings.
- **Secondary & Tertiary:** Purple and light blue for chart series, status accents, and subtle lavender/blue tinted containers.
- **Semantic Status:** Emerald green for active student enrollment, amber for pending/on-leave states, and crimson for validation errors and destructive actions.

```yaml
colors:
  lavender-tint: "#EFF0FF"
  purple-tint: "#F7EDFF"
  sky-tint: "#E3F3FF"
  sky-accent: "#2DB7F2"
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#00154A"
    on-primary: "#FFFFFF"
    primary-container: "#1A2B5F"
    on-primary-container: "#DCE1FF"
    secondary: "#712EDD"
    on-secondary: "#FFFFFF"
    secondary-container: "#EBDDFF"
    on-secondary-container: "#3F008D"
    tertiary: "#00668A"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#C4E7FF"
    on-tertiary-container: "#001E2C"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FBF8FE"
    on-background: "#1B1B1F"
    surface: "#FBF8FE"
    surface-dim: "#DBD9DE"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3F8"
    surface-container: "#EFEDF2"
    surface-container-high: "#E9E7EC"
    surface-container-highest: "#E4E1E7"
    on-surface: "#1B1B1F"
    surface-variant: "#E2E1ED"
    on-surface-variant: "#45464F"
    outline: "#757680"
    outline-variant: "#C5C6D1"
    inverse-surface: "#303034"
    inverse-on-surface: "#F2F0F5"
    inverse-primary: "#B5C4FF"
  dark:
    primary: "#B5C4FF"
    on-primary: "#1C2D61"
    primary-container: "#1A2B5F"
    on-primary-container: "#DCE1FF"
    secondary: "#D3BBFF"
    on-secondary: "#3F008D"
    secondary-container: "#5D03CA"
    on-secondary-container: "#EBDDFF"
    tertiary: "#7BD0FF"
    on-tertiary: "#00354A"
    tertiary-container: "#003246"
    on-tertiary-container: "#C4E7FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131317"
    on-background: "#E4E1E7"
    surface: "#131317"
    surface-dim: "#131317"
    surface-bright: "#39393D"
    surface-container-lowest: "#0D0E12"
    surface-container-low: "#1B1B1F"
    surface-container: "#1F1F23"
    surface-container-high: "#292A2E"
    surface-container-highest: "#343439"
    on-surface: "#E4E1E7"
    surface-variant: "#45464F"
    on-surface-variant: "#C5C6D1"
    outline: "#8F909A"
    outline-variant: "#45464F"
    inverse-surface: "#E4E1E7"
    inverse-on-surface: "#303034"
    inverse-primary: "#4C5C92"
```

## Typography

**Wix Madefor Display** brings geometric clarity and modern SaaS polish to page titles, metric figures, and section headers. **Radio Canada Big** handles all body copy, form labels, and table cells with open counters and high legibility at compact sizes. **Spline Sans Mono** is reserved for Student IDs, timestamps, and structured codes with `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.15px
  headline-sm:
    fontFamily: "Wix Madefor Display"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Radio Canada Big"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop layouts use a persistent 256px left navigation sidebar paired with a 64px sticky top utility bar and a fluid main content area (`max-w-[1440px]`) with 24px–32px page gutters. On tablet and mobile viewports, the sidebar collapses behind a clean slide-over menu trigger in the top bar, and multi-column KPI and form grids stack into single-column flows. All spacing follows a strict 4px/8px grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 24px
```

## Elevation & Depth

StudentHub uses **tonal layering** and **subtle ambient shadows** rather than heavy borders. Pure white (`surface-container-lowest`) cards sit on a soft lavender-tinted (`surface`) canvas, separated by crisp `1px` `outline-variant` hairlines at low opacity and soft diffused shadows (`0 1px 3px rgba(0, 21, 74, 0.04), 0 6px 16px rgba(0, 21, 74, 0.04)`).

## Shapes

Rounded corners soften the administrative interface without sacrificing precision: `12px` (`md`) for cards and data tables, `8px` (`DEFAULT`) for buttons, inputs, and sidebar nav items, and `9999px` (`full`) for status pills, avatars, and search bars.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and responsive. Hover states on table rows, sidebar links, and buttons transition color and elevation within `150ms`. Form validation feedback and filter updates appear immediately without distracting bounce or layout shift.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Copy is clear, institutional, and action-oriented. Use sentence case for form labels, table headers, and navigation items, and concise verb phrases for buttons (`Add New Student`, `Save Changes`, `Register Student`). Dates use `MMM DD, YYYY` format (e.g., `Oct 14, 2026`), and Student IDs follow the consistent format `STU-2026-XXXX`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

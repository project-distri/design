---
name: "DistriDash — Editorial Attribution"
description: "A warm, daylight-first SaaS attribution design system pairing Monarch Money's calm off-white canvas and card depth with Dub's crisp navigation and Amie's clean timeline clarity."
logo: "uploads/distridash_icon-1-1859bd.png"
---

## Overview

DistriDash is a revenue attribution dashboard for indie founders and SaaS teams tracking how social posts (Reddit, X, Hacker News, YouTube, Blog) convert into signups and recurring MRR. The interface rejects dark, fatiguing analytics walls in favor of a warm, daylight-first workspace that feels inviting to open every morning.

The visual language blends **Modern Minimalism** with **Warm Editorial Restraint**: a soft off-white stone canvas, pure white elevated cards with subtle hairline borders, calm tabular numerals, and a single warm terracotta-coral accent reserved for primary actions (`+ New Smart Link`). Platform-coded pastel bands bring the Attribution Flow Sankey to life without overwhelming the eye.

### Brand Mark & Logo

- **Primary Logo Mark:** `uploads/distridash_icon-1-1859bd.png` (used in the persistent left sidebar header across `Dashboard`, `Posts`, `Customers`, and `Setup`, framed in a `32×32px` rounded container on `surface-container-lowest` with a `1px` `outline-variant` border).

```yaml
brand:
  logo: "uploads/distridash_icon-1-1859bd.png"
```

## Colors

The palette anchors on a warm stone-neutral canvas (`#FAF9F6`) with pure white cards (`#FFFFFF`) and a warm terracotta-coral primary (`#AA3000` / `#CE4617` container) that draws the eye to primary creation actions. Semantic status colors (`success`, `warning`, `error`) are reserved strictly for metric deltas and `redirect_status` states, while each distribution platform has a dedicated hue and soft pastel band tint for the Attribution Flow Sankey.

```yaml
colors:
  accent: "#D94E1F"
  success: "#15803D"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  platform-reddit: "#E85D2A"
  platform-reddit-soft: "#FDE8E0"
  platform-x: "#334155"
  platform-x-soft: "#E2E8F0"
  platform-hn: "#D97706"
  platform-hn-soft: "#FEF3C7"
  platform-youtube: "#DC2626"
  platform-youtube-soft: "#FEE2E2"
  platform-blog: "#0D9488"
  platform-blog-soft: "#CCFBF1"
  light:
    primary: "#AA3000"
    on-primary: "#FFFFFF"
    primary-container: "#CE4617"
    on-primary-container: "#FFFBFF"
    secondary: "#57534E"
    on-secondary: "#FFFFFF"
    secondary-container: "#F4F3EF"
    on-secondary-container: "#292524"
    tertiary: "#005F9C"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#E0F2FE"
    on-tertiary-container: "#0C4A6E"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FAF9F6"
    on-background: "#1C1B18"
    surface: "#FAF9F6"
    surface-dim: "#EAE8E1"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F3EF"
    surface-container: "#EEEDE7"
    surface-container-high: "#E7E5DE"
    surface-container-highest: "#DFDDD4"
    on-surface: "#1C1B18"
    surface-variant: "#F4F3EF"
    on-surface-variant: "#5C5952"
    outline: "#8C887F"
    outline-variant: "#E6E4DD"
    inverse-surface: "#292524"
    inverse-on-surface: "#FAF9F6"
    inverse-primary: "#FFB59F"
  dark:
    primary: "#FFB59F"
    on-primary: "#5E1700"
    primary-container: "#F46131"
    on-primary-container: "#290500"
    secondary: "#D6D3D1"
    on-secondary: "#292524"
    secondary-container: "#292524"
    on-secondary-container: "#E7E5E4"
    tertiary: "#9CCAFF"
    on-tertiary: "#003256"
    tertiary-container: "#00497A"
    on-tertiary-container: "#E0F2FE"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#161513"
    on-background: "#F5F4F0"
    surface: "#161513"
    surface-dim: "#12110F"
    surface-bright: "#2C2A26"
    surface-container-lowest: "#1E1D1A"
    surface-container-low: "#24221F"
    surface-container: "#2A2824"
    surface-container-high: "#33302B"
    surface-container-highest: "#3D3A34"
    on-surface: "#F5F4F0"
    surface-variant: "#2A2824"
    on-surface-variant: "#A8A49B"
    outline: "#78746B"
    outline-variant: "#36332D"
    inverse-surface: "#F5F4F0"
    inverse-on-surface: "#1C1B18"
    inverse-primary: "#AA3000"
```

## Typography

DistriDash pairs **Alata** for crisp, geometric display headlines and KPI figures with **Instrument Sans** for highly legible UI labels, table rows, and body copy. **Red Hat Mono** is used for tracking IDs, domain slugs, and timestamps. All numeric metrics, MRR totals, percentages, and timestamps use `tabular-nums` so columns align cleanly.

```yaml
typography:
  display-lg:
    fontFamily: "Alata"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Alata"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Alata"
    fontSize: 26px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Alata"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: -0.15px
  headline-sm:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The application uses a persistent **240px left sidebar** (`surface-container-low`) paired with a **fluid main workspace** (`surface`, max-width `1280px` centered inside the content area) with generous `24px`–`32px` outer padding. On desktop, the Overview screen stacks:
1. A 4-column equal-height KPI row (`16px` gap)
2. A full-width Attribution Flow Sankey centerpiece card
3. A 2-column asymmetric split (`65%` / `35%`, `24px` gap) for Top Performing Posts and Channel Mix Summary.

On tablet and mobile viewports, the sidebar collapses behind a drawer toggle and multi-column grids collapse to a single column.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 28px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy is achieved through **tonal surface stepping** (`#FAF9F6` canvas → `#F4F3EF` sidebar → `#FFFFFF` cards) combined with crisp `1px` low-contrast borders (`outline-variant`: `#E6E4DD`) and ultra-soft ambient shadows (`0 1px 3px rgba(28, 27, 24, 0.04), 0 4px 12px rgba(28, 27, 24, 0.02)`). Interactive rows use subtle background shifts (`surface-container-low`) on hover rather than heavy drop shadows.

## Shapes

Corners are calm and approachable: cards use `12px` (`md`), buttons and inputs use `8px` (`DEFAULT`), status pills and platform badges use `full` (`9999px`), and nested inner elements step down to `8px` or `4px`.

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

Motion is crisp and unhurried. Hover and active states on sidebar items, post rows, and buttons settle in `120ms`. Slide-over Customer/Post drawers and modals enter in `240ms` with a gentle deceleration curve and exit in `160ms`. Respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, direct, and founder-friendly. No analytics jargon ("multi-touch attribution model coefficient")—explain things in plain English ("First touch · 50% credit", "Converted in 14h").
- **Capitalisation:** Sentence case for all UI labels, table headers, and empty states; Title Case only for brand/product proper nouns (`DistriDash`, `Smart Link`).
- **Button labels:** Action-oriented verb phrases (`+ New Smart Link`, `Connect distri.js`, `View timeline`).
- **Numbers & dates:** Currency always formatted as `$1,240` or `$29/mo` with `tabular-nums`; fractional attribution shown cleanly (`1.5`, `0.5`) and explained visually in the customer journey drawer; timestamps in compact `Dec 18, 10:14` format.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Drawer** → `@components/drawer.html` — `drawer-left`

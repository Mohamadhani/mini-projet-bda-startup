---
name: "Biskra Innovation Platform"
description: "An authoritative, modern academic design system for the University of Mohamed Khider Biskra's bilingual (Arabic RTL / French LTR) innovation, patent, and startup management platform."
---

## Overview

The **Biskra Innovation Platform (منصة الابتكار الجامعي)** design system embodies institutional trust, academic rigor, and forward-looking technological momentum for Mohamed Khider University of Biskra. Designed for students, researchers, inventors, incubation mentors, and university administrators, the interface balances dense administrative workflows—such as patent tracking, project evaluation, and startup labeling—with clarity and calm authority.

The visual language pairs **Corporate / Modern** structure with **tonal surface layering** and crisp hairline dividers. The primary interface operates in **Arabic (RTL)** with full **French (LTR)** bilingual parity, anchored by the official University of Biskra seal (preserved verbatim in header and authentication views) and its signature dark teal, emerald green, academic gold, and crimson red palette.

## Colors

Derived from the official Mohamed Khider University of Biskra seal, the palette uses **Biskra Dark Teal** (`#003547` / `#004D66`) for primary institutional authority and navigation, **Emerald Green** (`#046D3A`) for approved projects, active patents, and labeled startups, **Academic Gold** (`#755B00` / `#CEA62B`) for distinction, review states, and startup labels, and **Crimson Red** (`#BF080E`) strictly for rejection actions, alerts, and destructive states. Neutral cool-slate surfaces (`#F8F9FB` to `#FFFFFF`) keep data tables, charts, and forms effortless to scan.

- **Primary:** Institutional dark teal for primary actions, active navigation states, and header/brand anchors.
- **Secondary:** University emerald green for positive statuses (Approved, Granted, Labeled) and secondary confirmations.
- **Tertiary:** Academic gold for startup labels, pending review highlights, and distinction badges.
- **Surfaces:** Cool off-white canvas (`#F8F9FB`) with pure white (`#FFFFFF`) elevated cards and subtle slate-tinted containers (`#F2F4F6`, `#EDEEF0`).

```yaml
colors:
  primary: "#003547"
  on-primary: "#FFFFFF"
  primary-container: "#004D66"
  on-primary-container: "#E1F3FF"
  primary-tint: "#E1F3FF"
  secondary: "#046D3A"
  on-secondary: "#FFFFFF"
  secondary-container: "#C3FFCF"
  on-secondary-container: "#00391B"
  tertiary: "#755B00"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#FFEFCE"
  on-tertiary-container: "#3D2E00"
  tertiary-accent: "#CEA62B"
  error: "#BF080E"
  on-error: "#FFFFFF"
  error-container: "#FFDAD5"
  on-error-container: "#930006"
  background: "#F8F9FB"
  on-background: "#191C1E"
  surface: "#F8F9FB"
  surface-dim: "#D9DADC"
  surface-bright: "#FFFFFF"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F2F4F6"
  surface-container: "#EDEEF0"
  surface-container-high: "#E7E8EA"
  surface-container-highest: "#E1E2E5"
  on-surface: "#191C1E"
  surface-variant: "#DCE3E9"
  on-surface-variant: "#40484C"
  outline: "#70787D"
  outline-variant: "#C0C7CD"
  inverse-surface: "#2E3133"
  inverse-on-surface: "#F0F1F3"
  inverse-primary: "#95CEEC"
```

## Typography

To ensure crisp legibility across both **Arabic (RTL)** and **French (LTR)** scripts, headlines use **Cairo** for geometric academic authority, while body text, tables, and form controls use **IBM Plex Sans Arabic**, which provides balanced proportions for Arabic ligatures alongside Latin characters. **IBM Plex Mono** is used for project codes, patent registration numbers, and tabular metrics. All numeric figures in KPIs, tables, and charts use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Cairo"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: 0px
  display-lg-mobile:
    fontFamily: "Cairo"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Cairo"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Cairo"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Cairo"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Cairo"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0px
  label-sm:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "IBM Plex Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The platform uses a **Fixed-Max-Width Grid** (`1440px` max container for public pages, `260px` persistent RTL sidebar + fluid main workspace for authenticated dashboards) on desktop (`>=1024px`), collapsing into a **single-column fluid grid** with a slide-over navigation drawer on mobile (`<1024px`). All spacing follows a strict `4px` / `8px` rhythm.

- **Directionality:** Default `dir="rtl"` and `lang="ar"` on `<html>`, with an interactive header toggle that switches `dir="ltr"` and `lang="fr"` cleanly using logical CSS properties (`ps-*`, `pe-*`, `ms-*`, `me-*`, `text-start`, `text-end`).
- **Logo Integrity:** Always render the official University of Mohamed Khider Biskra seal verbatim (`../../uploads/578256246_1276363291185923_1365114482593-3a5087.jpg`) on a clean white backing without cropping, recoloring, or distortion.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established primarily through **tonal surface stepping** (`surface` `#F8F9FB` → `surface-container-lowest` `#FFFFFF` cards) paired with subtle `1px` structural borders (`outline-variant` `#C0C7CD` at low visual weight). Ambient shadows are reserved strictly for floating dropdowns, modals, and the primary hero callout (`0 4px 16px -4px rgba(0, 53, 71, 0.08)`). No glassmorphism or backdrop blurs are used on administrative tables or sidebars.

## Shapes

Corners are crisp, measured, and academic—never overly pill-shaped on containers, while keeping status badges and interactive chips friendly and scannable.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and purposeful. Hover states, sidebar item highlights, and tab switches respond within `120ms` using `ease-out`. Drawers and modals enter in `220ms` with a decelerating curve. Decorative looping animations are avoided.

```yaml
motion:
  state-change:
    duration: 120ms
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

- **Tone of voice:** Formal, clear, and encouraging—suited to a modern Algerian university innovation ecosystem. Avoid marketing buzzwords; use precise academic and administrative terminology.
- **Bilingual parity:** Primary labels appear in Modern Standard Arabic (`منصة الابتكار الجامعي`, `مشروع ابتكاري`, `براءة اختراع`, `مؤسسة ناشئة`, `لجنة التحكيم`), with clean French equivalents (`Plateforme d'Innovation`, `Projet Innovant`, `Brevet d'Invention`, `Startup Labellisée`, `Comité d'Évaluation`) available via the language toggle.
- **Action labels:** Use clear verb phrases (`تقديم مشروع جديد` / `Soumettre un projet`, `اعتماد المشروع` / `Approuver`, `رفض مع ذكر السبب` / `Rejeter avec motif`).
- **Numbers & Dates:** Use `tabular-nums` for all statistics, project IDs (`BIP-2026-0412`), patent numbers (`DZ-PAT-2026-089`), and dates (`2026/12/18`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`

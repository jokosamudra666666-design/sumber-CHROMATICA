---
name: "Chromatica — Master Design System"
description: "Futuristic scientific color laboratory and creative studio design system built on deep obsidian surfaces, translucent glassmorphism, spectral gradients, and precision typography."
---

## Overview

**Chromatica — The Color Intelligence Studio** is a desktop-first web platform for advanced color creation, color science, digital mixing, pigment formulation, AI color generation, and AI image recoloring.

The design language merges **premium futuristic minimalism** with the tactile precision of an **optical color laboratory**. Deep obsidian and navy canvases (`#050505`, `#090D18`) act as a calibrated darkroom so that every chromatic specimen, 3D liquid pigment render, and spectral curve reads with zero ambient contamination. Translucent floating glass panels (`backdrop-blur`), subtle luminous borders, volumetric lighting halos, and restrained spectral gradients establish hierarchy without visual clutter.

- **Brand Personality:** Futuristic, sophisticated, scientific, creative, luxurious, professional, innovative.
- **Brand Logo Mark:** A 6-blade geometric spectral aperture (sweeping Blue, Electric Violet, Magenta, Amber, and Cyan) framing a luminous iridescent hexagon at the core, paired with the `CHROMATICA` geometric wordmark.
- **Core Principles:** Prioritise professional usability; maintain strict contrast and clear hierarchy; use subtle transparent surfaces; avoid excessive gradients, childish illustrations, or decorative noise.

## Colors

Chromatica's palette anchors in calibrated **Deep Black** (`#050505`) and **Dark Navy** (`#090D18`) darkroom surfaces, illuminated by three spectral primaries—**Electric Violet** (`#8B5CF6`), **Cyan** (`#22D3EE`), and **Magenta** (`#EC4899`)—with **Pure White** (`#FFFFFF`) and **Light Gray** (`#F3F4F6`) for high-legibility foregrounds.

### Spectral Gradients (Use Sparingly)
Reserve spectral gradients for primary hero accents, active chromatic indicators, volumetric light halos, and 3D liquid color effects—never as noisy backgrounds behind body copy:
- **Cyan to Violet:** `linear-gradient(135deg, #22D3EE 0%, #8B5CF6 100%)` (AI generation & spectral synthesis)
- **Violet to Magenta:** `linear-gradient(135deg, #8B5CF6 0%, #EC4899 100%)` (Pigment formulation & primary CTAs)
- **Blue to Cyan:** `linear-gradient(135deg, #3B82F6 0%, #22D3EE 100%)` (Optical analysis & gamut telemetry)
- **Orange to Pink:** `linear-gradient(135deg, #F97316 0%, #EC4899 100%)` (Warm chromatic highlights & alert accents)

```yaml
colors:
  # Brand & Identity Anchors
  deep-black: "#050505"
  dark-navy: "#090D18"
  electric-violet: "#8B5CF6"
  cyan: "#22D3EE"
  magenta: "#EC4899"
  pure-white: "#FFFFFF"
  light-gray: "#F3F4F6"

  # Semantic Laboratory Roles (Dark-First)
  surface: "#050505"
  on-surface: "#F3F4F6"
  surface-elevated: "#090D18"
  on-surface-elevated: "#FFFFFF"
  surface-glass: "#171B27"
  on-surface-glass: "#DFE2F2"
  surface-muted: "#2C303C"
  on-surface-muted: "#C3C6D6"

  primary: "#6D3BD7"
  on-primary: "#FFFFFF"
  primary-glow: "#8B5CF6"
  on-primary-glow: "#050505"
  secondary: "#22D3EE"
  on-secondary: "#001F25"
  tertiary: "#EC4899"
  on-tertiary: "#050505"

  outline: "#434653"
  outline-subtle: "#2C303C"
  text-secondary: "#A7ABBA"
  text-muted: "#8D909F"

  success: "#10B981"
  on-success: "#050505"
  warning: "#F59E0B"
  on-warning: "#050505"
  error: "#FF5449"
  on-error: "#050505"

  # Companion Tonal Spreads
  violet-10: "#23005C"
  violet-20: "#3C0091"
  violet-30: "#5516BE"
  violet-80: "#D0BCFF"
  violet-90: "#E9DDFF"
  cyan-10: "#001F25"
  cyan-20: "#00363E"
  cyan-80: "#2FD9F4"
  cyan-90: "#A2EEFF"
  magenta-10: "#3E0022"
  magenta-20: "#640039"
  magenta-80: "#FFB0CD"
  navy-10: "#171B27"
  navy-20: "#2C303C"
  navy-30: "#434653"
  navy-70: "#A7ABBA"
  navy-80: "#C3C6D6"
  navy-90: "#DFE2F2"
```

## Typography

Chromatica pairs a **modern geometric sans-serif** (`Poppins`) for interface clarity, geometric display, and tracked uppercase labels with an **editorial Scotch serif** (`Faustina`) for refined italic serif accents and large editorial headlines, anchored by **Spline Sans Mono** for exact HEX, RGB, HSL, CMYK, and spectral telemetry (`tabular-nums`).

- **Editorial Contrast:** Pair upright `Poppins` display headlines with italic `Faustina` (`font-serif italic`) accent phrases for a luxury scientific-editorial signature.
- **Micro-Labels:** Use `label-sm` and `label-md` in uppercase with generous letter-spacing (`0.12em`–`0.16em`) for panel headers, channel tags, and laboratory metadata.

```yaml
typography:
  display-lg:
    fontFamily: "Poppins"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 64px
    letterSpacing: -1.2px
  display-lg-mobile:
    fontFamily: "Poppins"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.6px
  editorial-lg:
    fontFamily: "Faustina"
    fontSize: 48px
    fontWeight: 400
    lineHeight: 56px
    letterSpacing: -0.5px
  editorial-lg-mobile:
    fontFamily: "Faustina"
    fontSize: 30px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Poppins"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Poppins"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Poppins"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Poppins"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Poppins"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Poppins"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Poppins"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 1.4px
  label-md:
    fontFamily: "Poppins"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 1.5px
  label-sm:
    fontFamily: "Poppins"
    fontSize: 10px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 1.6px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
```

## Layout & Spacing

Chromatica uses a **desktop-first precision studio grid** (12-column fluid workspace with fixed-width inspector sidebars of `280px`–`340px`, 16px gutters, and 24px outer margins) built on a strict **4px/8px spatial rhythm**. Internal component padding stays tight (`8px`–`16px`) while structural panel gaps use `24px`–`32px` so floating glass panels breathe over the obsidian stage.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  panel-pad: 20px
  section: 32px
  stage-gap: 48px
```

## Elevation & Depth

Depth is achieved through **layered translucent glassmorphism**, **hairline luminous borders**, and **volumetric spectral halos**—never heavy opaque drop shadows:

- **Obsidian Stage (`#050505`):** Zero-blur base canvas.
- **Floating Glass Panels:** `rgba(9, 13, 24, 0.72)` or `rgba(23, 27, 39, 0.58)` with `backdrop-filter: blur(20px) saturate(140%)`, `1px solid rgba(255, 255, 255, 0.08)` top/outer hairline border, and inner top specular highlight (`inset 0 1px 0 rgba(255, 255, 255, 0.08)`).
- **Active Spectral Glow:** Subtle `0 0 24px rgba(139, 92, 246, 0.22)` or `0 0 20px rgba(34, 211, 238, 0.18)` around focused controls and active color specimens.
- **3D Liquid Color Effects:** Specular rim highlights, radial internal refraction gradients, and soft chromatic floor reflections beneath liquid pigment spheres and swatches.

## Shapes

Chromatica uses crisp, engineered radii that balance laboratory precision with tactile fluidity:
- **Controls, Inputs & Swatches:** `8px` (`DEFAULT`) to `10px` (`md`) for precision alignment.
- **Floating Glass Panels & Cards:** `16px` (`lg`) to `20px` (`xl`) for smooth architectural framing.
- **Pills, Sliders & Status Badges:** `9999px` (`full`).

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

Motion feels like **calibrated optical instrumentation**—immediate, fluid, and damped without bounce. Interactive state transitions resolve in `140ms`, panel reveals decelerate smoothly over `260ms`, and spectral hover glows glide without layout shift. Always respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 140ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  panel-enter:
    duration: 260ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  panel-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.4, 0, 1, 1)
  spectral-shift:
    duration: 320ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Authoritative, scientific, poised, and evocative—sounding like a master colorist and optical physicist. Avoid casual filler, exclamation marks, or generic SaaS tropes.
- **Capitalisation:** Title Case for primary studio modules; uppercase tracked `label-sm`/`label-md` for telemetry tags and channel headers (`HEX`, `OKLCH`, `CMYK`, `GAMUT ΔE`); sentence case for descriptions and tooltips.
- **Terminology:** Use *Specimen*, *Formulation*, *Gamut*, *Chroma*, *Luminance*, *Spectral Curve*, and *Pigment* consistently.
- **Action Labels:** Crisp verb-object phrases (*Synthesize Palette*, *Formulate Pigment*, *Export ICC Profile*, *Compare Delta-E*).
- **Numeric Precision:** Always format color coordinates in monospace `tabular-nums` with explicit units (`nm`, `%`, `°`, `ΔE`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Loading** → `@components/loading.html` — `loading-linear`, `loading-linear-2`, `loading-circular`, `loading-circular-2`, `loading-meter`
- **Logo** → `@components/logo.html` — `logo-lockup`, `logo-mark`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Toast** → `@components/toast.html` — `toast-success`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

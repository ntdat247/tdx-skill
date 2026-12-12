---
name: tdx-skill
description: Use when designing, building, styling, refactoring, or auditing modern web interfaces, product landing pages, SaaS applications, bento grids, operational dashboards, or CSS design-token systems in a refined Apple Light or Linear Dark aesthetic—prioritizing optical precision, architectural typography, concentric geometry, surface light craft, and physics-based motion.
---

# TDX Skill — Modern Precision Frontend Design (Apple Light × Linear Dark)

A unified frontend craft skill built around **optical precision**, **visual hierarchy discipline**, and **physics-based motion**. Premium interfaces do not come from ornate effects—they come from pixel-level discipline shared by two complementary aesthetic poles:

- **Apple Light (`data-theme="apple-light"`):** Bright, airy gallery space (`#FFFFFF` / `#F5F5F7`) built for product storytelling, generous macro whitespace, vibrant saturated glassmorphism, diffused ambient shadows, and asymmetric Bento Grids.
- **Linear Dark (`data-theme="linear-dark"`):** Crisp obsidian tool interface (`#08090A` → `#121417` → `#191B1F`) built for high-clarity software, 1px top-rim hairline lighting, subtle tonal elevation, live interactive UI showcases, and zero-latency (`120ms–180ms`) interactions.

Both poles run on a **single two-tier CSS token architecture** (`references/tokens-core.css` + `references/tokens-themes.css`) so components never rewrite CSS per theme—toggling `data-theme` transforms palette, lighting physics, and glass saturation automatically.

## Design Mode — Decide Before Coding

Detect the target mode before writing code:

1. **Apple Light** — Product showcases, marketing/landing pages, editorial portfolios, consumer apps, or bright minimalist UIs. Default `data-theme="apple-light"`.
2. **Linear Dark** — Developer tools, SaaS workspaces, technical dashboards, AI/productivity apps, or pro dark showcases. Default `data-theme="linear-dark"`.
3. **Dual-Theme Switchable** — Full web apps supporting light & dark modes. Load both themes in `tokens-themes.css` and switch via `document.documentElement.setAttribute("data-theme", ...)`.
4. **Reference Replication** — Request names an existing UI/screenshot to match ("same style as X", "match our portal"): suspend aesthetic invention, read all three files in `references/`, swap only brand hues/fonts into the token layer, and follow the reference anatomy faithfully so the new screen reads as a *sibling*.

When ambiguous, default to **Dual-Theme** (Apple Light initial for product/landing pages; Linear Dark initial for dev/SaaS tools).

## Apple Light vs. Linear Dark Matrix

| Dimension | Apple Light (`apple-light`) | Linear Dark (`linear-dark`) |
|---|---|---|
| **Primary Surfaces** | `#FFFFFF` canvas, `#F5F5F7` subtle/Bento tiles, `#FFFFFF` cards | `#08090A` canvas → `#0E1012` subtle → `#121417` card → `#191B1F` popover |
| **Text Hierarchy** | `#1D1D1F` / `#6E6E73` / `#86868B` / `#AEAEB2` (no raw `#000`) | `#F7F8F8` / `#8A8F98` / `#62666D` / `#45484E` (no glaring `#FFF`) |
| **Depth & Light** | Diffused multi-layer shadows (`0.04–0.06` alpha), `1px` hairline, saturated glass | `inset 0 1px 0` top-rim light + `1px` perimeter hairline + overhead card gradient + subtle ambient spotlight |
| **Glassmorphism** | `rgba(255,255,255,0.72)` + `blur(20px) saturate(180%)` | `rgba(14,16,18,0.76)` + `blur(16px) saturate(140%)` |
| **Focal Visual** | High-contrast studio product visual / fixed `aspect-ratio` hardware stage | Live interactive software micro-UI (`⌘K`, issue list, diff, chart) with edge `mask-image` fade |
| **Motion Philosophy** | Cinematic (`300ms–550ms`), scroll-linked `sticky` storytelling | Crisp & instantaneous (`120ms–180ms`), productivity-first responsiveness |

## Core Pillars

### 1. Typography as Architecture

- **Negative Tracking for Large Headings:** At `36px–76px+`, pull `letter-spacing` tight (`-0.025em` for section headings, `-0.035em` to `-0.045em` for hero/display) so headlines read as one sculptural mass. Keep body copy at `0em` (or `+0.01em` in dense UI) and micro uppercase labels at `+0.04em`.
- **Inverse Line-Height Ratio:** Large display headings tighten to `1.05–1.15`; body copy opens to `1.55–1.65` with line measure capped at `55ch–70ch` (`--measure-body: 65ch`, `--measure-narrow: 48ch`).
- **Tonal Contrast Hierarchy (4 Tiers):** Differentiate importance through calibrated luminance (`--text-primary` → `--text-secondary` → `--text-tertiary` → `--text-disabled`) rather than bolding everything or using pure `#000`/`#FFF`.
- **Micro-Typographic & Multilingual Safety:** Use optical font pairing (`--font-display` vs `--font-sans`), `text-wrap: balance` on headings, `font-variant-numeric: tabular-nums` on all metrics/prices/timestamps, and `-webkit-font-smoothing: antialiased`. **Vietnamese / Diacritic Rule:** Because `SF Pro` is macOS/iOS-only, load `Inter` or `Be Vietnam Pro` (`vietnamese` subset) + `JetBrains Mono` for Vietnamese pages, and relax display `line-height` from `1.05` to `1.14–1.18` (`--leading-display-vi`) so stacked diacritics (`Ấ`, `Ể`, `Ộ`) never collide across lines.

### 2. Whitespace, Grid, Geometry & Visual Framing

- **Macro vs. Micro Whitespace:** Give major bands generous macro breathing room (`96px–160px` desktop: `--space-24` to `--space-40`; `64px` mobile: `--space-16`). Keep micro gaps inside a single component tight (`4px–12px`) per Law of Proximity.
- **Apple-Style Bento Grid (4 Rules):** (1) Deliberately asymmetric spans (`7/5`, `8/4`) directing focus to the hero tile; (2) uniform `--grid-gutter`; (3) max **one core idea per tile** with ultra-concise copy; (4) depth via soft neutral tonal steps (`--bg-subtle` / `--surface-card-bg`) rather than heavy outlines.
- **Concentric Border Radius (Mandatory):** Never assign the same radius to an outer frame and nested card/media. Compute optically: `R_outer = R_inner + padding` → `border-radius: calc(var(--card-inner-radius) + var(--card-pad))`.
- **Optical Alignment:** Compensate where mathematical center looks visually off (e.g., nudge Play triangle icons `+1.5px` right inside circles).
- **No Empty Grey Placeholders (Visual & Blueprint Discipline):** Follow the Apple Product or Linear SaaS page blueprint in `references/components-recipes.md`. On **Linear Dark**, build real interactive HTML/CSS micro-UI previews (`⌘K`, issue rows, code diff, live telemetry) with `mask-image: linear-gradient(...)` edge fades; on **Apple Light**, frame product visuals on calibrated studio surfaces with locked `aspect-ratio` and zero tone clash.

### 3. Surface Craft, Calibrated Light & Color Discipline

- **Dark Elevation via Luminance + Top-Rim Light:** Never rely on dark drop shadows on dark backgrounds. Step surfaces subtly (`#08090A` → `#0E1012` → `#121417` → `#191B1F`) and illuminate the top edge with `inset 0 1px 0 0 var(--border-top-highlight)` + `0 0 0 1px var(--border-subtle)` + subtle top-down `--surface-card-bg` sheen.
- **Calibrated Ambient Spotlight & Subtle Headline Gradient:** Ban flashy neon blobs, but use `--bg-ambient-spotlight` (wide, ultra-subtle `0.06–0.12` opacity overhead glow) to anchor Linear dark heroes, and optionally apply `--gradient-headline` (`#FFFFFF → rgba(255,255,255,0.68)` dark; `#1D1D1F → #515154` light) on display titles for refined metallic depth.
- **Diffused Shadows (Light) & Vibrant Glassmorphism (Both):** Use wide, low-opacity (`0.04–0.06`) multi-layer shadows on light cards. Always pair `backdrop-filter: blur()` with `saturate()` (`blur(20px) saturate(180%)` light; `blur(16px) saturate(140%)` dark) so glass never turns muddy grey.
- **Color Budget (85–90%+ Neutrals):** Neutrals dominate with unified color temperature. Reserve `--accent-primary` strictly for primary CTA, active selection, or focal graphic. Semantic status colors (`success`, `warning`, `danger`, `info`) always pair icon + label (WCAG 1.4.1) and appear only when meaningful.

### 4. Physics-Based Motion & Scroll Choreography

- **No `linear` or Default `ease-in-out`:** Use `--ease-out-expo` (`cubic-bezier(0.16, 1, 0.3, 1)`) or interruptible Spring Physics (`Linear Snappy`: `stiffness 420, damping 32`; `Apple Showcase`: `stiffness 180, damping 26` — see `references/components-recipes.md`).
- **Function-Matched Timing:** `120ms` (`--duration-instant`) for button/tool feedback, `180ms` (`--duration-fast`) for dropdowns/cards/hover, `300ms` (`--duration-base`) for modals/drawers, `550ms` (`--duration-slow`) for large Apple-style reveals.
- **Scroll-Linked Storytelling:** Use `position: sticky` stages driven by CSS Scroll-Driven Animations (`@supports (animation-timeline: view())`) with `IntersectionObserver` + `requestAnimationFrame` fallback so users scrub forward/backward smoothly instead of passive autoplay.
- **60–120fps GPU Protection:** Animate only `transform`, `opacity`, and `clip-path`—never `width`, `height`, `top`, or `margin`. Add `scale(0.98)` tactile button press, origin-aware popovers (`transform-origin`), and mandatory `@media (prefers-reduced-motion: reduce)` collapse.

### 5. Anti-AI Discipline, Accessibility & Production Completeness

- **Ban AI Clichés:** Zero neon purple/cyan glowing blobs, zero uniform 3-card `icon + heading + 2-line text` rows, zero marketing buzzwords (*"Unleash"*, *"Revolutionize"*, *"Elevate"*, *"Seamless"*, *"Next-Gen"*, *"Empower"*, *"Supercharge"*).
- **Zero-Placeholder Execution:** Complete interactive logic, realistic domain content, responsive coverage (`390px`, `820px`, `1440px`), and full `empty` / `loading` / `error` / `disabled` states.
- **Web Standards & Token Lint:** Semantic HTML (`<header>`, `<nav>`, `<main>`, `<button>`, `<dialog>`, `<table>`), keyboard navigation, `:focus-visible` via `--accent-ring`, `aria-label` on icon buttons, `44px` touch targets on coarse pointers, `min-w-0`/`truncate`, and **zero hard-coded hex/rgb colors in component files** outside token definitions.

## Common Mistakes & Immediate Fixes

| Anti-Pattern | Fix in `tdx-skill` |
|---|---|
| `backdrop-filter: blur(20px)` alone → muddy grey glass | Always use `var(--backdrop-glass)` (`blur()` + `saturate()`) |
| Same `border-radius` on outer card and inner image | Use `calc(var(--card-inner-radius) + var(--card-pad))` |
| Heavy black `box-shadow` in dark mode | Use stepped luminance + `inset 0 1px 0` top-rim light (`var(--shadow-card)`) |
| Pure `#000000` or `#FFFFFF` everywhere | Use 4-tier `--text-primary` / `--text-secondary` / `--text-tertiary` / `--text-disabled` |
| Vietnamese hero headline with `line-height: 1.05` colliding accents | Load Vietnamese font subset + apply `--leading-display-vi` (`1.15`) |
| Grey box placeholders in Linear/Apple hero | Build live interactive micro-UI + `mask-image` fade, or fixed-aspect studio showcase |
| Animating `height`, `top`, `margin` or using `linear` | Animate `transform`/`opacity`/`clip-path` with `var(--ease-out-expo)` |

## Workflow Steps

1. **Choose Mode & Blueprint:** Pick Apple Light, Linear Dark, Dual-Theme, or Reference Replication; select the matching Page Blueprint from `references/components-recipes.md`.
2. **Wire Two-Tier Tokens First:** Read [tokens-core.css](references/tokens-core.css) and [tokens-themes.css](references/tokens-themes.css) in full; copy them into the project, set `data-theme` on `<html>`, and configure Vietnamese/multilingual font imports if needed.
3. **Build Components from Recipes:** Read [components-recipes.md](references/components-recipes.md) in full to implement optical typography, glass navbar, concentric cards, asymmetric Bento grid, live UI frames with mask fade, sticky scroll storytelling, instant buttons, and SaaS/ops components.
4. **Verify States & Motion:** Wire `120–180ms` `ease-out-expo` / spring interactions, `tabular-nums`, keyboard navigation, and complete `empty`/`loading`/`error` states.
5. **Run Pre-Delivery Audit:** Verify every checkbox below before finishing.

## Pre-Delivery Audit Checklist

- [ ] **Typography & Vietnamese Safety:** Negative tracking (`-0.025em` to `-0.045em`), inverse leading (`1.05–1.15` Latin / `1.14–1.18` Vietnamese), `text-wrap: balance`, `≤ 65ch` body measure, 4-tier contrast (no raw `#000`/`#FFF`), `tabular-nums` on all numerals.
- [ ] **Geometry, Whitespace & Visuals:** Macro (`96–160px`) vs micro (`4–12px`) separation; concentric radii (`R_outer = R_inner + padding`); asymmetric Bento with uniform gutter & 1 idea/tile; optically aligned icons; live micro-UI + mask fade or calibrated studio showcase (zero dull placeholder boxes).
- [ ] **Surface & Color Craft:** Dark top-rim hairline light + subtle ambient spotlight; light diffused multi-layer shadows; saturated glassmorphism; 85–90%+ neutrals; zero hard-coded colors outside token files.
- [ ] **Motion & 60–120fps:** Zero `linear` easing; `120–180ms` `ease-out-expo` or calibrated Spring presets; GPU-only (`transform`/`opacity`/`clip-path`); `scale(0.98)` press; scroll-driven sticky choreography with `prefers-reduced-motion: reduce` fallback.
- [ ] **Anti-AI, A11y & States:** Zero neon blobs, zero generic 3-card icon grids, zero marketing fluff, zero `TODO` stubs; semantic DOM, `:focus-visible`, `aria-label`, `44px` touch targets, `min-w-0`/`truncate`, and complete states across `390/820/1440px`.

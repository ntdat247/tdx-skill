# TDX Skill — Component, Motion & Page Blueprint Recipes

Production-ready CSS, motion parameters, and page architectures wired directly to `tokens-core.css` and `tokens-themes.css`. Every recipe adapts automatically between `data-theme="apple-light"` and `data-theme="linear-dark"` with zero per-component dark overrides.

---

## 1. Page Blueprints (Tension & Vertical Rhythm)

Choose one blueprint to govern the whole page's vertical rhythm instead of stacking repetitive uniform bands:

### A. Apple Product Page Blueprint (`apple-light` default)
1. **Sticky Vibrant Glass Nav** (`56px`, minimal links, single right CTA pill).
2. **Full-Bleed Hero Stage** (`--space-24` to `--space-40` macro breathing room): 1 terse display headline (`--text-5xl`), 1 short lead line (`≤ 48ch`), 1 primary CTA + 1 quiet text link, anchored by a high-craft fixed-`aspect-ratio` product showcase on a soft studio plane.
3. **Sticky Scroll-Linked Reveal:** `position: sticky` stage scrubbing product scale/angle/caption cleanly with scroll progress.
4. **Asymmetric Bento Grid (4–6 tiles):** `7/5` and `8/4` rows on `--grid-gutter`, strictly **one idea per tile**, tonal separation via `--bg-subtle`.
5. **Compact Spec Strip / Comparison:** Clean hairline dividers, right-aligned `tabular-nums` metrics.
6. **Minimal Footer:** Muted `--text-tertiary` links separated by a `1px` `--border-subtle` rule.

### B. Linear SaaS / Tool Blueprint (`linear-dark` default)
1. **Compact Glass Header** (`56px`) + optional `⌘K` command trigger pill + concise top nav.
2. **Hero + Live Interactive Product Frame:** Overhead `--bg-ambient-spotlight`, sharp left- or center-aligned headline (with optional `.heading-gradient`), primary + secondary actions, immediately followed by a **real interactive HTML/CSS software preview** (issue list, command menu, diff, timeline) softened into the canvas with `.ui-frame-mask`.
3. **Interactive Feature Bento:** Asymmetric cards where each tile embeds a focused micro-UI demonstration rather than generic icons or stock photos.
4. **Proof & Precision Metrics:** Tight horizontal key-value strip using `font-mono tabular-nums`.
5. **Quiet Final CTA & Minimal Footer:** Single focal statement + single action button.

---

## 2. Base Setup, Optical Typography & Metallic Headline Gradient

```css
body {
  background-color: var(--bg-canvas);
  color: var(--text-primary);
  font-family: var(--font-sans);
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Display / Hero headline: tight tracking, inverse leading, balanced wraps */
.heading-hero {
  font-family: var(--font-display);
  font-size: var(--text-4xl);
  font-weight: var(--weight-semibold);
  line-height: var(--leading-display); /* Automatically switches to 1.15 on <html lang="vi"> */
  letter-spacing: var(--tracking-display);
  text-wrap: balance;
  color: var(--text-primary);
}

/* Optional subtle metallic optical gradient for hero titles */
.heading-gradient {
  background: var(--gradient-headline);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.heading-section {
  font-family: var(--font-display);
  font-size: var(--text-3xl);
  font-weight: var(--weight-semibold);
  line-height: var(--leading-tight);
  letter-spacing: var(--tracking-heading);
  text-wrap: balance;
  color: var(--text-primary);
}

.prose-lead {
  font-size: var(--text-lg);
  line-height: var(--leading-relaxed);
  color: var(--text-secondary);
  max-width: var(--measure-body);
}

.eyebrow {
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  letter-spacing: var(--tracking-wide);
  text-transform: uppercase;
  color: var(--text-tertiary);
}

/* Width-stable dynamic numbers, prices, counters, telemetry */
.metric-number {
  font-family: var(--font-mono);
  font-variant-numeric: tabular-nums;
  letter-spacing: var(--tracking-heading);
}
```

---

## 3. Vibrant Glass Navbar, Ambient Spotlight & Live UI Mask Fade

```css
.navbar-glass {
  position: sticky;
  top: 0;
  z-index: 40;
  height: var(--header-height);
  background: var(--bg-glass);
  backdrop-filter: var(--backdrop-glass);
  -webkit-backdrop-filter: var(--backdrop-glass);
  border-bottom: 1px solid var(--border-subtle);
}

.navbar-glass__inner {
  max-width: var(--container-lg);
  height: 100%;
  margin-inline: auto;
  padding-inline: var(--space-4);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-4);
}

/* Calibrated overhead ambient light for hero sections (zero neon slop) */
.hero-stage {
  position: relative;
  overflow: clip;
  background-image: var(--bg-ambient-spotlight);
  padding-block: clamp(var(--space-16), 10vw, var(--space-40));
}

/* Linear signature: live interactive UI preview dissolving cleanly at the bottom edge */
.ui-frame-mask {
  -webkit-mask-image: linear-gradient(180deg, #000 62%, transparent 100%);
  mask-image: linear-gradient(180deg, #000 62%, transparent 100%);
}

/* Corner/right-edge fade for overflowing code/kanban/timeline previews in Bento tiles */
.ui-frame-mask--corner {
  -webkit-mask-image: linear-gradient(135deg, #000 58%, transparent 98%);
  mask-image: linear-gradient(135deg, #000 58%, transparent 98%);
}

/* Apple studio visual showcase frame: locked aspect ratio (zero CLS) */
.studio-frame {
  aspect-ratio: 16 / 10;
  width: 100%;
  border-radius: var(--radius-xl);
  background: var(--bg-subtle);
  box-shadow: var(--shadow-card);
  overflow: hidden;
  display: grid;
  place-items: center;
}
```

---

## 4. Concentric-Radius Card (Auto-Lighting per Theme)

Enforces $R_{\text{outer}} = R_{\text{inner}} + \text{padding}$ via CSS `calc()`. Automatically renders diffused ambient shadow in `apple-light` and `inset 0 1px 0` top-rim light + overhead sheen in `linear-dark`.

```css
.card {
  --card-pad: var(--space-3);            /* 12px */
  --card-inner-radius: var(--radius-md); /* 12px */

  padding: var(--card-pad);
  border-radius: calc(var(--card-inner-radius) + var(--card-pad)); /* Concentric: 24px */
  background: var(--surface-card-bg);
  box-shadow: var(--shadow-card);
  transition:
    transform var(--duration-fast) var(--ease-out-expo),
    box-shadow var(--duration-fast) var(--ease-out-expo);
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-card-hover);
}

.card__media {
  border-radius: var(--card-inner-radius); /* Exact 12px concentric match */
  overflow: hidden;
  border: 1px solid var(--border-subtle);
}

.card__body {
  padding: var(--space-4) var(--space-3) var(--space-2);
}

.card__title {
  font-family: var(--font-display);
  font-size: var(--text-xl);
  font-weight: var(--weight-semibold);
  line-height: var(--leading-snug);
  letter-spacing: var(--tracking-tight);
  color: var(--text-primary);
}

.card__desc {
  margin-top: var(--space-2);
  color: var(--text-secondary);
  font-size: var(--text-sm);
  line-height: var(--leading-normal);
  max-width: var(--measure-narrow);
}
```

---

## 5. Asymmetric Apple-Style Bento Grid & Macro Sections

- **Macro Whitespace:** `padding-block: clamp(var(--space-16), 9vw, var(--space-32))` between major bands.
- **Four Bento Rules:** asymmetric spans (`7/5`, `8/4`), uniform `--grid-gutter`, max 1 core idea + concise copy per tile, soft tonal depth instead of thick borders.

```css
.section-stage {
  padding-block: clamp(var(--space-16), 9vw, var(--space-32));
}

.bento-grid {
  max-width: var(--container-lg);
  margin-inline: auto;
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  gap: var(--grid-gutter);
}

.bento-tile--feature { grid-column: span 7; }
.bento-tile--side    { grid-column: span 5; }
.bento-tile--wide    { grid-column: span 8; }
.bento-tile--compact { grid-column: span 4; }

.bento-tile {
  --card-pad: var(--space-6);
  --card-inner-radius: var(--radius-md);

  min-width: 0;
  padding: var(--card-pad);
  border-radius: var(--radius-xl);
  background: var(--bg-subtle);
  box-shadow: 0 0 0 1px var(--border-subtle);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: var(--space-4);
}

[data-theme="linear-dark"] .bento-tile {
  background: var(--surface-card-bg);
  box-shadow: var(--shadow-card);
}

@media (max-width: 820px) {
  .bento-tile--feature,
  .bento-tile--side,
  .bento-tile--wide,
  .bento-tile--compact {
    grid-column: span 12;
  }
}
```

---

## 6. Spring Physics Presets & Scroll-Linked Storytelling (60–120fps)

### Calibrated Spring Presets (Framer Motion / Motion / React Spring)

| Preset | `stiffness` | `damping` | `mass` | Use Case |
|---|---:|---:|---:|---|
| **Linear Snappy** | `420` | `32` | `0.9` | Dropdowns, popovers, command palette, quick dialogs |
| **Tactile Micro** | `500` | `36` | `0.8` | Active tab indicator (`layoutId`), toggles, button springs |
| **Apple Showcase** | `180` | `26` | `1.0` | Large product card expansions, drawers, viewport reveals |

### CSS Scroll-Driven Animation (`animation-timeline: view()`) + Sticky Stage

```css
/* Progressive enhancement: GPU-composited pure-CSS scroll reveal */
@keyframes tdx-scroll-reveal {
  from {
    opacity: 0.25;
    transform: translateY(28px) scale(0.96);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@supports (animation-timeline: view()) {
  .scroll-reveal {
    animation: tdx-scroll-reveal linear both;
    animation-timeline: view();
    animation-range: entry 10% cover 38%;
  }
}

/* Apple sticky scrubbing stage: bind --progress (0..1) via scroll/rAF */
.story-track {
  position: relative;
  min-height: 220vh;
}

.story-stage {
  position: sticky;
  top: var(--header-height);
  height: calc(100svh - var(--header-height));
  display: grid;
  place-items: center;
  overflow: hidden;
}

.story-subject {
  transform: scale(calc(0.92 + var(--progress, 0) * 0.08))
             translateY(calc((1 - var(--progress, 0)) * 24px));
  opacity: clamp(0.25, calc(0.25 + var(--progress, 0) * 0.75), 1);
  will-change: transform, opacity;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-reveal { animation: none; opacity: 1; transform: none; }
  .story-track { min-height: auto; }
  .story-stage { position: static; height: auto; padding-block: var(--space-16); }
  .story-subject { transform: none; opacity: 1; will-change: auto; }
}
```

```js
// 60–120fps rAF scrubber fallback for .story-track (updates CSS var --progress 0..1)
export function bindStickyStory(trackEl) {
  if (matchMedia("(prefers-reduced-motion: reduce)").matches) return () => {};
  let rafId = 0;
  const update = () => {
    rafId = 0;
    const rect = trackEl.getBoundingClientRect();
    const scrollable = Math.max(1, trackEl.offsetHeight - window.innerHeight);
    const progress = Math.min(1, Math.max(0, -rect.top / scrollable));
    trackEl.style.setProperty("--progress", progress.toFixed(4));
  };
  const onScroll = () => { if (!rafId) rafId = requestAnimationFrame(update); };
  window.addEventListener("scroll", onScroll, { passive: true });
  update();
  return () => { window.removeEventListener("scroll", onScroll); cancelAnimationFrame(rafId); };
}
```

---

## 7. Instant-Response Buttons & Optical Alignment

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  height: var(--control-height);
  padding-inline: var(--space-4);
  border: 0;
  border-radius: var(--radius-full); /* Use --radius-sm (8px) for Linear dense toolbars */
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  cursor: pointer;
  white-space: nowrap;
  transition:
    background-color var(--duration-instant) var(--ease-out-expo),
    transform var(--duration-instant) var(--ease-out-expo),
    box-shadow var(--duration-instant) var(--ease-out-expo),
    color var(--duration-instant) var(--ease-out-expo);
}

.btn:active:not(:disabled) { transform: scale(0.98); }
.btn:focus-visible { outline: 2px solid var(--accent-ring); outline-offset: 2px; }
.btn:disabled { opacity: 0.45; cursor: not-allowed; }

.btn-primary {
  background: var(--accent-primary);
  color: var(--text-on-accent);
  box-shadow: var(--shadow-xs);
}
.btn-primary:hover:not(:disabled) { background: var(--accent-primary-hover); }

.btn-secondary {
  background: var(--bg-surface-1);
  color: var(--text-primary);
  box-shadow: var(--shadow-xs), 0 0 0 1px var(--border-default);
}
.btn-secondary:hover:not(:disabled) { background: var(--bg-surface-2); }

.btn-ghost { background: transparent; color: var(--text-secondary); }
.btn-ghost:hover:not(:disabled) { background: var(--bg-surface-3); color: var(--text-primary); }

/* Icon-only control: ALWAYS include aria-label */
.btn-icon { width: var(--control-height); padding: 0; }

/* Optical alignment nudge for asymmetric shapes (e.g., Play triangle inside circle) */
.icon-optical-play { transform: translateX(1.5px); }
```

---

## 8. Operational & SaaS Components (Linear-Grade Density)

### StatusBadge (Icon + Label on Tinted Surface)
Never use color alone and never use saturated fills with white text.
```css
.status-badge {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
  padding: 2px 8px;
  border-radius: var(--radius-xs);
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  border: 1px solid var(--border-subtle);
}
.status-badge--success { color: var(--status-success); background: var(--status-success-bg); border-color: var(--status-success-border); }
.status-badge--warning { color: var(--status-warning); background: var(--status-warning-bg); border-color: var(--status-warning-border); }
.status-badge--danger  { color: var(--status-danger);  background: var(--status-danger-bg);  border-color: var(--status-danger-border); }
.status-badge--info    { color: var(--status-info);    background: var(--status-info-bg);    border-color: var(--status-info-border); }
```

### KPI Card (Color Only on Violation)
- Neutral card border/shadow always; values stay `--text-primary` by default (`font-mono tabular-nums`) and switch to `--status-danger` / `--status-warning` **only** when crossing an explicit threshold displayed in the sub-label.

### Inputs & Command Search
```css
.field-input {
  height: var(--control-height);
  padding-inline: var(--space-3);
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-default);
  background: var(--bg-surface-1);
  color: var(--text-primary);
  font-size: var(--text-sm);
  transition: border-color var(--duration-instant) var(--ease-out-expo),
              box-shadow var(--duration-instant) var(--ease-out-expo);
}
.field-input::placeholder { color: var(--text-tertiary); }
.field-input:focus-visible {
  outline: none;
  border-color: var(--accent-primary);
  box-shadow: 0 0 0 3px var(--accent-ring);
}
```

### DataTable
- Sticky header: `position: sticky; top: 0; background: var(--bg-subtle); font-size: var(--text-xs); letter-spacing: var(--tracking-wide); text-transform: uppercase; color: var(--text-tertiary); border-bottom: 1px solid var(--border-subtle);`
- Body cells: `font-size: var(--text-sm); color: var(--text-primary);` with numeric columns right-aligned (`text-align: right; font-family: var(--font-mono); font-variant-numeric: tabular-nums;`).
- Selectable rows: keyboard focusable (`tabindex="0"`, `aria-selected`), `hover` → `var(--bg-surface-2)`, crisp `:focus-visible` inset ring.

### Complete UI States Matrix
Every view and async component must cover: **default · hover · focus-visible · active · disabled · loading (skeleton) · empty (actionable guidance) · error (clear recovery action)** in both `apple-light` and `linear-dark` across `390px`, `820px`, and `1440px`.

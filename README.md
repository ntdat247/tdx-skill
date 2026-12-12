# tdx-skill

A modern, precision frontend design skill for AI coding agents (Antigravity, Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf, ZCode) inspired by **Apple Light** and **Linear Dark** craftsmanship.

## Core Architecture (5 Pillars)

1. **Typography as Architecture:** Negative optical tracking (`-0.025em` to `-0.045em`) for large headings, inverse line-height ratios (`1.05–1.15` display, `1.55–1.65` body with `≤ 65ch` measure), 4-tier tonal contrast hierarchy, `tabular-nums`, `text-wrap: balance`, and Vietnamese stacked-diacritic safety (`--leading-display-vi`).
2. **Whitespace, Grid & Optical Geometry:** Strict Macro (`96–160px`) vs Micro (`4–12px`) spacing, asymmetric Apple-style Bento Grids (uniform gutter, one idea per tile), concentric border radius (`R_outer = R_inner + padding`), optical icon alignment, and live interactive UI showcases with `mask-image` edge fades.
3. **Surface Craft & Calibrated Light:** Two-tier CSS token architecture (`references/tokens-core.css` + `references/tokens-themes.css`) switching seamlessly via `data-theme="apple-light"` and `data-theme="linear-dark"` — top-rim hairline lighting (`inset 0 1px 0`) + subtle ambient spotlight in dark mode, diffused multi-layer shadows in light mode, vibrant `blur() + saturate()` glassmorphism, and 85–90%+ neutral color discipline.
4. **Physics-Based Motion & Scroll Choreography:** Zero `linear` easing; snappy `cubic-bezier(0.16, 1, 0.3, 1)` (`120–180ms` for instant Linear feedback, `300–550ms` for Apple transitions), calibrated Spring Physics presets, GPU-only `transform`/`opacity`/`clip-path` animation, `position: sticky` scroll-linked storytelling (`animation-timeline: view()` + `rAF` fallback), and token-level `prefers-reduced-motion: reduce`.
5. **Anti-AI Discipline, Accessibility & Completeness:** Zero neon-blob clichés, zero generic 3-card icon grids, zero marketing buzzwords, semantic HTML, `:focus-visible`, `aria-label`, 44px coarse touch targets, complete `empty`/`loading`/`error` states, and Page Blueprints (`references/components-recipes.md`).

## Installation

```bash
npx skills add ntdat247/tdx-skill
```

## Update

```bash
npx skills update tdx-skill
```

- `-g, --global` — global (user-level) installs only · `-p, --project` — project installs only · `-y, --yes` — skip the scope prompt
- Alternative: re-run `npx skills add ntdat247/tdx-skill` — reinstall is idempotent and overwrites with the latest version
- Check what is installed (and where) with `npx skills ls -g`

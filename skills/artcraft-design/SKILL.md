---
name: artcraft-design
description: One ArtCraft design-system router for two deliberately separate themes — Brand (getartcraft.com marketing/web: warm paper + charcoal dual theme, Archivo/Inter/Geist Mono/Instrument Serif, 1280px frame, inverted CTAs, reveal motion) and Launcher (ArtCraft Launcher desktop tool UI: dark-only blue-black, Geist Sans/Mono, 54px topbar, segmented tabs, bordered rows, card grid, 33px status bar). Use for ArtCraft marketing pages, branded web/mobile apps, desktop Tauri/Electron tool shells, or Launcher restyles. Themes share rules only — never alias tokens.
---

# ArtCraft Design

Router skill for the ArtCraft visual systems. Pick **one theme** per surface; read the shared rules and that theme's files. Themes share principles (square chrome, hairlines, semantic tokens) but **never share or alias tokens, palettes, type stacks, or geometry**.

## Routing table

| Request | Theme | Read |
| --- | --- | --- |
| ArtCraft website, landing page, docs, marketing | Brand | `themes/brand/tokens.css`, `themes/brand/web.md`, `themes/brand/components.md`, `extras/marketing-flourishes.md` only if marketing extras are requested |
| Branded responsive/mobile web or PWA | Brand | above + `shared/mobile.md` |
| Brand web app in a desktop window (content app) | Brand | above + `shared/shells.md` (no invented custom desktop shell; use brand web layout with native window chrome) |
| ArtCraft Launcher look, dense desktop tool UI, Tauri/Electron tool shell, Apps/Library screen | Launcher | `themes/launcher/tokens.css`, `themes/launcher/launcher.md`, `themes/launcher/reference/launcher-apps-screen.webp` |
| New product surface, unsure | — | Decide by density and platform: editorial/web/mobile → Brand; dense native desktop tool → Launcher. Never blend both palettes in one surface. |

## Shared core rules

1. **One theme per surface.** Import exactly one theme's `tokens.css`. Brand defines `--bg`, `--ink`, `--line`, `--accent-ink`…; Launcher defines `--background`, `--foreground`, `--card`, `--border`, `--ring`… They are not aliased. A hybrid project puts themes in isolated roots/routes/iframes with a documented seam.
2. **Square chrome.** Zero border radius on buttons, inputs, cards, dialogs, tabs, menus, bars. Brand: zero everywhere. Launcher: zero everywhere except icon tiles `rounded-[10px]` (44px row tile) / `rounded-[12px]` (56px feature tile).
3. **Hairlines build structure.** Separate surfaces with 1px borders and hairline grids (`grid gap-px bg-line` or launcher equivalents). Brand allows shadows only on floating overlays and product icon art; Launcher forbids shadows, blur, gradients, and glass (toasts force shadow-none).
4. **Semantic tokens only.** Raw hex lives only in each theme's `tokens.css`. Components use semantic utilities. Never import Brand colors into Launcher or Launcher colors into Brand.
5. **Accessible by default.** Visible `:focus-visible` ring, icon-only controls have `aria-label` (+ `title` in Launcher), keyboard reachability, no information carried only by color/hover. Contrast minimums are in `meta/contrast.md`: Brand `--faint` is decorative-only; Launcher micro text uses full `--muted-foreground`, never `/70`.
6. **Reduced motion.** Honor `prefers-reduced-motion: reduce` (all transitions/animations near-zero or disabled). Brand reveals/choreography run only under `no-preference`; Launcher motion is limited to ~150ms color/border/background feedback.
7. **Tailwind CSS v4 required.** Both theme token files use `@import "tailwindcss"` and `@theme inline`; no `tailwind.config.js`. Fonts are bundled locally (@fontsource) for Tauri/Electron/offline use.
8. **Neutral examples.** Docs use generic product/workspace content; never copy a specific app's domain into a new project's UI.
9. **Mobile is not shrunk desktop.** On touch surfaces use ≥44px targets, safe areas, `svh/dvh`, `active:` feedback, and no hover-only actions (`shared/mobile.md`). Launcher is desktop-only.
10. **Do not silently merge themes.** Launcher stays intentionally dark-only; Brand keeps its dual theme. If a request straddles both, state which surfaces use which theme.

## Shared files

| File | Contents |
| --- | --- |
| `shared/core.md` | Expanded shared rules, token-isolation contract, accessibility, Tailwind v4 setup, fallback rules |
| `shared/shells.md` | Shell routing matrix, pre-paint theme script, Tauri/Electron guard rules, drag regions, no invented brand desktop shell |
| `shared/mobile.md` | Touch targets, safe areas, breakpoints, mobile nav, no hover-only actions, forms, QA |
| `meta/contrast.md` | Computed WCAG ratios and token usage rules (`--faint`, Launcher `/70` fix) |

## Theme files

### Brand — `themes/brand/`

| File | Contents |
| --- | --- |
| `tokens.css` | Tailwind v4 tokens, light-first default + dark, base layer, `.font-display`, `.hud-label`, `.invert-block`, theme transition, reduced motion |
| `web.md` | Web shell: 48px sticky nav, mobile menu, 1280px frame, sticky eyebrows, footer, theme toggle |
| `components.md` | Buttons, links, HUD labels, grids, cards, chips, product cards, footer, overlays, forms, scoped product accents |

Marketing-only effects (snow, ruler, ticks, marquee, plan cards, article typography, GSAP choreography, hero wordmark intro) are in `extras/marketing-flourishes.md` — not part of product-app foundations.

### Launcher — `themes/launcher/`

| File | Contents |
| --- | --- |
| `tokens.css` | Dark-only tokens (deduped `:root`), Tailwind v4 mapping, fonts, base layer, selection/focus vars |
| `launcher.md` | 54px topbar with tabs/search, optional sidebar, 60px toolbar/tabs, card grid + bordered row list, per-item accent text, joined controls, status bar, dialogs/toasts, fallback rule, screenshot annotations |
| `reference/launcher-apps-screen.webp` | 1600px reference screenshot (Apps grid) |

### Extras and meta

| Path | Contents |
| --- | --- |
| `extras/marketing-flourishes.md` | Brand marketing-only motifs and motion |
| `meta/decisions.md` | Resolved architecture decisions (theme default, mobile nav, flourishes, accents, Launcher dark-only) |
| `meta/changelog.md` | Version history (v2.0.0 restructure, all prior versions) |
| `meta/unverified.md` | Items not visually/browser verified |
| `meta/open-questions.md` | Remaining open questions |
| `meta/validation.md` | Built landing page + app screen, comparisons, differences, fixes applied |

## Workflow

1. Choose theme via routing table; read `shared/core.md` and `shared/shells.md` (or `shared/mobile.md` for touch).
2. Copy that theme's `tokens.css` into the app's main stylesheet; install fonts from its header comment.
3. Add the pre-paint theme script / theme setup (see `shared/shells.md`).
4. Compose the shell (`themes/brand/web.md` or `themes/launcher/launcher.md`) and components.
5. Check `meta/contrast.md` rules, focus states, reduced motion, and the theme's checklist.
6. Never edit one theme by copying values from the other; add a decision in `meta/decisions.md` and a changelog entry instead.

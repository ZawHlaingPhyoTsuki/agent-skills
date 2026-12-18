# Changelog

## 2026-12-19 — v2.0.0 (restructure)
- Merged `skills/artcraft-brand` and `skills/artcraft-dark-ui` into one router skill `skills/artcraft-design/`; deleted both old skill folders.
- New structure: `SKILL.md` (router, <150 lines), `shared/` (core, shells, mobile), `themes/brand/`, `themes/launcher/`, `extras/`, `meta/`.
- Tokens remain separate per theme and are **not** aliased.
- Deleted invented `brand/shell-desktop.md`; desktop tool UIs route to Launcher; branded web apps in desktop windows use native chrome.
- Fixed marketing theme default: explicit `data-theme="light"` on marketing pages; app shells follow `prefers-color-scheme` until toggled.
- Fixed `text-normal` → `font-normal`; removed stray form note; fixed rule-number references; `text-faint` made decorative-only after contrast audit.
- Moved marketing-only material (hero wordmark intro, snow, ruler, ticks, marquee, plan cards, article typography, GSAP choreography) to `extras/marketing-flourishes.md`.
- Launcher: applied all fixes — card grid + bordered row list, optional sidebar, top-bar tabs/search, per-item accent text (`--title-accent` / `var(--item-accent)`), joined controls, neutral examples, fallback rules, screenshot annotations, no raw hex in `::selection`, deduped `:root`/`.dark` token blocks.
- Launcher contrast: `/70` micro text moved to full `--muted-foreground`; added contrast-safe selection tokens.
- Screenshot downscaled 1864×1161 PNG → 1600×997 WebP (88.9 KB) at `themes/launcher/reference/launcher-apps-screen.webp`.
- Validation: compiled both token files with Tailwind v4.3.5 and rendered temporary landing/app pages outside the repo; fixed noted differences (see `meta/validation.md`). Full screenshot diff was not completed (stopped at user request).
- Added `meta/`: decisions, contrast, changelog, unverified, open-questions, validation.

## 2026-12-19 — v1.1.0 (brand)
- Resolved the five open questions: system-preference default for app shells (marketing light-first), no default mobile bottom bar, marketing-only hero intro/snow/ruler/scanline, scoped product `--app` accents allowed in app chrome, Launcher kept dark-only and separate.

## 2026-12-19 — v1.0.0 (brand + dark-ui initial extractions)
- Brand extracted from https://getartcraft.com/ (HTML, CSS bundle, fonts, client JS motion values): light/dark color tokens, alpha hairlines, invert pair, accents, theme-color meta, theme persistence key, Archivo/Inter/Geist Mono/Instrument Serif, type recipes, 1280px frame, 48px nav, Tailwind breakpoints, zero radii, motion timings.
- Launcher (`artcraft-dark-ui`) extracted from EnvVault: blue-black surfaces, `#5468ff` ring accent, Geist Sans/Mono, 54px topbar, 60px toolbar, 33px status bar, 260px sidebar, 36px controls, 10/12px rounded icon tiles, card grid + row list, reference screenshot.

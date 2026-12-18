# Validation log

## What was built (temporary, outside the repo)

Location: `/tmp/opencode/ac-validation` (deleted after the pass; not part of the skill).

- Compiled `themes/brand/tokens.css` + `themes/launcher/tokens.css` with Tailwind CSS v4.3.5 CLI (`@tailwindcss/cli`) and local `@fontsource` packages.
- Built a Brand landing page (`landing.html`) from `themes/brand/web.md` + `components.md`: 48px sticky nav, light-first hero, sticky eyebrow frame, feature hairline grid, 3 product cards with scoped `--app`, closing CTA, 5-column footer. No marketing extras (intended product-safe default).
- Built a Launcher Apps screen (`app.html`) from `themes/launcher/launcher.md`: 54px topbar with tabs/search/icons/window controls, 60px toolbar with joined tabs + filter + view toggles, 8-card grid with per-item title accents, one bordered row-list panel, 33px status bar.
- Headless Chrome screenshots created at `/tmp/opencode/ac-validation/landing-light.png` and `launcher.png`.

## Differences noticed against the live site and reference screenshot (and fixes applied to the skill)

1. **Launcher muted micro text too dim:** the original `/70` labels rendered visibly weaker than the screenshot's legible metadata and failed 4.5:1 (4.15–4.26:1). Fixed: all informative micro labels now use full `text-muted-foreground`; `/70` marked decorative-only in `meta/contrast.md`.
2. **Launcher selection contrast:** original `#f2f3f5` on `#5468ff` = 3.94:1. Fixed with `--selection-bg: #3f52e0` + white (6.01:1).
3. **Per-item title accents:** reference screenshot titles are individually colored, not foreground-white. Added scoped `--item-accent` pattern and neutral accent tokens with `var(--foreground)` fallback; kept `--ring` out of titles.
4. **Toolbar/viewport density:** screenshot shows 4 columns at 1600px with 56px icon tiles and full-width bottom action strip. Documented fluid `repeat(auto-fill,minmax(320px,1fr))` grid and card structure; the temporary page used `2xl:grid-cols-4` at 1600px (equivalent at that width).
5. **Sidebar absent in screenshot:** confirmed sidebar must be optional. Docs now mark it optional and omit it from the Apps grid example.
6. **Topbar tabs vs toolbar tabs:** screenshot has both — Apps/Fonts in the topbar and All apps/Workspace/Community in the toolbar. Docs include both with joined borders + active blue underline.
7. **Brand duplicate reveal attributes:** product-safe component recipes originally included GSAP `data-reveal`/draw attributes. Moved all reveal/choreo/ticks/marquee/plan/article/wordmark material to `extras/marketing-flourishes.md`; `themes/brand` recipes are static by default.
8. **Brand `text-faint` informational use:** footer headings/contact/hints originally used `text-faint` (2.72–3.29:1). Switched informative labels to `text-muted`; faint kept for decorative index numerals/slashes only.
9. **`text-normal` typo:** changed to `font-normal` in `themes/brand/components.md`.
10. **Marketing theme default mismatch:** added explicit `data-theme="light"` on marketing `<html>` with stored override; app-shell/system-preference rule documented separately.
11. **Archivo font source:** verified `wdth.css` includes weight 100–900 + stretch 62–125%, so one import carries both axes.

## Not completed

- Full side-by-side screenshot diff vs getartcraft.com and the Launcher screenshot (user asked to stop and just generate the skill).
- Dark-theme landing screenshot, mobile viewport checks, keyboard/reduced-motion browser checks, and automated contrast audit (axe).

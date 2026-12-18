# Shells

Shells are split per platform and per theme. There is no generic "brand desktop shell": Brand is a web/marketing system; dense native desktop tool windows use the Launcher theme.

## Routing matrix

| Surface | Shell | Theme files |
| --- | --- | --- |
| Marketing website / docs / landing page | Brand web shell: sticky 48px nav, 1280px bordered frame, sticky section eyebrows, footer | `themes/brand/web.md`, `themes/brand/components.md` |
| Branded responsive/mobile web or PWA | Brand web shell + touch rules | `themes/brand/web.md` + `shared/mobile.md` |
| Branded web app served in Tauri/Electron **without** native tool chrome | Keep the brand web layout inside the webview; use native OS window chrome; no invented brand titlebar, status bar, or sidebar override | `themes/brand/web.md` + this file |
| Launcher-style desktop tool UI (Tauri/Electron, Apps/library/key-value tools) | Launcher desktop shell: 54px topbar, optional sidebar, 60px toolbar, 33px status bar, optional custom window controls | `themes/launcher/launcher.md` |
| Custom frameless desktop tool window | Launcher theme only (tool UIs route here) | `themes/launcher/launcher.md` |

If a desktop app contains a Brand marketing/onboarding surface next to a Launcher tool surface, isolate each theme at the route/window level and document the seam. Do not mix tokens in one toolbar or screen.

## Brand web shell essentials

- `html` defaults to `data-theme="light"` on marketing pages (explicit light-first, independent of OS preference). A stored `"dark"` choice in `localStorage["artcraft-theme"]` overrides it.
- App shells using Brand tokens follow system preference until the user chooses explicitly (see `themes/brand/web.md` script).
- Sticky 48px nav, `max-w-[1280px] border-x border-line` frame, sticky eyebrow `top-12`, footer hairline grid. Details in `themes/brand/web.md`.

## Launcher desktop shell essentials

- Dark-only tokens; single `:root` block. No theme toggle required.
- Custom topbar `h-[54px]`, optional sidebar `w-[260px]`, toolbar `h-[60px]`, status bar `h-[33px]`.
- Tauri: `data-tauri-drag-region` on the header and non-interactive spacer/text nodes only; guard `getCurrentWindow()` in `try/catch` for browser preview. Electron: `-webkit-app-region: drag` / `no-drag` with `frame: false`.
- Window control cells `w-[46px]` full height; close hover `bg-destructive/20 text-destructive`; icon buttons `aria-label` + `title`.
- Details, components and screenshot annotations in `themes/launcher/launcher.md`.

## Pre-paint theme script (Brand)

Place in `<head>` before stylesheets/paint. Marketing pages set `data-theme="light"` in the HTML element directly; the script only applies a stored override. Brand app shells leave `data-theme` unset on first run so `prefers-color-scheme` applies.

```html
<!-- Marketing page: <html lang="en" data-theme="light"> -->
<script>
  (function () {
    try {
      var t = localStorage.getItem("artcraft-theme");
      if (t === "light" || t === "dark") document.documentElement.setAttribute("data-theme", t);
      // App shells only: do NOT default to light; remove the static data-theme="light".
      // With no attribute and no stored value, CSS prefers-color-scheme wins.
    } catch (e) {}
  })();
</script>
```

- If marketing JS handles a theme toggle, update `data-theme` + `localStorage["artcraft-theme"]` and briefly add `theme-anim` on `<html>` for the 400ms registered-property transition.
- Update `<meta name="theme-color">` for light `#f2f1ee` and dark `#0b0b0c` with media queries.

## Shared desktop platform notes (either theme, where applicable)

- Set the native window background to the theme's page background at creation to avoid a flash (`#f2f1ee` / `#121316` for Brand light/dark; `#0d0e11` for Launcher). Resolve Brand's effective theme before creating the window if possible.
- Never put drag-region attributes on buttons, links, or inputs.
- Bundle fonts locally via the theme's `tokens.css` imports; do not fetch fonts at runtime in Tauri/Electron.
- Browser preview: guard Tauri/Electron APIs so the dev preview works without the runtime.
- Minimum window sizes are app-defined; ensure content remains usable at 720×480 for Launcher-style shells.
- Keyboard/focus behavior must match the theme's accessibility rules (`shared/core.md`).

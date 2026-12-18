# Launcher theme — desktop tool UI

Dense dark-only desktop shell for Tauri/Electron/React + Tailwind v4. Tokens in `themes/launcher/tokens.css`; reference screenshot `themes/launcher/reference/launcher-apps-screen.webp` (1600×997). Launcher is **desktop-only**; do not apply `shared/mobile.md`. Neutral content only. Icons: `lucide-react`, strokeWidth 1.5.

## Screenshot annotations (`launcher-apps-screen.webp`)

| # | Region | What the screenshot shows |
| --- | --- | --- |
| 1 | Topbar (`54px`, `bg-sidebar`) | Left: blue mark + `ARTCRAFT` wordmark (uppercase, tracked). Tabs **Apps / Fonts** in a joined bordered box; active tab `bg-accent` + 2px blue bottom underline. Center: search field `Search apps, fonts` with `Ctrl+K` kbd. Right: bell + settings icon cells, then window min/max/close cells. |
| 2 | Toolbar (`60px`) | Left: joined segmented tabs **All apps / ArtCraft / Community** (active `bg-accent`, border between items), then a bordered **Installed** select + square lock icon button. Right: refresh and grid-view square icon buttons. No bottom border. |
| 3 | Main grid | 4-column card grid (`gap-4`, `px-8 pt-[30px]`). Cards: `bg-card border border-border`, ~56px rounded-[12px] icon art, **colored title per item**, muted description, `By <publisher>` + `Current/Available Version · <mono>` line, 3-dot menu button top-right, bottom strip separated by border with full-width **Open** button or `N downloads` + **Install** button. |
| 4 | Status bar (`33px`) | Left: `CHECKED 10 MIN AGO · USING ARTCRAFT API AND GITHUB` (uppercase 10px micro). Right: square icon links (globe, GitHub, Discord, X, YouTube, etc.). |
| 5 | No sidebar on this screen | Sidebar is optional; use it for Library/Filters views, not mandatory on every screen. |

Per-item accent text in the screenshot: titles take an item-specific bright accent (white, orange, green, cyan, red, pink, purple, amber…). Use the scoped `--item-accent` pattern below — not global `--ring`. No raw hex in JSX; item accent values live in a data module or scoped CSS variables.

## Core rules (Launcher-specific)

1. **Dark-only.** Tokens are already dark. Add `class="dark"` to `<html>` so `dark:` variants behave. No theme toggle requirement.
2. **Borders, not shadows.** No `shadow-*`, blur, gradients, or glass. Toasts force `!shadow-none`. Modal backdrop `bg-black/70`, no blur.
3. **Zero radius on chrome.** `--radius: 0rem` and `--radius-*: 0rem`. Only icon tiles round: `rounded-[10px]` (44px row tile) or `rounded-[12px]` (56px feature/card tile).
4. **Semantic tokens only.** No hex in `className`; raw hex only in `tokens.css` (or scoped accent data). `::selection` uses `--selection-bg`/`--selection-fg`.
5. **Blue is never a button fill.** `--ring` (`#5468ff`) is reserved for focus outline, active tab underline, selected-row bar, icon glyphs, and revealed values. Primary buttons: `bg-primary` + `border-input`.
6. **Compact density.** Controls 36px (`h-9`); micro labels 10px uppercase `tracking-[0.1em]`; body 13px; keys/values/IDs Geist Mono.
7. **Contrast.** Informative micro labels use `text-muted-foreground` (full, 7.18:1 on card). `text-muted-foreground/70` is decorative-only (4.15–4.26:1) — never for labels, counts, hints, or status text that carry information. See `meta/contrast.md`.
8. **Minimal motion.** Only `150ms` color/border/background transitions; reduced-motion kills them.
9. **Accessibility.** Icon-only buttons need `aria-label` and `title`. Focus ring `1px solid var(--ring)`, offset `1px`, no glow. Keyboard reachable everywhere; `aria-expanded`/`aria-controls` on disclosures.

## Shell geometry

| Region | Size | Surface |
| --- | --- | --- |
| Top bar | `h-[54px]` | `bg-sidebar border-b border-border` |
| Sidebar (optional) | `w-[260px]` | `bg-sidebar border-r border-sidebar-border` |
| Sidebar header | `h-[60px] px-4` | aligns with toolbar |
| Toolbar / tabs / search row | `h-[60px] px-8`, no bottom border | transparent on page bg |
| Main scroll | `px-8 pb-8 pt-[30px]` | `bg-background` |
| Status bar | `h-[33px] px-4` | `bg-background border-t border-border` |

Shell: `<div className="flex h-full min-h-screen flex-col bg-background text-foreground">` → topbar → `<div className="flex min-h-0 flex-1">` sidebar + `<main className="flex min-w-0 flex-1 flex-col">` → status bar.

## Top bar (54px)

```tsx
<header
  data-tauri-drag-region
  className="flex h-[54px] shrink-0 select-none items-center justify-between border-b border-border bg-sidebar pl-4"
>
  <div className="flex h-full items-center gap-4">
    <div data-tauri-drag-region className="flex items-center gap-2.5">
      <LogoMark className="h-[19px] w-[19px] text-ring" aria-hidden="true" />
      <span className="text-[15px] font-bold uppercase tracking-[0.14em] text-foreground">Workspace</span>
    </div>
    <nav aria-label="Primary" className="flex h-9 items-stretch border border-border bg-secondary">
      <button aria-current="page" className="relative flex items-center border-r border-border bg-accent px-4 text-[12px] font-medium text-foreground after:absolute after:inset-x-0 after:bottom-0 after:h-0.5 after:bg-ring">Apps</button>
      <button className="flex items-center px-4 text-[12px] font-medium text-muted-foreground transition-colors duration-150 hover:text-foreground">Fonts</button>
    </nav>
  </div>

  <div data-tauri-drag-region className="mx-4 flex min-w-0 max-w-[420px] flex-1 justify-center">
    <label className="flex h-9 w-full items-center gap-2 border border-input bg-secondary px-3">
      <Search size={14} strokeWidth={1.5} className="shrink-0 text-muted-foreground" aria-hidden="true" />
      <input
        type="search"
        aria-label="Search apps and fonts"
        placeholder="Search apps, fonts"
        className="min-w-0 flex-1 bg-transparent text-[12px] text-foreground outline-none placeholder:text-muted-foreground"
      />
      <kbd className="inline-flex h-5 shrink-0 items-center border border-border bg-card px-1.5 font-mono text-[10px] text-muted-foreground">Ctrl+K</kbd>
    </label>
  </div>

  <div className="flex h-full shrink-0 items-stretch">
    <button aria-label="Notifications" title="Notifications" className="flex w-[46px] items-center justify-center text-muted-foreground transition-colors duration-150 hover:bg-accent hover:text-foreground">
      <Bell size={16} strokeWidth={1.5} aria-hidden="true" />
    </button>
    <button aria-label="Settings" title="Settings" className="flex w-[46px] items-center justify-center text-muted-foreground transition-colors duration-150 hover:bg-accent hover:text-foreground">
      <Settings size={16} strokeWidth={1.5} aria-hidden="true" />
    </button>
    {/* Windows/Linux window controls: each w-[46px] h-full; close hovers bg-destructive/20 text-destructive */}
  </div>
</header>
```

- `data-tauri-drag-region` goes on the header, spacer/text nodes — **never** on buttons, links, inputs. Electron: `-webkit-app-region: drag` / `no-drag` on every interactive cell.
- On macOS with native traffic lights, add left inset and hide custom window controls.
- Guard Tauri window APIs so browser preview doesn't crash:

```ts
async function appWindow() {
  try {
    const { getCurrentWindow } = await import("@tauri-apps/api/window");
    return getCurrentWindow();
  } catch {
    return null; // browser preview fallback
  }
}
```

- Max/restore icon: inline 12px SVG of two overlapping squares, swaps on maximize/unmaximize.

## Toolbar with joined tabs + filters (60px)

Joined segmented control = single bordered container with `divide-x divide-border` children; no gaps.

```tsx
<div className="flex min-h-[60px] shrink-0 items-center justify-between gap-3 px-8">
  <div className="flex items-center gap-3">
    <div role="tablist" aria-label="App source" className="flex h-9 items-stretch divide-x divide-border border border-border bg-secondary">
      {sources.map((source) => (
        <button
          key={source.id}
          role="tab"
          aria-selected={source.id === activeSource}
          className={cn(
            "inline-flex items-center px-3.5 text-[12px] font-medium transition-colors duration-150",
            source.id === activeSource
              ? "bg-accent text-foreground"
              : "text-muted-foreground hover:bg-accent hover:text-foreground",
          )}
        >
          {source.label}
        </button>
      ))}
    </div>

    <div className="flex h-9 items-stretch border border-border bg-secondary">
      <button className="inline-flex items-center gap-2 pl-3 pr-2 text-[12px] font-medium text-foreground">
        <span className="text-muted-foreground">Installed</span>
        <ChevronDown size={14} strokeWidth={1.5} className="text-muted-foreground" aria-hidden="true" />
      </button>
      <button aria-label="Filter locked items" title="Filter locked items" className="flex w-9 items-center justify-center border-l border-border text-muted-foreground transition-colors duration-150 hover:bg-accent hover:text-foreground">
        <Lock size={14} strokeWidth={1.5} aria-hidden="true" />
      </button>
    </div>
  </div>

  <div className="flex h-9 items-stretch border border-border bg-secondary">
    <button aria-label="Refresh list" title="Refresh list" className="flex w-9 items-center justify-center border-r border-border text-muted-foreground transition-colors duration-150 hover:bg-accent hover:text-foreground">
      <RefreshCw size={14} strokeWidth={1.5} aria-hidden="true" />
    </button>
    <button aria-label="Grid view" title="Grid view" aria-pressed="true" className="flex w-9 items-center justify-center bg-accent text-foreground">
      <LayoutGrid size={14} strokeWidth={1.5} aria-hidden="true" />
    </button>
    <button aria-label="List view" title="List view" aria-pressed="false" className="flex w-9 items-center justify-center border-l border-border text-muted-foreground transition-colors duration-150 hover:bg-accent hover:text-foreground">
      <List size={14} strokeWidth={1.5} aria-hidden="true" />
    </button>
  </div>
</div>
```

- Joined controls: one outer `border border-border`/`border-input`, children `divide-x divide-border` or `border-l border-border first:border-l-0`; active segment `bg-accent` (+ `after:h-0.5 after:bg-ring` for tabs).
- Toolbar is transparent on `bg-background`; no bottom border.

## Optional sidebar (`260px`)

Use the sidebar for Library/filter navigation; omit it on app-store-style grid screens like the reference screenshot.

```tsx
<aside className="flex w-[260px] shrink-0 flex-col border-r border-sidebar-border bg-sidebar">
  <div className="flex h-[60px] shrink-0 items-center justify-between px-4">
    <span className="text-[10px] font-semibold uppercase tracking-[0.12em] text-muted-foreground">Library</span>
    <button aria-label="New item" title="New item" className="flex h-9 w-9 items-center justify-center border border-border bg-secondary text-foreground transition-colors duration-150 hover:border-input hover:bg-accent">
      <Plus size={14} strokeWidth={1.5} aria-hidden="true" />
    </button>
  </div>
  <nav aria-label="Library" className="flex-1 overflow-auto px-2 pb-3">
    <a aria-current="page" className="relative flex items-center justify-between px-2.5 py-2 text-[13px] font-medium bg-sidebar-accent text-sidebar-accent-foreground before:absolute before:inset-y-0 before:left-0 before:w-0.5 before:bg-ring">
      Documents <span className="font-mono text-[11px] text-muted-foreground">12</span>
    </a>
    <a className="flex items-center justify-between px-2.5 py-2 text-[13px] font-medium text-muted-foreground transition-colors duration-150 hover:bg-secondary hover:text-foreground">
      Archive
    </a>
  </nav>
  <div className="border-t border-sidebar-border px-4 py-3 text-[10px] uppercase tracking-[0.08em] text-muted-foreground">Local · Offline</div>
</aside>
```

- Selected row: `relative bg-sidebar-accent text-sidebar-accent-foreground before:absolute before:inset-y-0 before:left-0 before:w-0.5 before:bg-ring` (2px blue bar).
- Hover-revealed row actions must also appear on `:focus-within` (`group-hover:flex group-focus-within:flex`); the row itself must stay operable without hover (keyboard/focus). On touch-less desktop this is fine, but never put the only action behind hover without focus support.
- Collapse below ~900px window width or provide a toggle.

## Item card grid (Apps screen)

```tsx
<article className="group relative flex flex-col border border-border bg-card transition-colors duration-150 hover:border-input" style={{ "--item-accent": "var(--item-orange)" } as React.CSSProperties}>
  <div className="flex items-start gap-3 p-4">
    <div className="flex h-14 w-14 shrink-0 items-center justify-center overflow-hidden rounded-[12px] border border-border bg-accent text-ring">
      <AppIcon size={28} strokeWidth={1.5} aria-hidden="true" />
    </div>
    <div className="min-w-0 flex-1">
      <h3 className="truncate text-[14px] font-semibold text-[color:var(--item-accent,var(--foreground))]">Item name</h3>
      <p className="mt-0.5 line-clamp-1 text-[12px] text-muted-foreground">Short description of the app</p>
      <div className="mt-2 flex items-center justify-between gap-2 text-[11px] text-muted-foreground">
        <span className="truncate">By Publisher</span>
        <span className="shrink-0">Available Version · <span className="font-mono text-foreground">1.0.0</span></span>
      </div>
    </div>
    <button aria-label="More actions" title="More actions" className="flex h-8 w-8 shrink-0 items-center justify-center border border-border bg-secondary text-muted-foreground transition-colors duration-150 hover:border-input hover:bg-accent hover:text-foreground">
      <MoreHorizontal size={14} strokeWidth={1.5} aria-hidden="true" />
    </button>
  </div>
  <div className="mt-auto flex items-center gap-3 border-t border-border px-4 py-2.5">
    <span className="flex shrink-0 items-center gap-1.5 text-[11px] text-muted-foreground">
      <Download size={12} strokeWidth={1.5} aria-hidden="true" /> 2.1M downloads
    </span>
    <button className="ml-auto flex h-9 flex-1 items-center justify-center border border-input bg-card px-3 text-[12px] font-semibold text-foreground transition-colors duration-150 hover:bg-accent">
      Install
    </button>
  </div>
</article>
```

- Grid: `grid grid-cols-[repeat(auto-fill,minmax(320px,1fr))] gap-4` at desktop widths (reference shows 4 columns at 1600px → `lg:grid-cols-2 xl:grid-cols-3 2xl:grid-cols-4` also fine; use `minmax(320px,1fr)` for fluid behavior).
- Installed variant: only a full-width `Open` button in the bottom strip (no downloads text), `hover:bg-accent`. Current version line uses `Current Version ·`; available-update uses `Available Version ·`.
- **Per-item accent text:** `--item-accent` is scoped on the card/article and applied only to the item title (and optional small status marker), never to buttons, borders, or backgrounds. Define accents as CSS variables in one data module/stylesheet inside the theme root (e.g. `--item-blue`, `--item-orange`, `--item-green`, `--item-red`, `--item-purple`, `--item-pink`, `--item-amber`, `--item-cyan`); ensure each is ≥4.5:1 on `bg-card` `#14161b` (all reference accents do). Fallback `var(--foreground)` when no accent is set.
- Do not use `--ring` for titles; it stays focus/active/revealed-value.

## Bordered row list (data-dense screens)

Use rows instead of cards when the screen is a dense list (keys, records, settings):

```tsx
<div className="border border-border bg-card">
  <div className="flex items-center gap-3.5 border-b border-border px-5 py-3.5 transition-colors duration-150 last:border-b-0 hover:bg-accent/20">
    <div className="flex h-11 w-11 shrink-0 items-center justify-center rounded-[10px] border border-border bg-accent text-ring">
      <KeyRound size={20} strokeWidth={1.5} aria-hidden="true" />
    </div>
    <div className="min-w-0 flex-1">
      <div className="flex min-w-0 items-baseline gap-2.5">
        <span className="truncate font-mono text-[13px] font-semibold text-foreground">RECORD_KEY</span>
        <span className="truncate text-[12px] text-muted-foreground">Short note</span>
      </div>
      <div className="mt-1 flex min-w-0 items-center gap-2 text-[12px]">
        <span className="shrink-0 text-[10px] font-medium uppercase tracking-[0.1em] text-muted-foreground">Value</span>
        <span className="truncate font-mono text-muted-foreground">••••••••</span>
      </div>
    </div>
    <button className="flex h-9 shrink-0 items-center gap-1.5 border border-input bg-card px-3 text-[12px] font-semibold text-foreground transition-colors duration-150 hover:bg-accent">
      <Eye size={14} strokeWidth={1.5} aria-hidden="true" /> Reveal
    </button>
    <button aria-label="Edit record" title="Edit record" className="flex h-9 w-9 shrink-0 items-center justify-center border border-input bg-card text-muted-foreground transition-colors duration-150 hover:bg-accent hover:text-foreground">
      <Pencil size={14} strokeWidth={1.5} aria-hidden="true" />
    </button>
    <button aria-label="Delete record" title="Delete record" className="flex h-9 w-9 shrink-0 items-center justify-center border border-input bg-card text-muted-foreground transition-colors duration-150 hover:bg-destructive/15 hover:text-destructive">
      <Trash2 size={14} strokeWidth={1.5} aria-hidden="true" />
    </button>
  </div>
</div>
```

- Revealed row: `bg-accent/40`; revealed value `text-ring`; hidden value `text-muted-foreground`.
- Inline edit/add row: `border-b border-border bg-accent/30 px-5 py-3 last:border-b-0` with `grid gap-2 md:grid-cols-[1fr_1.5fr_1fr_auto]` inputs and `h-9` Save/Add + Cancel buttons.
- Per-item accent in lists: optional 2px left bar or colored glyph using scoped `--item-accent`; never recolor whole row background.

## Buttons

Base: `inline-flex items-center justify-center gap-2 whitespace-nowrap font-medium transition-[background-color,color,border-color] duration-150 disabled:pointer-events-none disabled:opacity-50 focus-visible:outline-1 focus-visible:outline-ring focus-visible:outline-offset-1`.

| Variant | Classes |
| --- | --- |
| `primary` | `border border-input bg-primary text-primary-foreground hover:border-ring/60 hover:bg-accent` |
| `secondary` | `border border-input bg-secondary text-secondary-foreground hover:bg-accent hover:text-accent-foreground` |
| `ghost` | `border border-transparent bg-transparent text-muted-foreground hover:bg-accent hover:text-foreground` |
| `destructive` | `border border-destructive/50 bg-transparent text-destructive hover:bg-destructive/10` |

Sizes: `sm` `h-8 px-3 text-[12px]`; `md` `h-9 px-3 text-[13px]`; `icon` `h-8 w-8 p-0` (use `h-9 w-9` for 36px toolbar/row icon buttons).

## Inputs, selects, kbd

- Input: `flex h-9 w-full border border-input bg-secondary px-3 text-[13px] text-foreground placeholder:text-muted-foreground transition-[border-color,background-color] duration-150 hover:border-muted-foreground/60 focus-visible:border-ring focus-visible:outline-1 focus-visible:outline-ring focus-visible:outline-offset-0 disabled:opacity-50`. Keys/values use `font-mono text-[12px]`.
- Textarea: same border/bg/focus, `px-3 py-2 font-mono text-[12px]`.
- Select trigger: `h-9 w-full border border-input bg-secondary px-2.5 text-[12px]`, chevron `ChevronDown size={14}`, popup `border border-input bg-popover` (square).
- Kbd: `inline-flex h-5 items-center border border-border bg-secondary px-1.5 font-mono text-[10px] text-muted-foreground`.

## Dialogs, toasts, panels

- Overlay: `fixed inset-0 z-50 flex items-center justify-center`; backdrop `absolute inset-0 bg-black/70` (no blur); panel `relative z-10 w-full max-w-md border border-border bg-card p-0 text-card-foreground`; header `border-b border-border px-5 py-4`, title `text-[14px] font-semibold tracking-tight`, close `h-7 w-7` ghost; body `px-5 py-4`.
- Confirm: description in body/header, Cancel + Delete/primary right-aligned.
- Sonner: `position="bottom-right"`, toast `!rounded-none !border !border-input !bg-card !text-foreground !shadow-none`, description `!text-muted-foreground`, error `!border-destructive/60 !text-destructive`, success `!border-success/50 !text-foreground`.
- Empty/error panel: `w-full max-w-md border border-border bg-card p-6`; 56px `rounded-[12px] border border-border bg-accent text-ring` icon tile; micro label `mt-4 text-[10px] font-medium uppercase tracking-[0.1em] text-muted-foreground`; title `mt-1.5 text-[16px] font-semibold tracking-tight`; copy `mt-1.5 text-[13px] leading-relaxed text-muted-foreground`; primary action `h-9 w-full`. Error panel `border-destructive/40`, mono note `border border-border bg-secondary px-3 py-2 font-mono text-[12px]`.
- Tables: sticky `bg-secondary` header, 10px uppercase tracked headers `text-muted-foreground`, rows `border-b border-border last:border-b-0 hover:bg-secondary`, status pills `border px-1.5 py-0.5 text-[10px] uppercase` with `/40` semantic borders.

## Status bar (33px)

```tsx
<footer className="flex h-[33px] shrink-0 select-none items-center justify-between border-t border-border bg-background px-4 text-[10px] font-medium uppercase tracking-[0.1em] text-muted-foreground">
  <span className="truncate">Checked 10 min ago · Local workspace · Offline</span>
  <span className="shrink-0 pl-4">Locked</span>
</footer>
```

- Use full `text-muted-foreground` (not `/70`) — status text carries information.

## Fallback rules (Launcher)

- Missing icon/style token: use `bg-secondary` + `border-border` for inactive, `bg-accent` + `text-foreground` for active; never invent a blue fill.
- Missing component recipe: build from a bordered `bg-card` panel or `border-input` 36px control; never borrow Brand recipes/tokens or rounded pills.
- Missing font: system sans (`ui-sans-serif`) / `ui-monospace`; never load Archivo/Inter/serif here.
- Missing Tauri/Electron API: no-op guard + native window chrome; keep topbar layout (drag attribute is harmless in browser).
- Missing item accent: fall back to `text-foreground`; never default to `--ring` for titles.
- Unknown list vs grid: data-dense records → bordered rows; catalog/browse → card grid.

## Checklist

- [ ] `themes/launcher/tokens.css` copied to `src/index.css`; `.dark` on `<html>`.
- [ ] No hex in `className`; no `shadow-*`, blur, gradients; only icon tiles rounded (`rounded-[10px]`/`[12px]`).
- [ ] Topbar `h-[54px]` with drag regions on header/non-interactive nodes; window controls guarded, `aria-label` + `title`.
- [ ] Toolbar `h-[60px]`: joined tabs/search/filters; active tab underline `bg-ring`.
- [ ] Card grid and/or bordered row list as appropriate; per-item accent limited to title/marker; joined controls.
- [ ] Informative micro text uses full `text-muted-foreground`; no `/70` on labels/status/hints.
- [ ] Empty/error/loading states use bordered card panels; toasts square + `!shadow-none`.
- [ ] Status bar `h-[33px]`; contrast verified on `#0d0e11` and `#14161b` (see `meta/contrast.md`).
- [ ] `::selection` uses variables; focus ring 1px `--ring`, no glow.

---
name: artcraft-dark-ui
description: Build or restyle dense desktop UIs in the ArtCraft Launcher dark visual style — blue-black surfaces, 1px borders, zero-radius chrome, flat controls, Geist typography, 54px custom topbar, segmented tabs with blue underline, bordered row lists, and 33px status bar. Use when a user asks for an ArtCraft Launcher look, a flat dark desktop app shell, or a Tauri/React dark redesign with this exact palette and density.
---

# ArtCraft Dark UI

A standalone design-system skill extracted from EnvVault (`src/index.css` and `src/components/`). It reproduces the ArtCraft Launcher visual language in React + Tailwind CSS v4: dark blue-black surfaces, 1px borders, flat square chrome, compact rows, and a restrained blue accent.

## When to use

- A request to make a desktop app look like ArtCraft Launcher or match a reference screenshot of it.
- Restyling a Tauri / Electron / React desktop shell into a dense, flat, dark utility UI.
- Building a custom undecorated titlebar, segmented tab toolbar, bordered row list, or status bar.

Do not use for light themes, rounded/soft consumer UIs, glassmorphism, or marketing pages.

## Core rules

1. **Dark-first.** Tokens are already dark. Add `.dark` to `<html>` in `main.tsx` (`document.documentElement.classList.add("dark")`) so Tailwind dark variants behave.
2. **Borders, not shadows.** Separate surfaces with 1px borders. Never use box shadows, gradients, blur, or glassmorphism. Toasts must also force `!shadow-none`.
3. **Zero radius on chrome.** `--radius: 0rem` and `--radius-*: 0rem` in the theme. No `rounded-*` on buttons, inputs, cards, dialogs, tabs, menus, or status bars. The only allowed rounding is **icon tiles**: `rounded-[10px]` (44px row tile) or `rounded-[12px]` (56px feature tile).
4. **No hardcoded hex in component class names.** Always use semantic Tailwind utilities mapped from tokens (`bg-card`, `bg-secondary`, `bg-accent`, `border-border`, `border-input`, `text-foreground`, `text-muted-foreground`, `text-ring`, `text-destructive`, `text-success`, `text-warning`, etc.). Put raw hex only in `tokens.css`.
5. **No solid blue fills for normal actions.** Blue (`#5468FF` / `ring`) is reserved for focus outlines, active tab underlines, selected-row accent bars, icon-tile glyphs, and revealed/info values. Primary buttons use `bg-primary` (`#1E222D`) + `border-input` (`#404957`) + light text.
6. **Compact density.** Controls and toolbar buttons are 36px tall (`h-9`); micro labels are 10px uppercase with `tracking-[0.1em]`; body copy is 13px; keys/values/env names use Geist Mono.
7. **Minimal motion.** Only 150ms color/border/background transitions.
8. **Accessibility.** Icon-only buttons need `aria-label` and `title`. Keep a visible 1px blue `:focus-visible` outline with 1px offset. Never create a glow.

## Tokens

Copy `references/tokens.css` into the target app's `src/index.css` (it is the exact token + base-layer system from EnvVault, plus geometry tokens extracted from component classes). Install fonts locally:

```bash
pnpm add @fontsource/geist-sans @fontsource/geist-mono
```

The imports at the top of `references/tokens.css` load weights 400/500/600 sans and 400/500 mono. Tokens map into Tailwind v4 via `@theme inline`; no `tailwind.config` is required.

### Palette roles

| Role | Token | Hex |
| --- | --- | --- |
| Page background / status bar | `bg-background` | `#0D0E11` |
| Top bar / sidebar | `bg-sidebar` | `#111216` |
| Cards / list panel / popovers / toasts | `bg-card`, `bg-popover` | `#14161B` |
| Controls / inactive segments / inputs | `bg-secondary` | `#161920` |
| Active segments / tiles / hover / primary button | `bg-accent`, `bg-primary` | `#1E222D` |
| Container borders / dividers / panel header | `border-border` | `#2B3039` |
| Interactive control borders (buttons, inputs, selects) | `border-input` | `#404957` |
| Primary text | `text-foreground` | `#F2F3F5` |
| Secondary text | `text-muted-foreground` | `#A0A3AC` |
| Micro/dim labels | `text-muted-foreground/70` | `#6E7380` equivalent |
| Accent | `text-ring`, `bg-ring`, `outline-ring` | `#5468FF` |
| Destructive / success / warning | `text-destructive`, `text-success`, `text-warning` | `#C45A5A`, `#4FA37A`, `#D39A4A` |

## Shell geometry

| Region | Height / width | Surface |
| --- | --- | --- |
| Custom top bar | `h-[54px]` | `bg-sidebar`, `border-b border-border` |
| Sidebar | `w-[260px]` | `bg-sidebar`, `border-r border-sidebar-border` |
| Sidebar header | `h-[60px]`, `px-4` | aligns with toolbar |
| Toolbar / filter bar | `h-[60px]`, `px-8`, no bottom border | transparent on page bg |
| Main scroll area | `px-8 pb-8 pt-[30px]` | `bg-background` |
| Status bar | `h-[33px]`, `px-4` | `bg-background`, `border-t border-border` |

Overall shell: `<div className="flex h-full min-h-screen flex-col bg-background text-foreground">` with topbar, `<div className="flex min-h-0 flex-1">` containing sidebar + `<main className="flex min-w-0 flex-1 flex-col">`, then status bar.

## Component recipes

All classes below are the exact patterns used in EnvVault. Icons are `lucide-react` at 1.5 stroke width.

### Top bar (`topbar.tsx`)

```tsx
<header
  data-tauri-drag-region
  className="flex h-[54px] shrink-0 select-none items-center justify-between border-b border-border bg-sidebar pl-4"
>
  {/* Brand: blue mark + bold uppercase wordmark */}
  <div className="flex items-center gap-2.5">
    <ShieldCheck size={19} strokeWidth={1.9} className="text-ring" />
    <span className="text-[15px] font-bold uppercase tracking-[0.14em] text-foreground">AppName</span>
  </div>
  <span className="h-5 w-px bg-border" aria-hidden="true" />
  {/* Breadcrumb: project muted, slash muted/60, environment mono */}
  <span className="truncate text-muted-foreground">project</span>
  <span className="text-muted-foreground/60">/</span>
  <span className="truncate font-mono text-[12px] text-foreground">environment</span>
  <span className="text-[10px] font-medium uppercase tracking-[0.1em] text-muted-foreground/70">6 vars</span>

  {/* Right: segmented action group + window controls */}
  <div className="flex h-full items-center">
    <div className="mr-3 flex h-9 items-stretch divide-x divide-border border border-input bg-secondary">
      <button className="inline-flex items-center gap-1.5 bg-secondary px-3 text-[12px] font-medium text-foreground transition-[background-color,color] duration-150 hover:bg-accent">
        <Icon size={14} strokeWidth={1.5} />
        <span>Action</span>
      </button>
    </div>
    <div className="flex h-full items-stretch border-l border-border">
      {/* Window buttons: w-[46px], h-full, muted icon, hover:bg-accent hover:text-foreground */}
      {/* Close: hover:bg-destructive/20 hover:text-destructive */}
    </div>
  </div>
</header>
```

- Put `data-tauri-drag-region` on the header and spacer/text nodes, never on buttons.
- Guard Tauri calls with `try { return getCurrentWindow(); } catch { return null; }` so browser previews do not crash.
- Max/restore icon: inline 12px SVG of two overlapping squares.

### Sidebar (`sidebar.tsx`)

- Header: `flex h-[60px] shrink-0 items-center justify-between px-4`; label `text-[10px] font-semibold uppercase tracking-[0.12em] text-muted-foreground/70`; new-item button `h-9 w-9 border border-border bg-secondary text-foreground hover:border-input`.
- List container: `flex-1 overflow-auto px-2 pb-3`.
- Selected row/child: `relative bg-sidebar-accent text-sidebar-accent-foreground before:absolute before:inset-y-0 before:left-0 before:w-0.5 before:bg-ring`; hover `hover:bg-secondary`.
- Project row: `px-2.5 py-2 text-left text-[13px] font-medium`; environment row: `px-2.5 py-1.5 font-mono text-[12px]`; selected env text `text-foreground`, otherwise `text-muted-foreground`.
- Hover-revealed row actions: group + `hidden items-center gap-0.5 pr-1 group-hover:flex group-focus-within:flex`; icon buttons `h-7 w-7 text-muted-foreground hover:border-input hover:bg-accent hover:text-foreground`.
- Shortcut footer: `border-t border-sidebar-border px-4 py-3 text-[10px] uppercase tracking-[0.08em] text-muted-foreground/70`.

### Segmented tabs (`variable-editor.tsx`)

```tsx
<div className="flex h-9 min-w-0 items-stretch overflow-x-auto border border-border bg-secondary">
  {items.map((item) => (
    <button
      key={item.id}
      className={cn(
        "relative shrink-0 border-l border-border px-4 font-mono text-[12px] transition-colors duration-150 first:border-l-0",
        active
          ? "bg-accent text-foreground after:absolute after:inset-x-0 after:bottom-0 after:h-0.5 after:bg-ring"
          : "text-muted-foreground hover:text-foreground",
      )}
    >
      {item.name}
    </button>
  ))}
</div>
```

Toolbar right side: micro count label + `Button variant="secondary" size="sm" className="h-9 border-border bg-secondary px-3.5 text-[12px] font-medium"`.

### Bordered row list

Use rows instead of card grids for data-dense lists. Panel: `border border-border bg-card`; rows divided by `border-b border-border last:border-b-0`.

```tsx
<div className="flex items-center gap-3.5 border-b border-border px-5 py-3.5 transition-colors duration-150 last:border-b-0 hover:bg-accent/20">
  <div className="flex h-11 w-11 shrink-0 items-center justify-center rounded-[10px] border border-border bg-accent text-ring">
    <KeyRound size={20} strokeWidth={1.5} />
  </div>
  <div className="min-w-0 flex-1">
    <div className="flex min-w-0 items-baseline gap-2.5">
      <span className="truncate font-mono text-[13px] font-semibold text-foreground">KEY</span>
      <span className="truncate text-[12px] text-muted-foreground">Comment</span>
    </div>
    <div className="mt-1 flex min-w-0 items-center gap-2 text-[12px]">
      <span className="shrink-0 text-[10px] font-medium uppercase tracking-[0.1em] text-muted-foreground/70">Value</span>
      <span className="truncate font-mono text-muted-foreground">••••••••</span>
    </div>
  </div>
  <button className="flex h-9 shrink-0 items-center gap-1.5 border border-input bg-card px-3 text-[12px] font-semibold text-foreground transition-colors duration-150 hover:bg-accent">
    <Eye size={14} strokeWidth={1.5} /> Reveal
  </button>
  {/* 36px square icon buttons: h-9 w-9 border border-input bg-card text-muted-foreground hover:bg-accent hover:text-foreground */}
  {/* Destructive icon button hover:bg-destructive/15 hover:text-destructive */}
  {/* Move stepper: vertical stack of h-6 w-6 ghost buttons, disabled:opacity-30 */}
</div>
```

- Revealed row: `bg-accent/40`; revealed value: `text-ring`.
- Inline edit/add row: `border-b border-border bg-accent/30 px-5 py-3 last:border-b-0` with `grid gap-2 md:grid-cols-[1fr_1.5fr_1fr_auto]` inputs and `h-9` Save/Add + Cancel buttons.
- Feature/card tile when a single panel is needed: `h-14 w-14 rounded-[12px] border border-border bg-accent text-ring`.

### Buttons (`ui/button.tsx`)

Base: `inline-flex items-center justify-center gap-2 whitespace-nowrap font-medium transition-[background-color,color,border-color] duration-150 disabled:pointer-events-none disabled:opacity-50 focus-visible:outline-1 focus-visible:outline-ring focus-visible:outline-offset-1`.

| Variant | Classes |
| --- | --- |
| `primary` | `bg-primary text-primary-foreground border border-input hover:bg-accent hover:border-ring/60` |
| `secondary` | `bg-secondary text-secondary-foreground border border-input hover:bg-accent hover:text-accent-foreground` |
| `ghost` | `bg-transparent text-muted-foreground border border-transparent hover:bg-accent hover:text-foreground` |
| `destructive` | `bg-transparent text-destructive border border-destructive/50 hover:bg-destructive/10` |

Sizes: `sm` `h-8 px-3 text-[12px]`, `md` `h-9 px-3 text-[13px]`, `icon` `h-8 w-8 p-0`. Override to `h-9 w-9` for 36px toolbar/row icon buttons.

### Inputs, selects, kbd

- Input: `flex h-9 w-full border border-input bg-secondary px-3 text-[13px] text-foreground placeholder:text-muted-foreground/70 transition-[border-color,background-color] duration-150 hover:border-muted-foreground/60 focus-visible:border-ring focus-visible:outline-1 focus-visible:outline-ring focus-visible:outline-offset-0 disabled:opacity-50`. Use `font-mono text-[12px]` for keys/values.
- Textarea (import/export): same border/bg/focus rules, `px-3 py-2 font-mono text-[12px]`.
- Base UI select trigger: `h-9 w-full border border-input bg-secondary px-2.5 text-[12px]`, chevron `ChevronDown size={14}`, popup `border border-input bg-popover` (square).
- Kbd: `inline-flex h-5 items-center border border-border bg-secondary px-1.5 font-mono text-[10px] text-muted-foreground`.

### Dialogs and toasts

- Overlay: `fixed inset-0 z-50 flex items-center justify-center`; backdrop `absolute inset-0 bg-black/70` (no blur); panel `relative z-10 w-full max-w-md border border-border bg-card p-0 text-card-foreground`; header `border-b border-border px-5 py-4`, title `text-[14px] font-semibold tracking-tight`, close `h-7 w-7` ghost; body `px-5 py-4`.
- Confirm: description copy in dialog header/body, Cancel + Delete/primary buttons right-aligned.
- Sonner: `position="bottom-right"`, toast `!rounded-none !border !border-input !bg-card !text-foreground !shadow-none`, description `!text-muted-foreground`, error `!border-destructive/60 !text-destructive`, success `!border-success/50 !text-foreground`.
- Tables inside dialogs: sticky `bg-secondary` header, 10px uppercase tracked headers, rows `border-b border-border last:border-b-0 hover:bg-secondary`, status pills `border px-1.5 py-0.5 text-[10px] uppercase` colored with success/warning/destructive at `/40` borders.

### Empty / error / lock panels

- Panel: `w-full max-w-md border border-border bg-card p-6 text-card-foreground`.
- Rounded 56px icon tile (`h-14 w-14 rounded-[12px] border border-border bg-accent text-ring`).
- Micro label `mt-4 text-[10px] font-medium uppercase tracking-[0.1em] text-muted-foreground/70`, title `mt-1.5 text-[16px] font-semibold tracking-tight`, copy `mt-1.5 text-[13px] leading-relaxed text-muted-foreground`.
- Primary action full width, `h-9 w-full`.
- Error panel border `border-destructive/40`, mono note `border border-border bg-secondary px-3 py-2 font-mono text-[12px]`.

### Status bar

```tsx
<footer className="flex h-[33px] shrink-0 select-none items-center justify-between border-t border-border bg-background px-4 text-[10px] font-medium uppercase tracking-[0.1em] text-muted-foreground/70">
  <span className="truncate">Local vault · Encrypted at rest · Offline</span>
  <span className="shrink-0 pl-4">Auto-lock off</span>
</footer>
```

## Implementation checklist

- [ ] `references/tokens.css` copied to `src/index.css`; `.dark` set on `<html>`.
- [ ] No hex values inside `className` strings; semantic tokens only.
- [ ] No `shadow-*`, `blur`, gradients, or `rounded-*` on chrome (only icon tiles use `rounded-[10px]` / `rounded-[12px]`).
- [ ] Topbar `h-[54px]` with drag regions preserved on header + non-interactive nodes; window controls guarded.
- [ ] Toolbar `h-[60px]` segmented tabs with 2px blue underline; active item `bg-accent`.
- [ ] Main lists use bordered rows (no card grids) with right-aligned bordered actions and 36px control height.
- [ ] Status bar `h-[33px]` with uppercase micro text.
- [ ] Icon-only buttons have `aria-label` and `title`; focus ring visible and square.
- [ ] Verify with typecheck/build and check rendered contrast of muted text on `#0D0E11` and `#14161B`.

# Brand — components

Recipes extracted from getartcraft.com. Tailwind v4 + `themes/brand/tokens.css`. Neutral example content. Icons: Lucide, 24 viewBox, stroke-width 2; 16px in buttons/links, 20px in feature tiles.

## Conventions

- **Square:** never add `rounded-*` except decorative circles in marketing extras (not in chrome).
- **Weights:** `.font-display` carries weight 620 / width 118% (unlayered rule wins over weight utilities). Do not add `font-medium`/`font-bold` to display headings; control size and tracking only. Use `font-normal` to reset the serif accent span.
- **Colors:** semantic only (`bg-bg`, `text-ink`, `border-line`, …); no hex in markup.
- **Sizes:** hero CTA `h-12 px-6`; compact control `h-9`; nav cell `w-12`; mobile touch minimum 44px.
- **Label scales:** CTA 11px bold mono uppercase `tracking-[0.12em]`; HUD 11px medium mono uppercase `tracking-[0.15em]`; chips 10px mono uppercase `tracking-[0.1em]`.
- **Contrast:** `text-faint` is **decorative-only** (2.72:1 light / 3.29:1 dark). Informative labels, hints, headings, contacts and footers use `text-muted` (5.08:1 / 6.44:1) or stronger. See `meta/contrast.md`.

## HUD label / eyebrow

```html
<p class="hud-label text-muted">
  <span class="text-faint" aria-hidden="true">01</span>
  <span aria-hidden="true" class="mx-2 text-faint">/</span>
  Section title
</p>
<p class="hud-label hidden text-muted sm:block">Right-side hint</p>
```

- `.hud-label` = Geist Mono 11px, weight 500, uppercase, `0.15em` tracking. Mobile group headings use 10px weight 600 `tracking-[0.25em]`.
- The index number and slash are decorative (`text-faint`, `aria-hidden`); the title and hint are informative (`text-muted`).

## Buttons

Base: `inline-flex w-fit items-center justify-center gap-2 whitespace-nowrap rounded-none font-mono text-[11px] font-bold uppercase tracking-[0.12em]`.

| Variant | Classes |
| --- | --- |
| Primary (hero/CTA) | `h-12 px-6 bg-invert-bg text-invert-fg transition-opacity duration-150 hover:opacity-80` |
| Primary (compact) | `px-4 py-2 bg-invert-bg text-invert-fg transition-opacity duration-150 hover:opacity-80` |
| Secondary | `h-12 px-6 border border-line-strong bg-bg text-ink transition-colors duration-150 hover:border-transparent` |
| Secondary (compact) | `px-4 py-2 border border-line-strong bg-bg text-ink transition-colors duration-150 hover:border-transparent` |
| Inverted hover (light controls) | `h-9 px-3 bg-bg text-muted transition-colors duration-150 hover:bg-invert-bg hover:text-invert-fg` |
| Nav CTA in top bar | `h-full border-l border-line px-5 py-2 bg-invert-bg text-invert-fg transition-opacity duration-150 hover:opacity-80` |
| Icon-only square | `flex h-9 w-9 items-center justify-center border border-line-strong bg-bg text-ink transition-colors duration-150 hover:bg-invert-bg hover:text-invert-fg` (nav/bar cells: `w-12` full height, `border-l border-line`, `.invert-block`) |
| Destructive (derived) | `h-9 px-3 border border-danger/60 bg-bg text-danger transition-colors duration-150 hover:bg-danger hover:text-white` |

- Add `disabled:pointer-events-none disabled:opacity-50`; global `:focus-visible` gives 2px `--accent-ink` outline, 2px offset.
- Icons inside buttons `h-4 w-4` with `aria-hidden="true"`.
- Mobile: full-width stacked CTAs (`max-sm:*:w-full` / `h-12 w-full`), 12px gap (`gap-3`).
- Never use solid blue buttons; blue is accent/focus/emphasis only.

## Links

```html
<!-- Inline body link -->
<a class="text-ink underline decoration-line-strong underline-offset-4 transition-colors duration-150 hover:decoration-current" href="#">Read the changelog</a>

<!-- Muted nav/footer link -->
<a class="text-muted transition-colors duration-150 hover:text-ink" href="#">Overview</a>

<!-- Accent text link -->
<a class="text-accent-ink underline decoration-line-strong underline-offset-2 hover:decoration-current" href="#">Learn more</a>
```

- External links: `target="_blank" rel="noopener noreferrer"`.
- Touch: `active:text-ink` feedback; standalone links get a 44px target (inline prose links exempt).

## Nav item / invert block

```html
<a href="/products" class="group flex h-full items-center px-2.5">
  <span class="hud-label flex items-center gap-1.5 px-1.5 py-0.5 text-muted transition-colors duration-150 group-hover:bg-invert-bg group-hover:text-invert-fg">Products</span>
</a>
```

- Active/current: inner span `bg-invert-bg text-invert-fg` (no hover classes).
- `.invert-block` handles hover and `[data-active="true"]` inversion with 120ms linear transition (theme/social icon cells).
- Dropdown menu: `absolute top-full left-0 z-50 mt-1 w-full min-w-[280px] border border-line bg-bg-raised p-1 text-left shadow-lg`; header `border-b border-line px-3 py-2` with `hud-label text-muted`; items `flex items-center justify-between gap-3 p-2.5 text-sm font-medium text-ink transition-colors duration-150 hover:bg-bg-sunken`; selected `bg-ink/5`.

## Section frame + sticky eyebrow

Product/app-safe version (no corner ticks, no reveal attributes):

```html
<section id="features" class="relative">
  <span aria-hidden="true" class="absolute inset-x-0 top-0 h-px bg-line"></span>
  <div class="relative mx-auto max-w-[1280px] border-x border-line">
    <div class="sticky top-12 z-30 border-y border-line bg-bg/60 backdrop-blur-md">
      <div class="flex items-center justify-between gap-4 px-6 py-3 md:px-10">
        <p class="hud-label text-muted">
          <span class="text-faint" aria-hidden="true">02</span>
          <span aria-hidden="true" class="mx-2 text-faint">/</span>
          Features
        </p>
        <p class="hud-label hidden text-muted sm:block">Shared by every tool</p>
      </div>
    </div>
    <div class="px-6 py-14 md:px-10 md:py-20">
      <!-- content -->
    </div>
  </div>
</section>
```

- Frame is `border-x border-line`, not a boxed card; page stays `bg-bg`.
- Eyebrow sticks at `top-12` under the 48px nav; use `top-0` if nav is not sticky.
- Hero and closing CTA omit the eyebrow. Closing CTA: `flex flex-col items-center px-6 py-20 text-center md:py-28`.
- Crosshair ticks and draw-in motion are marketing extras: `extras/marketing-flourishes.md`.

## Section headings & copy

```html
<h2 class="max-w-3xl font-display text-4xl leading-[1.02] tracking-[-0.035em] text-ink-strong sm:text-5xl md:text-6xl">
  Three tools. One <span class="font-serif font-normal italic">workspace</span>.
</h2>
<p class="mt-5 max-w-xl text-lg leading-relaxed text-muted">
  Supporting lead paragraph that explains the section in one or two sentences.
</p>
```

- Editorial serif accent: `<span class="font-serif font-normal italic">…</span>` — Instrument Serif 400 italic; one short phrase per heading; optional in app screens.
- Closing CTA heading: `mt-6 max-w-4xl text-balance font-display text-5xl leading-[0.98] tracking-[-0.04em] text-ink-strong sm:text-6xl md:text-7xl`.
- Emphasized phrase color: `text-(--app-ink,var(--accent-ink))`.
- Card titles: `font-display text-2xl tracking-[-0.02em] text-ink-strong` (feature) or `text-3xl tracking-[-0.03em]` (product name inside `leading-none` h3).
- Body copy: `text-muted leading-relaxed`; small `text-sm`.

## Hairline grid

```html
<div class="grid gap-px border-t border-line bg-line md:grid-cols-3">
  <div class="bg-bg p-6 md:p-8">...</div>
  <div class="bg-bg p-6 md:p-8">...</div>
  <div class="bg-bg p-6 md:p-8">...</div>
</div>
```

- Container carries `bg-line`; 1px gaps show the hairline. Cells `bg-bg` (or `bg-bg-sunken` for media wells).
- Product grid: `grid gap-px bg-line sm:grid-cols-2 xl:grid-cols-4`.
- Footer grid: `grid gap-px bg-line md:grid-cols-4 lg:grid-cols-[2fr_1fr_1fr_1fr_1fr]`.
- In padded sections add `border border-line`; use `border-t border-line` at the top when it meets a section rule.

## Feature card

```html
<li class="flex flex-col bg-bg p-6 md:p-8">
  <div class="flex items-center justify-between gap-4">
    <span class="flex h-10 w-10 items-center justify-center border border-line text-accent-ink">
      <HardDrive class="h-5 w-5" aria-hidden="true" />
    </span>
    <p class="hud-label text-faint" aria-hidden="true">04</p>
  </div>
  <h3 class="mt-6 font-display text-2xl tracking-[-0.02em] text-ink-strong">Your files, your machine</h3>
  <p class="mt-2 leading-relaxed text-muted">Everything runs locally; no round-trips between you and your work.</p>
</li>
```

- Icon tile is a 40px square with 1px border, no fill, `text-accent-ink` (or `text-ink` if no accent).
- Number is decorative (`text-faint`).
- Static card; no hover required.

## Product / media card

```html
<a class="group relative flex h-full flex-col bg-bg product-slot" href="/products/alpha">
  <span aria-hidden="true" class="absolute inset-x-0 top-0 z-10 h-0.5 origin-left scale-x-0 bg-(--app) transition-transform duration-300 group-hover:scale-x-100"></span>
  <div class="flex items-center justify-between gap-4 border-b border-line px-6 py-3">
    <span class="hud-label bg-(--app) px-2 py-1 font-bold text-black">01</span>
    <p class="hud-label truncate text-muted">Media editor</p>
  </div>
  <div class="relative aspect-[16/10] overflow-hidden border-b border-line bg-bg-sunken">
    <img src="/preview.webp" alt="Preview of Alpha showing its editor canvas"
      loading="lazy" decoding="async"
      class="h-full w-full object-cover transition-transform duration-500 ease-out group-hover:scale-[1.03]" />
  </div>
  <div class="flex flex-1 flex-col px-6 pb-6 md:px-8 md:pb-8">
    <img src="/icon.webp" alt="" width="256" height="256"
      class="relative -mt-9 h-18 w-18 shrink-0 drop-shadow-[0_6px_14px_rgba(0,0,0,0.28)] transition-transform duration-300 ease-out group-hover:-translate-y-1 sm:h-20 sm:w-20" />
    <h3 class="mt-4 leading-none">
      <span class="font-display text-3xl tracking-[-0.03em] text-ink-strong">
        Alpha<span class="text-(--app-ink,var(--accent-ink))">Shop</span>
      </span>
    </h3>
    <p class="mt-3 leading-relaxed text-muted">Short description of what the product does.</p>
    <div class="mt-6 flex flex-wrap gap-1.5">
      <div class="flex w-fit items-center gap-1 rounded-none border border-line bg-bg-sunken px-1.5 py-px font-mono text-[10px] font-medium uppercase tracking-[0.1em] text-(--app-ink)">Beta</div>
      <div class="flex w-fit items-center gap-1 rounded-none border border-line bg-bg-sunken px-1.5 py-px font-mono text-[10px] font-medium uppercase tracking-[0.1em] text-muted">macOS</div>
    </div>
    <span class="hud-label mt-auto flex items-center gap-1.5 pt-6 text-muted group-hover:text-ink">
      Explore Alpha
      <ArrowUpRight class="h-3.5 w-3.5 transition-transform duration-300 group-hover:translate-x-0.5 group-hover:-translate-y-0.5" aria-hidden="true" />
    </span>
  </div>
</a>
```

- Accent scope: `.product-slot { --app: #2f7bf5; --app-ink: #1a5bc4; }`; dark override `[data-theme="dark"] .product-slot, @media (prefers-color-scheme: dark) { ... }` — put the dark value in the theme's `tokens.css` or a scoped `<style>`, not inline. Sample triples: blue `#2f7bf5`/`#1a5bc4`/`#7fb0ff`, coral `#e8573f`/`#b83a24`/`#ff8a70`, violet `#8b5cf6`/`#6a3fd6`/`#b69cff`, amber `#f2a516`/`#8a5800`/`#ffc14d`, red `#e8204f`/`#b70228`/`#f23a62`, magenta `#e0368f`/`#b0206c`/`#ff7ab8`, yellow-green `#dac604`/`#706500`/`#e8d84a`, green `#02da96`/`#017a54`/`#3fe6ae`, cyan `#14a3c7`/`#09596d`/`#4cc7e6`.
- **In app chrome** (resolved decision): scope `--app`/`--app-ink` to a product root wrapper and allow only 2px active bars/underlines, selected icon glyphs, chips/status markers, and tiny solid markers with black text. Never surfaces, primary buttons, focus rings, or danger states.
- Icon well: 72px (`h-18 w-18`) mobile, 80px at `sm`, overlapping media border with `-mt-9`; only decorative shadow on the card is the icon drop-shadow.
- Top accent bar and image zoom are hover-only enhancements (`@media (hover:hover)` via Tailwind); number chip, arrow and whole card stay clickable on touch.
- Media `aspect-[16/10]`, `object-cover`; meaningful `alt` on screenshots, `alt=""` on decorative icon.
- Chips: 10px mono uppercase `px-1.5 py-px border border-line bg-bg-sunken`; accent chips `text-(--app-ink)`, platform chips `text-muted`.

## Chips, indices, badges

```html
<span class="inline-flex w-fit items-center gap-1 rounded-none border border-line bg-bg-sunken px-1.5 py-px font-mono text-[10px] font-medium uppercase tracking-[0.1em] text-muted">Open source</span>
<span class="hud-label bg-(--app) px-2 py-1 font-bold text-black">07</span>
```

- Numbered badge text is black on the product fill in both themes; never white on mid-bright fills.
- Banner card: `flex flex-col gap-8 bg-bg p-6 md:p-8 xl:col-span-3 xl:flex-row xl:items-end xl:justify-between`, HUD kicker, `mt-4 font-display text-3xl leading-[1.05] tracking-[-0.03em] text-ink-strong`, muted copy, compact inverted button `mt-auto shrink-0 self-start xl:mt-0 xl:self-auto`.

## Footer

Markup in `themes/brand/web.md`. Essentials:
- Outer `border-t border-line`, inner `mx-auto max-w-[1280px] border-x border-line`, hairline grid `grid gap-px bg-line md:grid-cols-4 lg:grid-cols-[2fr_1fr_1fr_1fr_1fr]`.
- Brand cell `bg-bg p-6 md:col-span-4 md:p-10 lg:col-span-1`; logo `h-8`; copy `mt-4 max-w-xs leading-relaxed text-muted`; email `hud-label mt-6 inline-block text-muted hover:text-ink`.
- Nav cells `bg-bg p-6 md:p-8`; heading `hud-label text-muted`; list `mt-4 flex flex-col gap-2.5`; links `text-muted hover:text-ink`.
- Bottom strip optional: `border-t border-line px-6 py-4 md:px-10` with `hud-label text-muted` legal/status text.

## Overlays, menus, dialogs (derived from site menu + tokens)

- Floating menu: `border border-line bg-bg-raised p-1 shadow-lg` (site exact); submenu/tooltip `border border-line-strong bg-bg-raised` + `shadow-[0_4px_16px_rgba(0,0,0,0.3)]`; large panel `shadow-[0_8px_32px_rgba(0,0,0,0.35)]`.
- Menu item: `flex items-center justify-between gap-3 p-2.5 text-left text-sm font-medium text-ink transition-colors duration-150 hover:bg-bg-sunken`; selected `bg-ink/5`.
- Modal overlay `bg-black/70` (no blur); panel `border border-line bg-bg-raised p-6`; header `border-b border-line pb-4`, title `font-display text-2xl tracking-[-0.02em] text-ink-strong`; close `h-9 w-9 border border-line` or icon button with `aria-label`.
- Toasts: square `border border-line-strong bg-bg-raised px-4 py-3 text-ink`; error `border-danger/60`; neutral accent icon. No rounded corners.
- Closing CTA: `border-t border-line` on frame, `hud-label text-muted` kicker, 7xl display heading with serif/accent phrase, `max-w-xl text-lg text-muted`, inverted button (full width on mobile).

## Forms (derived — not on home; no placeholder-only labels)

```html
<label class="block">
  <span class="hud-label text-muted">Email address</span>
  <input type="email" class="mt-2 h-12 w-full rounded-none border border-line-strong bg-bg px-3 text-base text-ink placeholder:text-muted transition-colors duration-150 focus:border-accent-ink focus:outline-none focus-visible:outline-2 focus-visible:outline-accent-ink focus-visible:outline-offset-0 md:h-9 md:text-[13px]" />
</label>
```

- Desktop inputs `h-9 text-[13px]`; mobile `h-12 text-base` (16px prevents iOS zoom).
- Select/textarea share border/bg/focus; `textarea py-2`; use `font-mono text-xs` for keys/values/IDs.
- Checkbox/radio: keep native semantics; style `accent-color: var(--accent)`; a custom square checkbox uses `h-4 w-4 rounded-none border border-line-strong bg-bg` with a clear checked state (`data-[state=checked]:bg-invert-bg data-[state=checked]:text-invert-fg`).
- Error: `border-danger` on field, `text-sm text-danger` below; helper `text-sm text-muted`.

## Motion (product-safe)

- Color/border/background feedback: 150ms cubic-bezier(.4,0,.2,1).
- Invert controls: 120ms linear (`.invert-block`).
- Card hover: lift `-translate-y-1` 300ms ease-out, image `scale-[1.03]` 500ms ease-out, arrow `translate(0.5,0.5)` 300ms; gate transforms for touch (`@media (hover:hover)`).
- Theme swap: 400ms registered color transition while `html.theme-anim` is set.
- Scroll reveals, GSAP choreography, marquee, intro animations: marketing only → `extras/marketing-flourishes.md`.
- Never animate `border-radius`, box-shadow, or layout properties.

## Do / don't

| Do | Don't |
| --- | --- |
| Use `bg-invert-bg text-invert-fg` for primary actions | Use blue-filled buttons or rounded pills |
| Separate areas with `border-line` / `gap-px bg-line` | Add drop shadows or glass cards (except overlays) |
| Use `.font-display` (620/118%) + tight negative tracking | Use bold (700+) Archivo or wide tracking on headings |
| Keep `.hud-label` small, uppercase, secondary | Set paragraphs in mono uppercase |
| Gate hover lifts / actions for touch | Hide required actions behind hover |
| Use Instrument Serif italic as one accent phrase | Mix serif into body copy or repeat accents |
| Use `text-muted` for informative micro text | Use `text-faint` for labels/instructions (2.72:1) |
| Keep product accents on chips/bars/links | Repaint whole sections in a product hue |

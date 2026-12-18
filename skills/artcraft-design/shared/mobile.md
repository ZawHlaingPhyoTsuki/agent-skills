# Mobile & responsive rules

Applies to Brand web/mobile/PWA surfaces (Launcher is desktop-only). Tokens stay identical to `themes/brand/tokens.css`.

## Breakpoints

| Range | Layout |
| --- | --- |
| `< 40rem` (640px) | Single column; hero/form CTAs full width (`max-sm:*:w-full`). Nav collapses to 48px brand cell + theme/menu cells. Section padding `px-6 py-14`. Footer stacked. Eyebrow right hint hidden. |
| `40–47.9rem` | 2-col grids; hero buttons wrap; eyebrow hint visible. |
| `48–63.9rem` | Footer 4-col; 3-col feature grid; right nav cluster shows at `md`; desktop nav still hidden until `lg`. |
| `64–79.9rem` | Full horizontal nav; mobile menu hides at `lg`. |
| `>= 80rem` (1280px) | 4-col product grid at `xl`; 1280px framed shell. |

- Keep Tailwind defaults (`sm 40rem`, `md 48rem`, `lg 64rem`, `xl 80rem`, `2xl 96rem`); don't add component-specific breakpoints.
- Below `sm`, turn row button groups into columns with full-width children (`flex w-full flex-col gap-3 max-sm:*:w-full sm:flex-row`).
- Nav switches at `lg` (1024px), not `md`.

## Touch targets

- Minimum 44×44 CSS px; use 48px (`w-12`) for icon cells matching the 48px nav bar.
- Menu links and bottom rows on the site are ~40px; **raise them to `min-h-11`/`h-11` (44px) or `h-12`** in your build.
- Primary mobile CTAs `h-12` full width; compact `h-9` only in dense toolbars; primary actions `h-11`/`h-12`.
- Keep ≥8px between adjacent targets; make the whole row the link, not a tiny label inside it.
- Do not disable pinch zoom; inputs use ≥16px font to prevent iOS focus zoom.

## Viewport, safe areas, height

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
```

```css
.mobile-safe-top { padding-top: env(safe-area-inset-top); }
.mobile-safe-bottom { padding-bottom: env(safe-area-inset-bottom); }
.mobile-bottom-bar { padding-bottom: max(0.75rem, env(safe-area-inset-bottom)); }
.hero-min-h { min-height: calc(100svh - 3rem); }
.sheet-max-h { max-height: calc(100svh - 3rem); }
```

- Use `100svh` for hero/min-height so browser chrome doesn't clip content; use `100dvh` only for sheets that resize with the toolbar.
- Apply `env(safe-area-inset-*)` to fixed/sticky bars, bottom sheets and full-bleed edges (avoid double-applying inside already inset elements).
- Body uses `overflow-x: clip`; avoid `100vw` widths.

## Mobile navigation

- 48px sticky top bar with brand cell, theme toggle cell (`w-12`), menu cell (`w-12`, `aria-expanded`, `aria-controls="mobile-nav"`).
- Panel sits below the bar: `max-h-[calc(100svh-3rem)] overflow-y-auto border-t border-line bg-bg lg:hidden`, internal scroll.
- Links `min-h-12` with `active:` feedback; group labels `hud-label text-[10px] font-semibold tracking-[0.25em] text-muted` (use `text-muted`, not `text-faint`, because the label carries information); children indented `pl-8`.
- Footer of panel: full-width `h-11` inverted primary action + pricing row `h-11`; close on navigation, restore focus to toggle.
- **No persistent bottom action bar by default.** Keep top-right cells + full-width in-content CTAs. Exception: task-focused flows (forms, editors, checkout-like flows) where the primary action would otherwise be off-screen may add a bottom action bar: 56–64px tall, `bg-bg/95 backdrop-blur-sm border-t border-line`, safe-area padding, hidden while the keyboard is open (`visualViewport`/focus state). This is functional, not part of the default shell.

## No hover-only actions

| Hover-only on desktop | Touch requirement |
| --- | --- |
| Nav pill inverts | `active:` feedback (`active:bg-invert-bg active:text-invert-fg` / `active:text-ink`) |
| Card lift/image zoom/top accent bar/arrow shift | Gate transforms with `@media (hover:hover)`; keep arrow/labels always visible; add `active:bg-bg-raised` feedback; never hide required info/actions behind hover |
| Hover-revealed row actions | Show actions inline or behind a visible ≥44px overflow button; never require hover/long-press |
| Link hover underline/color | Links always underlined or distinct; `active:` state |
| Hover tooltips | Tap/focus accessible popover or always-visible helper |

- Provide `:focus-visible` states equal to hover for keyboards on hybrid devices.
- The site disables `-webkit-tap-highlight-color`; always add explicit `active:` feedback instead.

## Typography & content

- Hero H1 `text-3xl` (30px) `leading-[1.05] tracking-[-0.03em]`; section H2 `text-4xl` below `sm`; closing H2 `text-5xl` below `sm`. Keep body ≥16px, lead 18px; `hud-label` 11px (10px chips) used sparingly.
- Keep copy measures tight (`max-w-md`/`max-w-xl`) inside `px-6`; long emails/IDs `break-words`; code horizontally scrolls.
- Tables below `md`: stacked hairline rows (key `hud-label text-muted`, value below) or horizontally scrollable wrapper with sticky first column; never text <12px.
- Informative labels must use `text-muted`/`text-ink`; `text-faint` is decorative-only (see `meta/contrast.md`).

## Forms

- Full-width inputs, `h-12` (48px) on mobile, `text-base` (16px); labels `hud-label text-muted` above field; helpers `text-sm text-muted`; errors `text-sm text-danger` + `border-danger`.
- Primary submit `h-12 w-full` inverted; secondary `h-12 w-full` outline/text link; 12px gap between stacked actions.
- Use `inputmode`, `autocomplete`, `enterkeyhint`; native pickers are fine.
- Modals become bottom sheets: `fixed inset-x-0 bottom-0 max-h-[85dvh] overflow-y-auto border-t border-line-strong bg-bg-raised p-6 pb-[max(1.5rem,env(safe-area-inset-bottom))]`; backdrop `bg-black/70` no blur; close button 48px.

## Motion & sticky elements

- Sticky 48px nav + sticky `top-12` eyebrow can consume ~96px on phones; consider making the eyebrow static below `md` (derived recommendation; site keeps sticky).
- Hero `py-36` on mobile; on short landscape screens reduce to `py-24` so buttons stay reachable.
- Disable long scroll-reveal delays for above-fold mobile content; honor `prefers-reduced-motion`; avoid stacked backdrop blur over animated content on low-end devices.
- Marketing-only motion (snow, ruler, GSAP choreography) is excluded from product surfaces; see `extras/marketing-flourishes.md` if building the actual marketing page.

## Mobile QA checklist

- [ ] 320 / 375 / 390 / 768 / 1024 / 1280px widths with no horizontal scroll.
- [ ] Every interactive target ≥44×44px (menu links, footer links, icon buttons, linked chips).
- [ ] Safe-area padding on fixed/sticky top and bottom elements in standalone/landscape.
- [ ] Menu opens/closes, scrolls internally, closes on navigation, returns focus, updates `aria-expanded`.
- [ ] No feature/action requires hover; all `active:` feedback present; links distinct.
- [ ] Hero uses `svh`; inputs ≥16px on iOS.
- [ ] Theme toggle works/persists; marketing page defaults to `data-theme="light"`, app shell follows system unless chosen.
- [ ] Reduced-motion disables reveals/transforms.

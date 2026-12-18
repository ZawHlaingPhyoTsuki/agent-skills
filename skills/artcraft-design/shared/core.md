# Shared core rules

Rules that apply to **both** ArtCraft themes. A theme may add constraints (e.g. Launcher forbids shadows) but cannot relax these.

## Theme isolation contract

- Import exactly one theme token file: `themes/brand/tokens.css` **or** `themes/launcher/tokens.css`. Never both in the same root.
- Theme token names are intentionally different (`--bg/--ink/--line` vs `--background/--foreground/--card/--border`). Do not create compatibility aliases between them.
- If one app must show both (e.g. marketing site embedding a Launcher preview), isolate each in its own route-level wrapper, iframe, or shadow root, and document the seam.
- Raw hex/rgb values are allowed only in the theme's `tokens.css`; component classes use semantic utilities only.

## Square chrome

- Everything is square: buttons, inputs, selects, textareas, cards, panels, tabs, segmented controls, menus, dialogs, toasts, status bars, window bars.
- Theme exception: Launcher may round **only** square icon tiles — `rounded-[10px]` for 44px row tiles and `rounded-[12px]` for 56px feature tiles. Brand has no radius exceptions in chrome (decorative marketing circles live in `extras/marketing-flourishes.md`).
- No pill buttons, rounded cards, or rounded inputs in either theme.

## Hairlines build structure

- 1px borders separate surfaces; dividers are 1px `border-*` utilities. Brand uses alpha hairlines (`--line`, `--line-strong`); Launcher uses solid tokens (`--border`, `--input`).
- Prefer hairline grids (`grid gap-px bg-line` / launcher equivalent `gap-px bg-border` or row borders) over shadowed cards.
- Brand: shadows allowed only on floating overlays/menus/popovers and product icon art. Launcher: **no** shadows, gradients, blur, or glassmorphism anywhere (toasts must force `!shadow-none`); dialogs use a flat overlay.

## Semantic tokens only

- Use semantic names: Brand `bg-bg`, `bg-bg-raised`, `bg-bg-sunken`, `text-ink`, `text-ink-strong`, `text-muted`, `text-faint`, `border-line`, `border-line-strong`, `bg-invert-bg`, `text-invert-fg`, `bg-accent`, `text-accent-ink`, `text-danger`.
- Launcher: `bg-background`, `bg-sidebar`, `bg-card`, `bg-popover`, `bg-secondary`, `bg-accent`, `bg-primary`, `border-border`, `border-input`, `text-foreground`, `text-muted-foreground`, `text-ring`, `text-destructive`, `text-success`, `text-warning`.
- No hardcoded hex in `className` or inline styles. `::selection` and `:focus-visible` use CSS variables, not literals.
- Accent roles are constrained per theme:
  - Brand: blue is for focus rings, inline links/accents, and scoped product markers; primary actions invert (`bg-invert-bg text-invert-fg`), never solid blue.
  - Launcher: blue `--ring` is reserved for focus outlines, active underlines, selected-row bars, revealed values, and icon glyphs; primary buttons use `bg-primary` + `border-input`, never solid blue.

## Typography discipline

- Each theme bundles its own fonts locally (@fontsource):
  - Brand: Archivo (display, 620 weight / 118% width), Inter (body), Geist Mono (HUD/buttons), Instrument Serif (optional editorial phrase).
  - Launcher: Geist Sans (body/headings), Geist Mono (keys/values/ids).
- Micro-labels are uppercase mono with tracking; never set paragraphs in mono uppercase.
- Respect text contrast rules in `meta/contrast.md`: decorative tokens (`--faint`) never carry required information; Launcher micro text uses full `--muted-foreground`.

## Accessibility

- Visible `:focus-visible` ring:
  - Brand: `outline: 2px solid var(--accent-ink); outline-offset: 2px;` (global).
  - Launcher: `outline: 1px solid var(--ring); outline-offset: 1px;` (global; never add glow).
- Icon-only buttons require `aria-label` (Launcher also `title`). Decorative icons `aria-hidden="true"`.
- Use real buttons/links; preserve keyboard order; toggles expose `aria-expanded` / `aria-controls` / `aria-current`.
- Never rely on hover alone for essential actions or meaning; provide focus and active states.
- Minimum contrast 4.5:1 for normal text carrying information (see `meta/contrast.md`). Larger text may follow WCAG large-text 3:1 but keep 4.5:1 where possible.
- Single theme choice must be explicit; theme toggles need accessible labels and must update the theme state.

## Reduced motion

- Honor `@media (prefers-reduced-motion: reduce)` in every project: transitions/animations reduced to `0.01ms`, iteration count 1, smooth scrolling disabled.
- Brand: scroll reveals/choreography run only under `prefers-reduced-motion: no-preference`. Product surfaces use at most restrained 150–300ms color/transform feedback.
- Launcher: only ~150ms color/border/background transitions; no reveal, parallax, marquee, or blur motion.

## Tailwind CSS v4 requirement

- Both `tokens.css` files target **Tailwind CSS v4** (`@import "tailwindcss";` + `@theme inline`). No `tailwind.config.js` is needed.
- Keep theme variables in `:root` and map them into Tailwind via `@theme inline`; component markup uses the generated utilities.
- If a project cannot use Tailwind v4, use the theme's CSS custom properties directly with plain CSS that mirrors the documented recipes; do not fork token values into a second raw palette.

## Fallback rules

- **Missing component recipe:** compose from the theme's nearest semantic surface/border pair + standard control height + focus ring. Do not borrow a component from the other theme.
- **Missing font package:** fall back to the theme's declared system stack (`system-ui` / `ui-monospace` / `Georgia` for Brand serif) and log it in the project; never substitute the other theme's font family.
- **Runtime window APIs (Tauri/Electron):** guard imports/calls and fall back to native window chrome or a no-op so browser previews do not crash.
- **Unknown/unmapped visual need:** prefer adding a documented token in that theme's `tokens.css` + decisions entry over introducing an inline hex.

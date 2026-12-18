# Marketing flourishes (Brand only — excluded from product apps)

Exact values from getartcraft.com HTML/CSS/JS. Resolved decision: these are **marketing-only**. Product apps may use the static logo, hairline frames, `.hud-label` numbering, and optional ticks on landing/empty/onboarding surfaces only; no snow, ruler, `--scanline`, delayed intro, or choreographed reveals in app chrome.

## Hero wordmark

- Container: `container-type: inline-size`; archivo wordmark letters in spans, `font-weight: 750; font-stretch: 125%; font-size: 17.8cqw; line-height: 1;`.
- Decorative layers on the live site: layered `text-shadow`, radial mask, backdrop blur over letters, falling snow overlay, ruler ticks, and letter-by-letter drop-in intro stored as "played once".
- Hidden/disabled under `prefers-reduced-motion: reduce` (snow is not rendered; intro is skipped).

## Crosshair ticks

Add to the unlayered CSS (not in brand tokens):

```css
.tick { pointer-events: none; position: absolute; width: 11px; height: 11px; }
.tick::before, .tick::after { content: ""; position: absolute; background: var(--line-strong); }
.tick::before { width: 1px; top: 0; bottom: 0; left: 5px; }
.tick::after { height: 1px; top: 5px; left: 0; right: 0; }
.tick-half::before { top: 5px; }
```

Placement: `-top-[5px] -left-[6px]` and `-top-[5px] -right-[5px]` on the 1280px frame, `z-[31]`, `aria-hidden="true"`. Hide on mobile if clutter.

## GSAP reveal & choreography

- Reveal elements: `data-reveal="true"`. Initial state `{ autoAlpha: 0, y: 28, filter: "blur(8px)" }` → `{ autoAlpha: 1, y: 0, filter: "blur(0px)", duration: 0.9, ease: "power3.out" }`, `clearProps: "all"`. ScrollTrigger start: top 85% viewport (groups 88%), once.
- Groups (`data-reveal-group`): stagger by x-position up to ~0.18s delay proportional to x; hero items stagger `0.08s`.
- Section choreography (`data-choreo`): rule `[data-draw-rule]` `scaleX 0→1`, `0.7s power2.out`; `[data-draw-eyebrow]` standard reveal at `+0.15s`; `[data-draw-tick]` `scale 0→1, opacity 0→1`, `0.35s power3.out`, stagger `0.06s` at `+0.35s`.
- Intro (once per session, skipped on wheel/pointerdown): nav items `autoAlpha 0, y: -6` → `1, y: 0`, `0.5s power2.out`, stagger `0.08s`.
- Wrap setup in `gsap.matchMedia().add("(prefers-reduced-motion: no-preference)", ...)`; without GSAP use IntersectionObserver + CSS tokens `--duration-reveal`, `--ease-power3-out` (approx).

## Marquee

```css
.marquee { display: flex; overflow: hidden; }
.marquee-track { flex-shrink: 0; min-width: 100%; display: flex; animation: marquee-scroll 36s linear infinite; }
@keyframes marquee-scroll { to { transform: translateX(-100%); } }
@media (prefers-reduced-motion: reduce) { .marquee-track { animation: none; } }
```

## Plan / pricing cards

```css
.plan-card {
  background: linear-gradient(to bottom, color-mix(in srgb, var(--plan) 14%, transparent), transparent 50%), var(--bg);
}
.plan-card[data-highlight] {
  box-shadow: inset 0 0 0 2px var(--plan);
  background: linear-gradient(to bottom, color-mix(in srgb, var(--plan) 22%, transparent), color-mix(in srgb, var(--plan) 4%, transparent)), var(--bg);
}
.plan-check { background: color-mix(in srgb, var(--plan) 16%, transparent); color: var(--plan-ink); }
.plan-basic { --plan: #00a873; --plan-ink: #007a54; }      /* dark ink: #2fd39c */
.plan-pro { --plan: #9d4cff; --plan-ink: #7a2fe0; }        /* dark ink: #c08fff */
.plan-max { --plan: #d97700; --plan-ink: #b35f00; }        /* dark ink: #ffb347 */
.plan-enterprise { --plan: #3568c9; --plan-ink: #2a55a8; } /* dark ink: #7ea3ee */
```

Tinted top gradient is the only gradient in the brand system (never buttons/page backgrounds). Highlight = 2px inset ring, not a shadow. Dark ink overrides go in `:root[data-theme="dark"]` / dark media query scoped to the same classes (hex should live in scoped CSS, not component markup).

## Article / documentation typography

Site `.article-content` rules (exact):
- Container `color: var(--ink); line-height: 1.75; max-width: 65ch`; first child margin-top 0.
- Headings: `font-family: var(--font-display); font-weight: 620; font-stretch: 118%; letter-spacing: -0.02em; color: var(--ink-strong); line-height: 1.1`.
  - `h1` `2rem`, margin `2.5rem 0 1rem`; `h2` `1.625rem`, `border-top: 1px solid var(--line)`, `padding-top: 1.25rem`, margin `2.5rem 0 .875rem`; `h3` `1.25rem`, margin `1.75rem 0 .625rem`; `h4` `1.0625rem`, margin `1.5rem 0 .5rem`.
- Paragraphs `1.0625rem` (17px), margin `1rem 0`.
- Lists: no default bullets; `li { padding-left: 1.5rem; margin-bottom: .5rem; position: relative }`; `li::before { content: "▪"; color: var(--accent-ink); position: absolute; left: 0 }`.
- Links: `color: var(--accent-ink); text-decoration: underline; text-underline-offset: 3px; text-decoration-color: var(--line-strong)`; hover currentColor.
- Blockquote: `border-left: 2px solid var(--accent); padding-left: 1.25rem; font-family: var(--font-serif); font-style: italic; font-size: 1.25rem; color: var(--muted); margin: 1.5rem 0`.
- Inline code: `font-family: var(--font-mono); background: var(--bg-sunken); border: 1px solid var(--line); padding: .1em .35em; font-size: .875em`.
- Code blocks: `background: var(--bg-sunken); border: 1px solid var(--line)`; horizontal scroll; mono 12–13px.

## `--scanline`

`--scanline` (`#10101408` light / `#ffffff06` dark) is defined on the site but not visibly used on the home markup. Treat as optional decorative texture only; never use in product apps.

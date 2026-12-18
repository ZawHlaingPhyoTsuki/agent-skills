# Brand — web shell

Marketing sites, docs and branded web apps using `themes/brand/tokens.css`. Mobile rules live in `shared/mobile.md`. Marketing-only effects live in `extras/marketing-flourishes.md`.

## Document setup

```html
<!doctype html>
<html lang="en" data-theme="light">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
    <meta name="theme-color" content="#f2f1ee" media="(prefers-color-scheme: light)" />
    <meta name="theme-color" content="#0b0b0c" media="(prefers-color-scheme: dark)" />
    <link rel="stylesheet" href="/src/index.css" />
    <script>
      (function () {
        // Marketing pages are explicitly light-first (data-theme="light" above).
        // Only a stored user choice overrides it.
        try {
          var t = localStorage.getItem("artcraft-theme");
          if (t === "light" || t === "dark") document.documentElement.setAttribute("data-theme", t);
        } catch (e) {}
      })();
    </script>
  </head>
  <body>
    <!-- shell -->
  </body>
</html>
```

- **Marketing pages** set `data-theme="light"` on `<html>` in the HTML (so OS dark mode does not override the brand-first light look unless the user chooses dark).
- **Brand app shells** omit `data-theme` on first run; CSS `@media (prefers-color-scheme: dark) :root:not([data-theme="light"])` then applies system preference. A stored/toggled value wins. Use the same script without the static attribute.
- Theme toggle sets `data-theme`, writes `localStorage["artcraft-theme"]`, and briefly adds `theme-anim` to `<html>` for the 400ms color transition.
- For app-shell desktop wrappers see `shared/shells.md`.

## Page skeleton

```html
<nav id="site-nav" class="sticky top-0 left-0 z-50 w-full border-b border-line bg-bg/95 backdrop-blur-sm">
  <!-- 48px bar -->
</nav>
<main id="main">
  <section id="hero" class="relative">
    <div class="relative flex min-h-[calc(100svh-3rem)] flex-col">
      <!-- hero content: see below -->
    </div>
  </section>

  <section id="products" class="relative">
    <span aria-hidden="true" class="absolute inset-x-0 top-0 h-px bg-line"></span>
    <div class="relative mx-auto max-w-[1280px] border-x border-line">
      <div class="sticky top-12 z-30 border-y border-line bg-bg/60 backdrop-blur-md">
        <div class="flex items-center justify-between gap-4 px-6 py-3 md:px-10">
          <p class="hud-label text-muted">
            <span class="text-faint">01</span>
            <span aria-hidden="true" class="mx-2 text-faint">/</span>
            Products
          </p>
          <p class="hud-label hidden text-muted sm:block">Three tools · One workspace</p>
        </div>
      </div>
      <div class="px-6 py-14 md:px-10 md:py-20">
        <!-- section content -->
      </div>
    </div>
  </section>
</main>
<footer class="border-t border-line">
  <!-- footer -->
</footer>
```

- Every section after the hero uses the same 1280px bordered frame, top hairline rule, and sticky eyebrow at `top-12` (under the 48px nav). Corner crosshair ticks are a marketing flourish; see `extras/marketing-flourishes.md`.
- Eyebrow index and slash are decorative (`text-faint`); all informative labels use `text-muted` or stronger.
- Hero: `min-h-[calc(100svh-3rem)]`, inner `max-w-[1280px] px-6 py-36 md:px-10 md:py-10`, centered content `max-w-2xl`.

## Top navigation (48px)

```html
<nav id="site-nav" class="sticky top-0 left-0 z-50 w-full border-b border-line bg-bg/95 backdrop-blur-sm">
  <div class="flex min-h-12 items-stretch justify-between">
    <div class="flex min-w-0 items-stretch">
      <a class="flex items-center border-r border-line px-4 hover:opacity-70 sm:px-5" href="/" aria-label="Home">
        <img src="/logo.svg" alt="" class="h-6 w-auto" />
      </a>
      <ul class="hidden items-stretch lg:flex">
        <li class="flex items-stretch">
          <a href="/" aria-current="page" class="group flex h-full items-center px-2.5">
            <span class="hud-label flex items-center gap-1.5 bg-invert-bg px-1.5 py-0.5 text-invert-fg">Home</span>
          </a>
        </li>
        <li class="flex items-stretch">
          <a href="/products" class="group flex h-full items-center px-2.5">
            <span class="hud-label flex items-center gap-1.5 px-1.5 py-0.5 text-muted transition-colors duration-150 group-hover:bg-invert-bg group-hover:text-invert-fg">Products</span>
          </a>
        </li>
        <li class="ml-1.5 flex items-stretch border-l border-line pl-1.5">
          <a href="/docs" class="group flex h-full items-center px-2.5">
            <span class="hud-label flex items-center gap-1.5 px-1.5 py-0.5 text-muted transition-colors duration-150 group-hover:bg-invert-bg group-hover:text-invert-fg">Docs</span>
          </a>
        </li>
      </ul>
    </div>
    <div class="flex shrink-0 items-stretch">
      <div class="hidden items-stretch md:flex">
        <a href="/pricing" class="group flex h-full items-center px-2.5">
          <span class="hud-label px-1.5 py-0.5 text-muted transition-colors duration-150 group-hover:bg-invert-bg group-hover:text-invert-fg">Pricing</span>
        </a>
        <button type="button" aria-label="Switch to dark theme" class="invert-block flex w-12 items-center justify-center border-l border-line text-muted hover:text-invert-fg">
          <!-- 16px sun/moon icon -->
        </button>
        <a href="/app" class="inline-flex h-full w-fit items-center justify-center gap-2 whitespace-nowrap rounded-none border-l border-line bg-invert-bg px-5 py-2 font-mono text-[11px] font-bold uppercase tracking-[0.12em] text-invert-fg transition-opacity duration-150 hover:opacity-80">
          Launch App
        </a>
      </div>
      <div class="flex items-stretch md:hidden">
        <button type="button" aria-label="Switch to dark theme" class="invert-block flex w-12 items-center justify-center border-l border-line text-muted hover:text-invert-fg">
          <!-- icon -->
        </button>
      </div>
      <div class="flex items-stretch lg:hidden">
        <button type="button" aria-label="Open main menu" aria-expanded="false" aria-controls="mobile-nav"
          class="flex w-12 items-center justify-center border-l border-line text-muted hover:bg-invert-bg hover:text-invert-fg">
          <!-- 20px menu icon -->
        </button>
      </div>
    </div>
  </div>
</nav>
```

- Bar `min-h-12` (48px); all cells stretch full height; dividers `border-l`/`border-r border-line`.
- Active item: inner span `bg-invert-bg text-invert-fg`; inactive hover via `group-hover` inversion.
- Icon/theme/menu cells are `w-12` (48px) with `aria-label`.
- Desktop nav appears at `lg`; right cluster (pricing, theme, CTA) at `md`; mobile menu below `lg` (panel markup in `shared/mobile.md`).

## Hero pattern

```html
<section id="hero" class="relative">
  <div class="relative flex min-h-[calc(100svh-3rem)] flex-col">
    <div class="relative z-40 mx-auto flex w-full max-w-[1280px] flex-1 flex-col items-center justify-center px-6 py-36 md:px-10 md:py-10">
      <div class="flex w-full max-w-2xl flex-col items-center text-center">
        <h1 class="mt-8 font-display text-3xl leading-[1.05] tracking-[-0.03em] text-ink-strong sm:text-4xl">
          Capable tools for focused work.
        </h1>
        <p class="mt-4 max-w-md text-lg leading-relaxed text-muted">
          One workspace, free to use. Built for control and expression.
        </p>
        <div class="mt-7 flex w-full max-w-sm flex-col gap-3 max-sm:*:w-full sm:max-w-none sm:flex-row sm:flex-wrap sm:justify-center">
          <a href="/download" class="inline-flex h-12 w-fit items-center justify-center gap-2 rounded-none bg-invert-bg px-6 font-mono text-[11px] font-bold uppercase tracking-[0.12em] whitespace-nowrap text-invert-fg transition-opacity duration-150 hover:opacity-80">
            <!-- 16px icon --> Download
          </a>
          <a href="/products" class="inline-flex h-12 w-fit items-center justify-center gap-2 rounded-none border border-line-strong bg-bg px-6 font-mono text-[11px] font-bold uppercase tracking-[0.12em] whitespace-nowrap text-ink transition-colors duration-150 hover:border-transparent">
            <!-- 16px icon --> Browse products
          </a>
        </div>
        <p class="mt-5 text-balance leading-relaxed text-muted">
          New here? <a class="text-ink underline decoration-line-strong underline-offset-4 hover:decoration-current" href="/docs">Read the docs</a>.
        </p>
        <div class="mt-7 flex flex-wrap items-center justify-center gap-x-6 gap-y-2">
          <a href="#" class="hud-label flex items-center gap-1.5 text-muted hover:text-ink">Open source</a>
          <p class="hud-label text-muted">macOS · Windows · Linux</p>
        </div>
      </div>
    </div>
  </div>
</section>
```

- Hero wordmark animation, snow, ruler, backdrop blur/radial mask are marketing-only extras (`extras/marketing-flourishes.md`).
- Section headings: `font-display text-4xl sm:text-5xl md:text-6xl leading-[1.02] tracking-[-0.035em] text-ink-strong` (add `text-balance`), followed by `mt-5 max-w-xl text-lg leading-relaxed text-muted`.
- Feature grids: `grid gap-px bg-line md:grid-cols-3` with cells `bg-bg p-6 md:p-8`.
- Product grids: `grid gap-px bg-line sm:grid-cols-2 xl:grid-cols-4` with `bg-bg` cards (see `components.md`).
- Closing CTA section: `flex flex-col items-center px-6 py-20 text-center md:py-28`, `hud-label text-muted` kicker, `font-display text-5xl sm:text-6xl md:text-7xl leading-[0.98] tracking-[-0.04em] max-w-4xl`, `max-w-xl text-lg text-muted`, inverted CTA.

## Footer

```html
<footer class="border-t border-line">
  <div class="mx-auto max-w-[1280px] border-x border-line">
    <div class="grid gap-px bg-line md:grid-cols-4 lg:grid-cols-[2fr_1fr_1fr_1fr_1fr]">
      <div class="bg-bg p-6 md:col-span-4 md:p-10 lg:col-span-1">
        <img src="/logo.svg" alt="Brand" class="h-8 w-auto" />
        <p class="mt-4 max-w-xs leading-relaxed text-muted">Short description of the product and its audience.</p>
        <a href="mailto:hello@example.com" class="hud-label mt-6 inline-block text-muted hover:text-ink">hello@example.com</a>
      </div>
      <nav aria-label="Product" class="bg-bg p-6 md:p-8">
        <p class="hud-label text-muted">Product</p>
        <ul class="mt-4 flex flex-col gap-2.5">
          <li><a class="text-muted hover:text-ink" href="/overview">Overview</a></li>
          <li><a class="text-muted hover:text-ink" href="/download">Download</a></li>
          <li><a class="text-muted hover:text-ink" href="/pricing">Pricing</a></li>
        </ul>
      </nav>
      <!-- repeat 3 more nav columns -->
    </div>
  </div>
</footer>
```

- Footer is a hairline grid: brand cell full width on `md`, 2fr on `lg`; link groups `1fr`.
- Footer headings and contact links carry information → `text-muted` (contrast 5.08:1 light / 6.44:1 dark), not `text-faint`.
- Link lists: `mt-4 flex flex-col gap-2.5`, links `text-muted hover:text-ink`.

## Theme toggle behavior

```ts
function toggleTheme() {
  const root = document.documentElement;
  const current = root.getAttribute("data-theme")
    ?? (matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light");
  const next = current === "dark" ? "light" : "dark";
  root.classList.add("theme-anim");
  root.setAttribute("data-theme", next);
  try { localStorage.setItem("artcraft-theme", next); } catch {}
  const done = () => root.classList.remove("theme-anim");
  root.addEventListener("transitionend", done, { once: true });
  setTimeout(done, 450);
}
```

- Update the toggle's `aria-label` ("Switch to light/dark theme"). Marketing pages start at `data-theme="light"`; app shells resolve from system until toggled.
- Reveal/choreography motion is marketing-only (`extras/marketing-flourishes.md`). Product surfaces use only 150–300ms color/hover feedback and honor `prefers-reduced-motion`.

## Accessibility checklist (web shell)

- Single `<main id="main">`; nav/footer landmarks with labels when repeated.
- Skip link hidden until `:focus-visible`; global focus ring `2px solid var(--accent-ink)` offset 2px.
- Active nav link has `aria-current="page"`.
- Theme toggle labelled; mobile menu toggles `aria-expanded`/`aria-controls` and returns focus on close.
- Decorative rule/slashes/icons `aria-hidden="true"`.
- Informative text never uses `text-faint`; see `meta/contrast.md`.
- Never rely on hover opacity/color alone for meaning.

# Unverified items

- **Subpages of getartcraft.com** (`/apps`, `/pricing`, `/studio`, `/support`, article pages): only the home page HTML/CSS was inspected; plan cards/article typography were read from shared selectors in the bundle, not visually compared.
- **GSAP ease curves:** `cubic-bezier` values for `power2.out` / `power3.out` are approximations; GSAP internals are the source of truth.
- **Hero decorative effects:** radial mask, backdrop blur over the wordmark, text-shadow layers, falling snow, ruler, and intro wordmark animation were read from code but not re-played; treated as marketing-only extras.
- **Dark theme on real pages:** dark token values are exact from CSS; full-page dark screenshots were not compared.
- **Screenshot source:** the Launcher reference screenshot came from the original `artcraft-dark-ui` extraction (EnvVault); annotations were read from the downsized WebP. Colors sampled from the screenshot may differ slightly from compiled CSS vars.
- **Launcher full state matrix:** hover/focus/disabled/loading states and custom window controls were specified from code patterns; not every state was visually rendered.
- **Contrast values:** computed from exact token hex values with alpha compositing; not measured in-browser with an axe/Pa11y run. `--accent`/selected states over images not measured.
- **Archivo Fontsource axes:** verified locally that `@fontsource-variable/archivo/wdth.css` declares `font-weight: 100 900` and `font-stretch: 62% 125%`; actual 620/118% rendering was not smoke-tested visually in a finished page.
- **Validation build:** temporary landing/app pages compiled and headless screenshots were captured outside the repo, but the full visual comparison and fix loop was stopped early at the user's request ("just generate skills is enough for now"). See `meta/validation.md`.

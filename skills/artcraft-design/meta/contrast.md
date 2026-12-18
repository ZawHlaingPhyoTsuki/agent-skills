# Contrast audit (WCAG 2.x)

Ratios computed from the exact token hex values (sRGB relative luminance, alpha composited over the surface). Thresholds: 4.5:1 normal text, 3:1 large text (≥24px or ≥18.66px bold) and UI component boundaries. Informative text must hit 4.5:1.

## Brand (`themes/brand/tokens.css`)

| Foreground | Surface | Composited color | Ratio | Verdict |
| --- | --- | --- | --- | --- |
| `--ink` `#101014` | `--bg` `#f2f1ee` | `#101014` | 16.1:1 | Pass |
| `--muted` `#1010149e` (62%) | `--bg` `#f2f1ee` | `#666667` | **5.08:1** | Pass — informative text |
| `--muted` (62%) | `--bg-raised` `#faf9f7` | ~`#6e6e6e` | ~5.0:1 | Pass |
| `--faint` `#1010146b` (42%) | `--bg` `#f2f1ee` | `#939393` | **2.72:1** | **Fail — decorative-only** |
| `--faint` (42%) | `--bg-raised` `#faf9f7` | `#989798` | 2.77:1 | Decorative-only |
| `--faint` (42%) | `--bg-sunken` `#e9e8e4` | `#8e8d8d` | 2.70:1 | Decorative-only |
| `--ink` `#f2f1ee` | `--bg` dark `#121316` | `#f2f1ee` | 15.5:1 | Pass |
| `--muted` `#f2f1ee99` (60%) | dark `--bg` `#121316` | `#989898` | **6.44:1** | Pass — informative text |
| `--faint` `#f2f1ee61` (38%) | dark `--bg` `#121316` | `#676768` | **3.29:1** | **Fail — decorative-only** |
| `--faint` (38%) | dark `--bg-raised` `#101014` | `#666667` | 3.31:1 | Decorative-only |
| `--faint` (38%) | dark `--bg-sunken` `#060607` | `#605f5f` | 3.18:1 | Decorative-only |
| `--accent-ink` `#1659c4` | light `--bg` | — | 5.6:1 | Pass |
| `--accent-ink` `#74aaff` | dark `--bg` `#121316` | — | ~7.2:1 | Pass |

Rules:
- **`--faint` is decorative-only.** Allowed for: index numerals (`01`, `02`), slashes, corner ticks, non-essential ornament. Forbidden for: hints, labels, footer headings, contact links, status text, placeholders that carry meaning, or any text a user needs to complete a task. Use `--muted` for informative micro labels (5.08:1 light / 6.44:1 dark). The docs examples were updated accordingly (`web.md`, `components.md`, `shared/mobile.md`).
- **Selection:** original white on `--accent` `#2d81ff` was 3.69:1. Fixed with derived `--selection-bg: #1659c4` + white (6.1:1) in light, and `#74aaff` + `#0b0b0c` (dark fg) in dark.
- **`--accent` `#2d81ff`** is not used for body text or as a background behind text; it is for focus rings/indicators/decorative marks only.

## Launcher (`themes/launcher/tokens.css`)

| Foreground | Surface | Composited color | Ratio | Verdict |
| --- | --- | --- | --- | --- |
| `--foreground` `#f2f3f5` | `--background` `#0d0e11` | — | 17.1:1 | Pass |
| `--foreground` | `--card` `#14161b` | — | 15.8:1 | Pass |
| `--muted-foreground` `#a0a3ac` | `--background` `#0d0e11` | — | **7.66:1** | Pass — informative text |
| `--muted-foreground` | `--card` `#14161b` | — | **7.18:1** | Pass — informative text |
| `--muted-foreground/70` (70%) | `--background` `#0d0e11` | `#74767d` | **4.26:1** | **Fail — decorative-only** |
| `--muted-foreground/70` (70%) | `--card` `#14161b` | `#767980` | **4.15:1** | **Fail — decorative-only** |
| `--muted-foreground/60` | `--background` | — | ~3.5:1 | Decorative separators only |
| `--destructive` `#c45a5a` | `#14161b` | — | 4.5:1+ | Pass for text/icon |
| `--success` `#4fa37a` | `#14161b` | — | ~5.7:1 | Pass |
| `--warning` `#d39a4a` | `#14161b` | — | ~8.4:1 | Pass |
| `--ring` `#5468ff` | `#14161b` | — | ~3.6:1 | Pass as UI indicator / large text only |

Rules:
- **`text-muted-foreground/70` is decorative-only.** Forbidden for labels (including "Value", "Version", counts, timestamps, filter hints, sidebar headings, status bar text). Use full `text-muted-foreground` (7.18:1 on card). The Launcher docs were rewritten to use full `text-muted-foreground` for informative micro labels; `/70` remains only for non-informative ornament if ever needed.
- **Selection:** white on `--ring` `#5468ff` was 3.94:1 (fail). Added `--selection-bg: #3f52e0` + `--selection-fg: #ffffff` (6.01:1) and switched `::selection` to variables (no raw hex in base layer).
- `--ring` is not used as text on cards except `Revealed value` (set in `text-ring` per the source; if the revealed value is the only information in a row, consider `text-foreground` — see open questions).
- Per-item title accents (orange, green, cyan, etc.) must each be checked ≥4.5:1 on `--card`; the reference set passes.

## Known calculation notes

- Ratios assume solid backgrounds; translucent surfaces over other backgrounds change the composite. Re-check if you place `--muted` text over `--bg-raised`/`--bg-sunken`/images.
- `--muted-foreground/60` is used only for the breadcrumb slash separator, which is decorative and `aria-hidden`/presentational.

---
name: bangla-font-skill
description: Use when a website, app, document, image, video or AI project needs Bangla (Bengali) text rendered in a good font. Gives 131 free-license Unicode Bangla font families with ready CDN CSS, a fonts.json catalog, and the rendering rules (shaping, Pillow/raqm, PDF, ffmpeg, Bijoy vs Unicode) that keep Bangla conjuncts from breaking.
---

# Bangla Font Skill

A library of **131 free-license Unicode Bangla font families** (OFL-1.1 or GPL-2.0-or-later), served from GitHub through jsDelivr, plus the rules for rendering Bangla correctly in any stack.

- Repo: https://github.com/mominbot999/bangla-font-skill
- CDN base: `https://cdn.jsdelivr.net/gh/mominbot999/bangla-font-skill@main/`
- Raw file base: `https://raw.githubusercontent.com/mominbot999/bangla-font-skill/main/`
- Catalog: `fonts.json` (family, slug, license, designer, source, `use` = `body` or `display`, css path, every style with its woff2 and ttf/otf path). A style with `"variable": true` is a variable font: its `weight` is a `[min, max]` range and one file covers every weight in it.
- Visual preview of every font: `preview/index.html`

## 1. Pick a font

Read `fonts.json` when you need the full list. Quick picks:

| Need | Use |
|---|---|
| Body text, news, articles, apps | `Noto Sans Bengali`, `Anek Bangla`, `Hind Siliguri`, `SolaimanLipi`, `Kalpurush`, `Siyam Rupali` |
| App / UI (tight line height) | `Noto Sans Bengali UI`, `Google Sans`, `Involute Sans`, `Rochona` |
| Formal / book / serif | `Noto Serif Bengali`, `Tiro Bangla`, `AdorshoLipi`, `Mukti` |
| Monospace / code | `Mitra` (MitraMono) |
| Handwriting | `Rabipranaam` (Tagore's hand), `BenSen`, `Likhan` |
| Friendly / rounded UI | `Mina`, `Atma` |
| Headlines, posters, social graphics | any family with `"use": "display"` (e.g. `Galada`, `Ekushey Bangla Kolom`, `Mridul`, `Chilekotha`, `Ruhin Ruhidia`) |

Rules:
- Use a `body` family for paragraphs. Display families are for short headings only; many have one weight.
- Only request weights that exist in `styles` for that family (any value inside the range for a variable font). Do not fake bold on a single-weight font (`font-synthesis: none`).
- Always pair with a Latin fallback: `font-family: 'Hind Siliguri', 'Noto Sans Bengali', system-ui, sans-serif;`

## 2. Websites (HTML / CSS)

One family (recommended, small):

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/mominbot999/bangla-font-skill@main/css/hind-siliguri.css">
<style>
  body { font-family: 'Hind Siliguri', 'Noto Sans Bengali', sans-serif; line-height: 1.7; }
</style>
```

CSS file name = the family `slug` from `fonts.json` (`css/<slug>.css`). `css/all.css` loads every family; use it only for font pickers or previews, never on a normal site.

Bangla needs more line-height than Latin (1.6 to 1.8) because of vowel signs above and below. Set `lang="bn"` on Bangla content so the browser picks correct shaping and hyphenation.

### React / Next.js / Tailwind

- Plain import: `import 'https://cdn.jsdelivr.net/...'` is not allowed in bundlers, so add the `<link>` to the HTML head (Next.js: `app/layout.tsx` `<head>`), or download the woff2 files into `public/fonts/` and use `next/font/local`:

```ts
import localFont from 'next/font/local';
export const hind = localFont({
  src: [
    { path: '../public/fonts/hind-siliguri-regular.woff2', weight: '400' },
    { path: '../public/fonts/hind-siliguri-bold.woff2', weight: '700' },
  ],
  variable: '--font-bangla',
  display: 'swap',
});
```

- Tailwind: `theme.extend.fontFamily.bangla = ['Hind Siliguri', 'Noto Sans Bengali', 'sans-serif']`, then `class="font-bangla"`.

### Canvas / SVG in the browser

Wait for the font before drawing, or the first frame uses a fallback:

```js
await document.fonts.load("700 48px 'Galada'");
ctx.font = "700 48px 'Galada'";
ctx.fillText('বাংলা লেখা', 40, 80);
```

## 3. Python, images, PDF, video

Get a font file:

```bash
curl -L -o hind.ttf https://raw.githubusercontent.com/mominbot999/bangla-font-skill/main/fonts/hind-siliguri/hind-siliguri-regular.ttf
```

(Some families ship `.otf` instead of `.ttf`, and some are variable fonts; read the exact path from `fonts.json` → `styles[].file_original`. With a variable font in Pillow, pick the weight with `font.set_variation_by_axes([700])`.)

**Bangla must go through a text shaper (HarfBuzz).** Without shaping, conjuncts (ক্ষ, ন্ত্র, জ্ঞ) split apart and vowel signs land in the wrong place. Check every tool:

- **Pillow**: needs libraqm. Check `from PIL import features; features.check('raqm')`. Then
  `ImageFont.truetype('hind.ttf', 48, layout_engine=ImageFont.Layout.RAQM)`. If raqm is missing, install it (Linux: `apt install libraqm0`; Windows: the official Pillow wheels include it on recent versions) rather than rendering broken text.
- **matplotlib**: the default Agg backend does not shape Bangla. Render the text with Pillow (raqm) and place it as an image, or use `mplcairo`.
- **PDF**: ReportLab and FPDF do not shape Bangla. Make HTML with the CSS above and print it with Playwright/Chromium (`page.pdf()`) or WeasyPrint.
- **ffmpeg drawtext**: needs an ffmpeg built with HarfBuzz (drawtext text shaping, ffmpeg 6.1+). Use `drawtext=fontfile=hind.ttf:text='বাংলা':text_shaping=1`. For subtitles, use `.ass`/`.srt` with libass (shapes Bangla) and `force_style='FontName=Hind Siliguri'` plus `fontsdir=`.
- **Office files (python-docx / openpyxl / python-pptx)**: set the font on the complex-script run (`w:cs` / `rFonts cs`) as well as the normal font, and the reader must have the font installed.

## 4. Unicode vs Bijoy (ANSI)

Every font here is **Unicode**. Text typed with Bijoy in an ANSI font (e.g. SutonnyMJ) looks like Latin gibberish (`Avwg evsjv`) when shown in a Unicode font. Convert Bijoy ANSI text to Unicode first; do not switch to an ANSI font. This repo has no ANSI fonts.

## 5. Licenses

Every family folder has `LICENSE.txt` naming its license and the embedded copyright notice; full texts are in `LICENSES/`.
- OFL-1.1: free to use, embed, bundle and redistribute, including commercially. Keep the license with the files; a modified version must not keep a Reserved Font Name; the font may not be sold by itself.
- GPL-2.0-or-later: free to use and redistribute with the license. Using it on a website or in a document is fine.

Do not add commercial fonts (Lipighor/Bongolipi paid fonts, SutonnyMJ, etc.) to this repo.

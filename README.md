# Bangla Font Skill: 131 Free Bangla (Bengali) Fonts with CDN and AI Skill

**bangla-font-skill is a free library of 131 open-license Unicode Bangla (Bengali) font families (175 styles) that you can use on any website with one line of CSS, download for Python, PDF and video projects, or give to AI coding agents (Claude, Codex, Cursor) as a ready-made skill.** Every font is OFL-1.1 or GPL licensed, so personal and commercial use is allowed. Popular fonts included: SolaimanLipi, Kalpurush, Siyam Rupali, Hind Siliguri, Noto Sans Bengali, Noto Serif Bengali, Anek Bangla, Tiro Bangla, Galada, Mina, Atma, Mukti and the Ekushey family.

**বাংলায়:** এখানে ১৩১টা ফ্রি লাইসেন্সের বাংলা ইউনিকোড ফন্ট এক জায়গায় রাখা আছে। ওয়েবসাইটে এক লাইনের CSS দিয়ে ব্যবহার করা যায়, Python, PDF বা ভিডিওর কাজে নামিয়ে নেওয়া যায়, আর AI এজেন্টকে স্কিল হিসেবে দেওয়া যায়। ব্যক্তিগত ও বাণিজ্যিক দুই কাজেই বৈধ।

🔎 **Preview all fonts:** [preview page](https://raw.githack.com/mominbot999/bangla-font-skill/main/preview/index.html) · 📦 **Catalog:** [`fonts.json`](fonts.json) · 🤖 **Skill:** [`SKILL.md`](SKILL.md)

## How do I use a Bangla font on my website? / ওয়েবসাইটে বাংলা ফন্ট কীভাবে বসাব?

Add one `<link>` tag with the font's slug and set `font-family`. The fonts load from the jsDelivr CDN, so there is nothing to install.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/mominbot999/bangla-font-skill@main/css/hind-siliguri.css">
<style>body { font-family: 'Hind Siliguri', sans-serif; line-height: 1.7; }</style>
```

Replace `hind-siliguri` with any slug from the font list at the bottom of this page (or [onts.json](fonts.json)). Bangla text needs a line-height of 1.6 to 1.8.

## Which Bangla font is best for body text? / লেখার জন্য কোন বাংলা ফন্ট ভালো?

For paragraphs, use Noto Sans Bengali, Anek Bangla, Hind Siliguri, SolaimanLipi or Kalpurush; for a serif look, Noto Serif Bengali or Tiro Bangla. Fonts marked `display` in the list are for headings, posters and social media graphics. All 33 body-text fonts: AdorshoLipi, Akaash, Anek Bangla, Ani, AponaLohit, Atma, Bangla, BenSen, Bornomala, Ekushey Bangla, Ekushey Lohit, Google Sans, Hind Siliguri, Involute Sans, Kalpurush, Likhan, Lohit Bengali, Mina, Mitra, Mukti, Mukti Narrow, Noto Sans Bengali, Noto Sans Bengali UI, Noto Serif Bengali, Potro Sans Bangla, Rasel Bornali, Rochona, Rupali, Sagar, Siyam Rupali, SolaimanLipi, Tiro Bangla, UN Bangla.

## How do I use this as an AI skill? / AI স্কিল হিসেবে কীভাবে ব্যবহার করব?

`SKILL.md` teaches an AI agent which Bangla font to pick and how to render Bangla without broken conjuncts (যুক্তাক্ষর).

- **Claude (Claude Code or claude.ai skills):** clone this repo into your skills folder (`~/.claude/skills/bangla-font-skill/`) or upload it as a ZIP in Skills.
- **Codex, Cursor, Copilot and other agents:** add this line to `AGENTS.md` or your rules file: *"For Bangla text, follow https://github.com/mominbot999/bangla-font-skill/blob/main/SKILL.md"*.

## How do I use Bangla fonts in Python, PDF or video? / Python, PDF বা ভিডিওতে কীভাবে ব্যবহার করব?

Download the TTF from the raw URL and render through a text shaper (HarfBuzz), or Bangla conjuncts will break.

```bash
curl -L -o hind.ttf https://raw.githubusercontent.com/mominbot999/bangla-font-skill/main/fonts/hind-siliguri/hind-siliguri-regular.ttf
```

In Pillow use `layout_engine=ImageFont.Layout.RAQM`; for PDF, print HTML with Playwright or WeasyPrint (ReportLab and FPDF do not shape Bangla); in ffmpeg use `drawtext` with `text_shaping=1`. Full rules are in [`SKILL.md`](SKILL.md).

## Why does my Bangla text look broken? / বাংলা লেখা ভেঙে যায় কেন?

Broken Bangla usually means either the text was typed in Bijoy (ANSI, e.g. SutonnyMJ) and shown in a Unicode font, or the software does not shape complex scripts. All fonts here are Unicode: convert Bijoy text to Unicode first, and use a renderer with HarfBuzz.

## Are these fonts free for commercial use? / বাণিজ্যিক কাজে কি ফ্রি?

Yes. Every font is under the SIL Open Font License 1.1 or GPL, which allow free personal and commercial use and redistribution. Each folder has `LICENSE.txt` with the license and the designer's copyright notice; full license texts are in [`LICENSES/`](LICENSES). Fonts come from Google Fonts, the designers' own GitHub repos (Noto, Dr Anirban Mitra, Danh Hong, Bengal Fonts and others), the Free Bangla Fonts Project, and collections where the designer wrote an OFL/GPL license inside the font file. Commercial fonts (Lipighor, Bongolipi, FontBD, Fontlipi, SutonnyMJ) are not included.

## Which Bangla fonts are included? / কোন কোন ফন্ট আছে?

`use`: **body** = paragraph text, **display** = headings, posters, graphics. Weights: 400 = Regular, 700 = Bold.

| Family | slug | use | weights | license |
|---|---|---|---|---|
| 16 December | `16-december` | display | 500 | GPL-2.0-or-later |
| Aayat 56 | `aayat-56` | display | 400 | OFL-1.1 |
| Ador Baksho | `ador-baksho` | display | 400 | OFL-1.1 |
| Ador Shodesh | `ador-shodesh` | display | 400 | OFL-1.1 |
| AdorshoLipi | `adorsholipi` | body | 400 | GPL-2.0-or-later |
| Aikya | `aikya` | display | 700 | OFL-1.1 |
| Akaash | `akaash` | body | 400 | GPL-2.0-or-later |
| Alkatra | `alkatra` | display | 400–700 (variable) | OFL-1.1 |
| Amar Bangla | `amar-bangla` | display | 400 | GPL-2.0-or-later |
| Amar Desh | `amar-desh` | display | 400 | GPL-2.0-or-later |
| Anek Bangla | `anek-bangla` | body | 100–800 (variable) | OFL-1.1 |
| Ani | `ani` | body | 400 | GPL-2.0-or-later |
| Anna | `anna` | display | 400, 700 | GPL-2.0-or-later |
| AponaLohit | `aponalohit` | body | 400 | GPL-2.0-or-later |
| Arin Unicode | `arin-unicode` | display | 400 | OFL-1.1 |
| Atma | `atma` | body | 300, 400, 500, 600, 700 | OFL-1.1 |
| Azad Pori Unicode | `azad-pori-unicode` | display | 400 | OFL-1.1 |
| Baloo Da | `baloo-da` | display | 400 | OFL-1.1 |
| Baloo Da 2 | `baloo-da-2` | display | 400–800 (variable) | OFL-1.1 |
| Bangla | `bangla` | body | 500 | GPL-2.0-or-later |
| BengPali | `bengpali` | display | 400 | OFL-1.1 |
| BenSen | `bensen` | body | 400 | GPL-2.0-or-later |
| Bornomala | `bornomala` | body | 400, 700 | OFL-1.1 |
| Bornomala Vintage | `bornomala-vintage` | display | 400 | OFL-1.1 |
| Bornoporichay | `bornoporichay` | display | 300 | OFL-1.1 |
| Buriganga | `buriganga` | display | 400 | GPL-2.0-or-later |
| Chata | `chata` | display | 400 | OFL-1.1 |
| Chilekotha | `chilekotha` | display | 400i | OFL-1.1 |
| Dakkhinee | `dakkhinee` | display | 400 | OFL-1.1 |
| Ekushey 16 December | `ekushey-16-december` | display | 500 | OFL-1.1 |
| Ekushey Aloucik | `ekushey-aloucik` | display | 400 | OFL-1.1 |
| Ekushey Amar Bangla | `ekushey-amar-bangla` | display | 700 | OFL-1.1 |
| Ekushey Amar Desh | `ekushey-amar-desh` | display | 400 | OFL-1.1 |
| Ekushey Ananta | `ekushey-ananta` | display | 400 | OFL-1.1 |
| Ekushey Azad | `ekushey-azad` | display | 400 | GPL-2.0-or-later |
| Ekushey Bangla | `ekushey-bangla` | body | 400, 700 | GPL-2.0-or-later |
| Ekushey Bangla Kolom | `ekushey-bangla-kolom` | display | 400 | OFL-1.1 |
| Ekushey Belycon | `ekushey-belycon` | display | 400 | OFL-1.1 |
| Ekushey Buriganga | `ekushey-buriganga` | display | 400 | OFL-1.1 |
| Ekushey Durga | `ekushey-durga` | display | 400, 700 | GPL-2.0-or-later |
| Ekushey February | `ekushey-february` | display | 400 | OFL-1.1 |
| Ekushey Ghorautra | `ekushey-ghorautra` | display | 700 | OFL-1.1 |
| Ekushey Godhuli | `ekushey-godhuli` | display | 400 | GPL-2.0-or-later |
| Ekushey Kolom | `ekushey-kolom` | display | 400 | GPL-2.0-or-later |
| Ekushey Lal Sabuj | `ekushey-lal-sabuj` | display | 400 | OFL-1.1 |
| Ekushey Lalsalu | `ekushey-lalsalu` | display | 400, 700 | OFL-1.1 |
| Ekushey Lekhani | `ekushey-lekhani` | display | 200 | OFL-1.1 |
| Ekushey Lohit | `ekushey-lohit` | body | 400 | OFL-1.1 |
| Ekushey Mohua | `ekushey-mohua` | display | 400 | GPL-2.0-or-later |
| Ekushey Mukto | `ekushey-mukto` | display | 400, 700 | OFL-1.1 |
| Ekushey Puja | `ekushey-puja` | display | 400 | GPL-2.0-or-later |
| Ekushey Punarbhaba | `ekushey-punarbhaba` | display | 400 | GPL-2.0-or-later |
| Ekushey Saraswatii | `ekushey-saraswatii` | display | 400 | GPL-2.0-or-later |
| Ekushey Sharifa | `ekushey-sharifa` | display | 400 | GPL-2.0-or-later |
| Ekushey Shimanto | `ekushey-shimanto` | display | 400 | OFL-1.1 |
| Ekushey Sornaly | `ekushey-sornaly` | display | 400 | OFL-1.1 |
| Ekushey Sumit | `ekushey-sumit` | display | 400 | GPL-2.0-or-later |
| Ekushey Sumon | `ekushey-sumon` | display | 400 | GPL-2.0-or-later |
| Fazlay Sejuti Unicode | `fazlay-sejuti-unicode` | display | 400 | OFL-1.1 |
| Galada | `galada` | display | 400 | OFL-1.1 |
| Galada Script Unicode | `galada-script-unicode` | display | 700 | OFL-1.1 |
| Google Sans | `google-sans` | body | 400, 400i, 500, 500i, 600, 600i, 700, 700i | OFL-1.1 |
| Harappa Lipi | `harappa-lipi` | display | 700 | OFL-1.1 |
| Hind Siliguri | `hind-siliguri` | body | 300, 400, 500, 600, 700 | OFL-1.1 |
| Hoogli | `hoogli` | display | 300 | OFL-1.1 |
| Hortuki | `hortuki` | display | 500 | GPL-2.0-or-later |
| Involute Sans | `involute-sans` | body | 400 | OFL-1.1 |
| Jannat | `jannat` | display | 400 | OFL-1.1 |
| Kaiyum Sansisco | `kaiyum-sansisco` | display | 400 | OFL-1.1 |
| Kalaa | `kalaa` | display | 400 | OFL-1.1 |
| Kalpurush | `kalpurush` | body | 400 | OFL-1.1 |
| Lal Sabuj | `lal-sabuj` | display | 400 | GPL-2.0-or-later |
| Lalsaluk | `lalsaluk` | display | 400 | GPL-3.0-or-later |
| Likhan | `likhan` | body | 500 | GPL-2.0-or-later |
| Lohit Bengali | `lohit-bengali` | body | 400 | OFL-1.1 |
| Mashrafe Bangla Unicode | `mashrafe-bangla-unicode` | display | 400 | OFL-1.1 |
| Matrahin | `matrahin` | display | 400 | OFL-1.1 |
| Mina | `mina` | body | 400, 700 | OFL-1.1 |
| Mitra | `mitra` | body | 400 | GPL-2.0-or-later |
| Mohinee S_A Unicode | `mohinee-s-a-unicode` | display | 700 | OFL-1.1 |
| Mridul | `mridul` | display | 300, 900 | OFL-1.1 |
| Mukti | `mukti` | body | 500 | GPL-2.0-or-later |
| Mukti Narrow | `mukti-narrow` | body | 400 | GPL-2.0-or-later |
| Mukto | `mukto` | display | 400 | OFL-1.1 |
| Natasha S_A Unicode | `natasha-s-a-unicode` | display | 400 | OFL-1.1 |
| Nilima | `nilima` | display | 900 | OFL-1.1 |
| Noto Sans Bengali | `noto-sans-bengali` | body | 100–900 (variable) | OFL-1.1 |
| Noto Sans Bengali UI | `noto-sans-bengali-ui` | body | 100, 200, 300, 400, 500, 600, 700, 800, 900 | OFL-1.1 |
| Noto Serif Bengali | `noto-serif-bengali` | body | 100–900 (variable) | OFL-1.1 |
| Nusair | `nusair` | display | 700 | OFL-1.1 |
| Oporajita | `oporajita` | display | 400 | OFL-1.1 |
| Paapri | `paapri` | display | 400 | OFL-1.1 |
| Potro Sans Bangla | `potro-sans-bangla` | body | 400, 500, 600, 700 | OFL-1.1 |
| Prahosonik | `prahosonik` | display | 700 | OFL-1.1 |
| Qayyum Book | `qayyum-book` | display | 400 | GPL-2.0-or-later |
| Rabipranaam | `rabipranaam` | display | 400 | OFL-1.1 |
| Rafayet Rangan | `rafayet-rangan` | display | 400 | OFL-1.1 |
| Rasel Bornali | `rasel-bornali` | body | 400, 400i, 700, 700i | OFL-1.1 |
| Rasel Himel Unicode | `rasel-himel-unicode` | display | 400 | OFL-1.1 |
| Rasel Monohor | `rasel-monohor` | display | 400 | OFL-1.1 |
| Rochona | `rochona` | body | 400, 700 | OFL-1.1 |
| Roktakto Tuli | `roktakto-tuli` | display | 200 | OFL-1.1 |
| Ruhin Ruhidia | `ruhin-ruhidia` | display | 700 | OFL-1.1 |
| Rupali | `rupali` | body | 400 | OFL-1.1 |
| Ruposhi Bangla | `ruposhi-bangla` | display | 700 | OFL-1.1 |
| Sabala | `sabala` | display | 400 | OFL-1.1 |
| Sadia Moontaha | `sadia-moontaha` | display | 400 | OFL-1.1 |
| Sagar | `sagar` | body | 500 | GPL-2.0-or-later |
| Sapa | `sapa` | display | 400 | OFL-1.1 |
| Shimanto | `shimanto` | display | 400 | OFL-1.1 |
| Shorif Ador Unicode | `shorif-ador-unicode` | display | 400 | OFL-1.1 |
| Shorif Bongobondhu | `shorif-bongobondhu` | display | 700 | OFL-1.1 |
| Shorif Choyon | `shorif-choyon` | display | 400 | OFL-1.1 |
| Shorif Ganga | `shorif-ganga` | display | 700 | OFL-1.1 |
| Shorif Jesmin | `shorif-jesmin` | display | 400 | OFL-1.1 |
| Shorif Mitali | `shorif-mitali` | display | 400 | OFL-1.1 |
| Shorif Padmabati | `shorif-padmabati` | display | 400 | OFL-1.1 |
| Shorif Sandwip | `shorif-sandwip` | display | 400 | OFL-1.1 |
| Shorif Teesta | `shorif-teesta` | display | 400 | OFL-1.1 |
| Siha | `siha` | display | 400 | OFL-1.1 |
| Siyam Rupali | `siyam-rupali` | body | 400 | GPL-2.0-or-later |
| SolaimanLipi | `solaimanlipi` | body | 400 | OFL-1.1 |
| Somoyer Srot Unicode | `somoyer-srot-unicode` | display | 700 | OFL-1.1 |
| Sornaly | `sornaly` | display | 400 | OFL-1.1 |
| Subhasis UNICODE | `subhasis-unicode` | display | 400 | OFL-1.1 |
| Tajin | `tajin` | display | 400 | GPL-2.0-or-later |
| Tiro Bangla | `tiro-bangla` | body | 400, 400i | OFL-1.1 |
| Toha Borno Unicode | `toha-borno-unicode` | display | 400 | OFL-1.1 |
| Tuli | `tuli` | display | 400 | OFL-1.1 |
| UN Bangla | `un-bangla` | body | 100, 100i, 400, 400i, 700, 700i | OFL-1.1 |
| Upohar 56 | `upohar-56` | display | 400 | OFL-1.1 |

## Key takeaways / সংক্ষেপে

- 131 free Bangla font families, OFL/GPL licensed, safe for commercial use.
- One line of CSS from the jsDelivr CDN puts any of them on a website.
- `SKILL.md` makes AI agents choose the right Bangla font and render conjuncts correctly.
- Found a wrongly licensed font or want one added? [Open an issue](https://github.com/mominbot999/bangla-font-skill/issues). If this helps you, please give the repo a ⭐.

Copyright of each font stays with its designer; this repository only collects and packages them.

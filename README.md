# How to Live Better

<p align="center">
  <img src=".github/readme/banner.webp" alt="How to Live Better homepage hero" width="100%">
</p>

<p align="center">
  [![Live](https://img.shields.io/badge/live-GitHub_Pages-2f4f3e?style=flat-square)](https://siinxu.github.io/how-to-live-better/)
  ![Updates](https://img.shields.io/badge/updates-from_upstream-5a4a32?style=flat-square)
  [![License](https://img.shields.io/badge/license-CC_BY_4.0-555555?style=flat-square)](https://creativecommons.org/licenses/by/4.0/)
</p>

A typographic reading site for *How to Live Better*: **677** evidence-graded tips in **34** sections, with filters for keyword, chapter, evidence grade, value and cost, plus long essays, a glossary and a verification log.

**Live site:** [https://siinxu.github.io/how-to-live-better/](https://siinxu.github.io/how-to-live-better/)


## Screenshots

<p align="center">
  <img src=".github/readme/desktop-light.webp" alt="How to Live Better on a desktop, light theme" width="78%">
  &nbsp;
  <img src=".github/readme/mobile-light.webp" alt="How to Live Better on a phone, light theme" width="20%">
</p>

<p align="center">
  <img src=".github/readme/desktop-dark.webp" alt="How to Live Better on a desktop, dark theme" width="78%">
</p>


## Highlights

- Filter and search the full tip list; open any entry without leaving the typographic layout
- Evidence grades and cost/benefit notes travel with each tip
- Light and dark themes; ten UI languages from the switcher (or `?lang=en`)
- Purely static — no backend

## Data sources and licences

Entry text, long essays and verification notes are taken **verbatim** from **[eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter)**, published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This site changes typography, navigation and cross-links only. The original repository is the source of truth; please file content issues there.

This snapshot is synced to upstream commit `70cc838` (11 October 2026). The live footer also shows the upstream commit.

English and Spanish field text (titles, plain-language explanations, cost, benefit, notes and chapter lead-ins) uses the unofficial translation in **[dlgrv/HowToLiveBetter](https://github.com/dlgrv/HowToLiveBetter)** (Unlicense), only where those fields still match this site's Chinese source version. Source citations are left untranslated. Traditional Chinese is converted from Simplified Chinese with OpenCC (`s2tw`). On the other locales, the UI and filters are translated; tip bodies remain in the original Chinese.

Please keep the CC BY 4.0 attribution if you reuse the content.

## Tech stack

- Static HTML, CSS and JavaScript
- Data built by `tools/build.py` from a local clone of the upstream book
- Locale helpers in `tools/i18n/`
- Newsreader / Geist / Geist Mono, packaged locally (SIL Open Font Licence) where used

## Auto-update

There is no hourly crawler: this is a reading site, not a news feed. To refresh the dataset from upstream:

```bash
git clone https://github.com/eternity4719/HowToLiveBetter /tmp/htlb
pip install markdown
python3 tools/build.py /tmp/htlb
```

That regenerates `data/`. The UI itself needs no build step.

## Languages

UI: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Malay, Vietnamese, French, Spanish and German. See the translation notes above for how much of each tip body is translated.

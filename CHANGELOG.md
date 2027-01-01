# Changelog

All notable changes to this collection are recorded here. The catalog is
versioned as a whole; individual prompts keep stable numeric IDs.

## Unreleased

- Added 5.6 with four research coding prompts inspired by
  [Lauren (@poteto)](https://x.com/poteto/status/2126754224843473374).

## v1.1.0 — 2026-12-01

### Fixed

- 1.1 and 2.1 escape only unescaped characters in the text and leave keys
  in `\cite`, `\ref` and `\label` alone, as 2.3, 3.1 and 3.2 already did.
- 2.3 and 2.4 say [无需修改] instead of [检测通过] when nothing needs
  changing, so the result is not mistaken for an AI-detection verdict.
- 6.1 gives one overall score (the 1-10 rating) instead of two.
- 4.7's English title is Future Work.
- The READMEs now match the site footer: content is CC BY 4.0, and the
  scripts and site code are MIT. README_EN says that most prompts are in
  Chinese and how to get English-only output.
- Web version: the 浏览目录 button and the skip link no longer expand every
  prompt card. Only a link to a single card, such as `#p-1-1`, opens it.
- Web version search now requires every space-separated word to match and
  ignores spaces in the text, so 去AI味 finds 去 AI 味 and two-word queries
  such as 英文 润色 work. Scenarios can also list search-only keywords
  (`keywords` in `data/prompts.yaml`), such as 论文润色, 画图, rebuttal and
  proofread.
- `README_EN.md` labels the links to alternative candidates in English.
- The site's description tags take their counts from the data instead of
  fixed numbers.

### Added

- A one-line Star reminder after the prompts in both READMEs and once
  after the first copy on the web version.
- 4.10 Introduction, written for this catalog. It follows Swales's CARS
  moves, cites only the papers you list, and leaves [待检索] where a
  background claim needs a source you did not give. It works whether or
  not the paper has a separate Related Work section.
- Bilingual issue forms for submitting a new prompt and for suggesting an
  improvement to an existing one; only four fields are required to submit.
  Submit links in both READMEs, both catalogs and the web version.
  Contributors are credited on the prompt's source line and in this changelog.
  `tools/check.py` now fails if a form's scenario list drifts from the catalog.

### Changed

- 1.1, 2.1 and 2.3 no longer allow facts, numbers, conclusions or
  citations that are not in the source, or changes to how strong a claim
  is. 1.1 flags logic gaps in the source instead of filling them, and 2.1
  asks for a full polish that keeps the meaning instead of a deep rewrite.
- 4.2, 4.4 and 4.5 use only the content you supply and leave [待补] or
  [TODO] where something is missing.
- 4.3 asks for a search strategy, inclusion and exclusion criteria and an
  evidence table built from the papers you paste, and now has a place to
  paste them. Cells that the pasted text does not cover are left as [待补].
- 6.3 has a revised-manuscript variant, and the third common path in both
  READMEs says to mark the letter as a revision.
- The 2.1 and 5.1 examples no longer make the mistakes they warn about.
  The 2.1 output no longer adds "often" and keeps "novel" and "solve" for
  the author to judge. The 5.1 output says which baseline its parameter
  comparison refers to, and its Chinese translation no longer overstates
  the ablation result.
- Redesigned the static site after the [Look et al.](https://looketal.com)
  Vermilion Editorial Rail reference: warm paper and dot grid, a fixed
  contents rail, Source Serif 4 / Noto Serif SC headings, vermilion accents,
  single-column prompt cards, a scroll-progress bar, and the same search,
  filtering, copy and deep-link behavior. This replaces the interim Look et
  al. catalog skin. The site is intentionally light-only, matching the
  reference. The type scale is set larger than the reference's zoomed desktop
  rendering (17px UI text, 18px prose, 29px card titles and 38px section
  headings) for comfortable reading.

## v1.0.0 — 2026-11-02

First release with a single source of truth and a verifiable build.

### Added

- `data/prompts.yaml` as the only source for prompts, metadata, sources and
  highlights. `tools/build.py` renders the READMEs, catalogs and the static
  site; `tools/check.py` validates the data and the generated files.
- Static, searchable site at `docs/index.html` with category filters,
  one-click copy and stable `#p-1-1` deep links.
- `LICENSE` (CC BY 4.0) for the catalog and original prompts, `LICENSE-CODE`
  (MIT) for scripts, and `THIRD_PARTY_NOTICES.md` for upstream terms.
- `examples/` with three before/after examples (1.1, 2.1, 5.1).
- `eval/` with a fixed-case protocol, a four-dimension rubric and an
  OpenAI-compatible runner. No multi-model baseline is claimed yet.
- CI that rebuilds the site/docs and fails on stale generated files.
- Issue templates for bug reports and prompt requests.

### Changed

- Promoted the structured candidate to primary for 4.1–4.7; the original
  one-line prompts are now the quick alternatives.
- 3.1/3.2 now use a 10–20% range (or a user-supplied target) instead of a fixed
  5–15 word window.
- 2.x and 3.x support `MODE: diff` for a unified diff instead of a full rewrite.
- 5.5 now returns a layout spec plus an image-model prompt instead of asking a
  text model to draw the figure.
- 6.1 uses the target venue's review form when available, otherwise
  novelty/rigor/clarity/impact.
- README now starts with a 30-second selection table, three common paths and a
  per-category index; every prompt has a stable anchor.

### Fixed

- Removed the duplicated hard-coded prompt list and summaries from
  `tools/build_readme.py`; generated files can no longer drift silently.
- Fixed stale counts in badges and generated sections.

## 2026-10-28

- Added 4.8 Paper Title, 4.9 Related Work and 6.3 Cover Letter (25 scenarios,
  46 candidates).
- Made prompt roles field-neutral and added target-venue placeholders.
- Added anti-fabrication rules to 4.3, 4.4 and 6.2.

## 2026-10-03

- Trimmed the catalog to 22 scenarios / 41 candidates and moved the word list to
  an optional reference.

## 2026-09

- Initial public release: curated prompts from Leey21, ahmetbersoz,
  alfonso0512 and Imbad0202, with per-entry attribution.

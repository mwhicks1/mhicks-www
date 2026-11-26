# mhicks.me website

Hugo site (theme `hugo-apero`, a git submodule in `themes/`), deployed to
GitHub Pages by `.github/workflows/gh-pages.yaml` on push to `main`.

- **Hugo version:** local Hugo is 0.148.2 extended (`~/bin/hugo`), pinned to
  match CI. Don't `brew install hugo` (newer Homebrew builds need Dart Sass
  and differ from CI). Upgrade local and CI together, deliberately.
- **Build check:** `hugo --destination <scratch dir>` (keeps `public/` out of
  the repo); preview with `hugo server`.
- **News:** `data/news.yaml`, newest first, `date` + markdown `text`.
- **Publications:** `content/papers/*.md` are generated - don't hand-edit
  their bodies. They come from `CV/mwh.bib` via `CV/html/updatebib`.
  `CV` is a symlink to `~/Documents/CV`, a separate git repo (see
  `CV/README.md`). To add a paper, use the `add-paper` skill.

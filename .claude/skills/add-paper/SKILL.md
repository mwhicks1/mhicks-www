---
name: add-paper
description: Add a new or updated paper to Mike's publications - write the mwh.bib entry, regenerate the paper pages in content/papers, and add a News item. Use when the user mentions a new paper, preprint, acceptance, or arXiv link, or asks to update the publications list.
---

# Add a paper to the website

The bibliography lives in the CV repo, reachable from the site root as `CV/`
(a symlink to `~/Documents/CV`, its own git repo; see `CV/README.md`).
Generated pages land in this repo's `content/papers/`.

## 1. Gather the facts

- **arXiv link:** get title, authors, date and the full abstract from the API,
  not the HTML page (page summaries truncate the abstract):
  `curl -sS 'https://export.arxiv.org/api/query?id_list=<id>'` and read the
  `<entry>`'s `title`, `author/name`, `published`, `summary`. Use the
  unversioned id (`2611.21058`, not `2611.21058v1`).
- **Accepted paper:** ask for anything not given: venue, year/month, and a
  URL for the paper (DOI, publisher page, or a PDF).
- If the paper is already in `CV/mwh.bib` (e.g. a preprint now accepted),
  update that entry rather than adding a new one, and keep its key.

## 2. Write the mwh.bib entry

Match the neighbouring entries; read a few near the top of `CV/mwh.bib`.

- **Key:** first author's last name (lowercase) + 2-digit year + a short
  topic word: `ng26pbt`, `rafieian27cgrizz`, `chakarov25awsauth`.
- **Placement:** newest first, right after the `@string` block / among
  entries of the same year.
- **arXiv-only preprint:** `@techreport` with `institution = {CoRR}`,
  `number = {abs/<id>}`, `url = {https://arxiv.org/abs/<id>}`,
  `archivePrefix = {arXiv}`, `eprint = {<id>}`. These are listed in each
  year's "Technical Reports" subsection.
- **Conference paper:** `@inproceedings` with `booktitle = inproc # <abbrev>`
  using the `@string` abbreviations at the top of the file (add a new
  `@string` if the venue is missing). Journals: `@article`,
  `journal = <abbrev>`, plus volume/number when known.
- **Always:** `title`, `author` (full names joined with `and`), `abstract`
  (full text, in braces), `year`, `month` (bare `jan`..`dec`), `category`,
  and `url` when there is one. Brace-protect capitals in titles where needed
  (`{Dafny}`, `{Rust}`). Awards go in `note = {\textbf{Distinguished Paper}}`.
- **category:** exactly one of the names listed in `CV/html/gencatbib`
  (e.g. `Testing_and_Verification`, `Security`, `Static_Analysis`,
  `Quantum_Computation`, `Safe_Low-level_Programming`). Pick the best fit and
  say which you chose. A brand-new category needs the user's OK, an entry in
  that list, and a `CV/html/<Category>.desc` blurb.

`CV` is a git repo: `git -C CV diff` shows your bib change.

## 3. Regenerate the pages

    cd CV/html && ./updatebib

It ends with `html2md` output. Expect `new: <key>.md` (or `updated:` for an
existing entry) plus `updated: mwh.md` and/or `mwh-cat.md`. Anything else
unexpected (many updated pages, `stale:` pages) - stop and look before going
on. `stale:` pages are for entries removed/renamed in mwh.bib; delete them
from `content/papers/` only if the user confirms.

If `updatebib` fails with "command not found" for `bibtex2html`/`bib2bib`,
run `CV/build-bibtex2html` (see `CV/README.md`).

## 4. Add a News item

Prepend to `data/news.yaml` (newest first), dated the arXiv submission date
or the acceptance date. Follow existing wording:

- Preprint: `New paper: [Title](https://arxiv.org/abs/<id>) (with A, B, and C)`
- Accepted: `Paper [Title](/papers/<key>.html) (with A and B) to appear: [VENUE'YY](<conference url>)`

"with" lists the coauthors other than Mike, in paper order. Link a
coauthor's name to their homepage if an earlier news item already does
(grep `data/news.yaml`); don't search the web for new links.

## 5. Check and hand off

- Build: `hugo --destination <scratch dir>` must finish with no ERROR, and
  the new paper should appear in `papers/mwh.html` and `papers/mwh-cat.html`.
  Use the installed Hugo (0.148.2, matches CI); don't install another.
- Show the user: the bib entry, the news line, and `git status` of both
  repos. Mention `hugo server` for a preview at http://localhost:1313.
- Commit only when the user says so - in both repos (CV: the bib change;
  site: `content/papers/` + `data/news.yaml`). Pushing the site deploys it.

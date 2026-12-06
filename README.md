# Nilesh Shinde — academic website

Plain HTML + CSS. No build step. Hosted free on GitHub Pages.

## Put it online (one time, ~10 minutes)

1. Sign in to GitHub as **n-nshinde**.
2. Click **+ → New repository**. Name it exactly `n-nshinde.github.io`. Set it to **Public**. Click **Create repository**.
3. On the new repo page click **uploading an existing file**. Drag in everything inside this folder, including the `papers`, `images`, `syllabi` and `book` folders. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", Source = **Deploy from a branch**, Branch = **main**, folder **/ (root)**. Save.
5. After 1–2 minutes your site is live at **https://n-nshinde.github.io**.

## Files on the site

- **Photo:** `images/shinde.jpg`.
- **Home highlights:** text only, one short finding per paper (no figures, by choice).
- **Syllabus:** `syllabi/e340-syllabus.pdf`.
- **CV:** `cv.pdf`, linked from the Home page ("CV" button). Source: `~/Documents/_work_docs/cv/shinde-cv.tex` (kept outside this folder). Plain black-and-white economics style (modeled on Joseph Shapiro's CV). By choice it has no years for degrees, positions or student awards, and no phone, address, personal email, ORCID or Google Scholar.
- **Book sample:** `book/e340-book-chapter1-sample.pdf` (Chapter 1 of the E340 textbook draft, notes hidden). Rebuild from `E340_Textbook/build/sample_ch01/sample_ch01.tex`; the full draft is shared by email only.
- **Paper PDFs** live in `papers/`, named `venueYEAR-short-title.pdf` for published papers, `rr-short-title.pdf` for revise-and-resubmits and `wp-short-title.pdf` for working papers:

| Paper | File |
|---|---|
| JEEM 2025 — Beyond the Canopy | papers/jeem2025-beyond-the-canopy.pdf |
| PNAS 2023 — Collective Property Rights | papers/pnas2023-collective-property-rights.pdf |
| Health Affairs Scholar 2026 — Primary Care and Weather | papers/has2026-primary-care-weather.pdf |
| FPE 2024 — Tree Plantations in Sub-Saharan Africa | papers/fpe2024-tree-plantations.pdf |
| Book chapter 2022 — Tree Cover in Andhra Pradesh (published Routledge chapter, labelled "PDF") | papers/chapter2022-tree-cover-andhra-pradesh.pdf |
| R&R JDE — Unintended Benefits of Large Irrigation Projects (SSRN 5439837) | papers/rr-irrigation-groundwater-recharge.pdf |
| WP — Gross External Damages of Water Pollution | papers/wp-water-pollution-damages.pdf |
| WP — Clearing to Claim (RCI WP 14) | papers/wp-clearing-to-claim.pdf |
| WP — Local Governance in Brazil | papers/wp-local-governance-brazil.pdf |
| WP — Drought-Induced Deforestation | papers/wp-drought-deforestation.pdf |

Papers without a PDF show an "Email me for draft" link instead ("Email me for a copy" for the two non-open-access published papers). To post a draft later, put the PDF in `papers/` and change that link to `<a href="papers/wp-short-title.pdf">Working paper draft</a>`.

Each PDF must be under 25 MB to upload in the browser. Compress large PDFs before uploading (downsample images to ~150 dpi); the current files are all under 5 MB (the two newest were compressed to 150 dpi on 2026-10-27).

For published papers, check each journal's sharing policy: Elsevier (JEEM, Forest Policy and Economics) and Cambridge (EDE) usually allow only the accepted manuscript on a personal site. The "Downloaded from … Indiana University" stamps were removed from the PNAS and Health Affairs Scholar PDFs; strip them from any new library download before posting.

## Preview locally

Before uploading, open the local files in Chrome, e.g. `open -a "Google Chrome" teaching.html`; the links to the PDFs work locally.

## Update the live site

Upload the changed files with **Add file → Upload files** (same names replace the old ones), then wait 1–2 minutes and hard-refresh with **Cmd + Shift + R**.

**Waiting to upload (all local changes since the last upload, 2026-11-14 to 2026-12-06):**
- **DELETE on GitHub** (2026-12-06 minimalist redesign; copies are in `~/Documents/_work_docs/site-archive/`): `map.html`, `workshop.html`, `resources.html`, folder `data/`, and — if they were ever uploaded — `research-pilot.html`, `resources-pilot.html`, folders `slides/`, `images/highlights/`, `images/papers/`, and `papers/jeem2026-land-registration-conflict.pdf`, `papers/ede2026-snowpack-winter-wheat.pdf`
- `index.html` — menu is now Home · Research · Teaching; "Research overview" removed; "O'Neill profile" button removed; bio adds the Water Pollution Workshop and one line for students (Ph.D. admissions through O'Neill); Home highlights text only; "environmental and development economist"; irrigation highlight moved up; `style.css?v=13`
- `research.html` — same menu; `style.css?v=13`; Google Scholar line removed from intro; sorted by type (Journal Articles, Book Chapters, Working Papers); irrigation title, Hoque name, chapter "PDF" label; Agrarian Cost removed for now; "Under review" removed (only "Revise and resubmit" keeps a status); papers without a draft or submission removed (Forest Disease, Cassava, Tennessee soil, Save a Tree, Temperature Extremes — still in the CV under Work in Progress)
- `teaching.html` — same menu; Lecture Slides removed (2026-12-04); `style.css?v=13`
- `sitemap.xml` — only Home, Research, Teaching
- `style.css` — styles for the removed pages (Map, Students, highlight figures) deleted; version now v=13
- `cv.pdf` — corrected coauthor names, irrigation title, Agrarian Cost removed, Gong/Sant'Anna papers added; five papers moved to Work in Progress (2026-12-06)
- `papers/chapter2022-tree-cover-andhra-pradesh.pdf` — published Routledge chapter
- `README.md`

**Removed pages (2026-12-06), kept in `~/Documents/_work_docs/site-archive/`:** Map (`map-2026-12-06/`), Community and Students pages, pilots, slides, highlight figures and the two publisher PDFs (`removed-2026-12-06/`). A full copy of the site before the redesign is in `site-before-minimal-2026-12-06/`.

**To bring back "The Agrarian Cost of Groundwater Depletion in India"** (with Prashikdivya Gajbhiye and Matt Woerman; removed 2026-12-01): re-add the `<li>` in `research.html` (no status line, "Email me for draft" link), and the `\paper{…}` entry after the Tennessee soil paper in `shinde-cv.tex`. David A. Keiser may be added as a coauthor when it returns.

Clear this list once they are live.

Every page loads `style.css?v=13`. After changing `style.css`, bump the number (`?v=14`, …) in all three HTML files so browsers fetch the new styles.

## Edit later

On GitHub, open any file → pencil icon → edit → **Commit changes**. The site updates in about a minute.

- New paper: copy one `<li>` in the right section of `research.html` (Journal Articles, Book Chapters or Working Papers) and change the text. Show a status for working papers only if it is "Revise and resubmit at *Journal*"; do not write "Under review". Format: title, then "(with coauthors) Year. *Journal*, volume: pages." and the links. If it is recent, also consider a one-line finding under "Highlights from recent work" in `index.html`.
- New course: copy one `<article class="row">` in `teaching.html`.
- Lecture slides (not on the site since 2026-12-04; to bring them back, re-add a "Lecture Slides" section to `teaching.html`): in `~/Documents/_teaching/SPEA-E340/2027_1_Spring/01_lectures/E340_Spring_2027_Final_Slides/`, run `Rscript build_web_pdfs.R` (all decks, or e.g. `Rscript build_web_pdfs.R 04 19`), then `/opt/anaconda3/bin/python3 shrink_web_pdfs.py`. That writes the PDFs straight into `slides/` here. The web versions show each video as a clickable picture with its YouTube link, and draw graphs as vectors.
- Update the book sample: rebuild `E340_Textbook/build/sample_ch01/sample_ch01.tex` (latexmk, with `TEXINPUTS=style/vendor//:`), then copy the PDF to `book/e340-book-chapter1-sample.pdf`.
- Update the CV: edit `~/Documents/_work_docs/cv/shinde-cv.tex`, run `pdflatex shinde-cv.tex` there (or use Overleaf), copy `shinde-cv.pdf` here as `cv.pdf`, then upload `cv.pdf`. Keep paper titles and status the same as `research.html`.
- Coauthor names: copy them exactly as printed on the paper (e.g. "Mohammad Mainul Hoque", "Elaine L. Hill", "Isaiah Bryant-Sheth", "Danae Hernandez-Cortes"); for grants and unpublished work, check each person's own web page.
- Titles, coauthor order and years follow the journal record (Crossref/DOI) for published papers and the CV for working papers. Keep `index.html` and `research.html` consistent.

## Design

The look is deliberately simple: IBM Plex Sans, IU crimson links, one accent colour. A Joseph Shapiro-style theme (Georgia serif, black text, blue links, uppercase headings, indented coauthor/journal lines) was previewed on 2026-11-14 and not adopted for now; it is a ~60-line CSS override on `style.css` if you want it later.

## Repository visibility

GitHub Pages on the free plan needs a public repo. A private repo with a public site needs GitHub Pro. Everything in the repo is already public through the site, so keeping it public is fine.

## Optional: custom domain

Buy a domain (e.g., nileshshinde.com, ~$12/yr), then GitHub **Settings → Pages → Custom domain** and follow the DNS instructions shown there.

## Files

| File | Page |
|---|---|
| index.html | Home |
| cv.pdf | CV (linked from Home; built from `~/Documents/_work_docs/cv/shinde-cv.tex`) |
| research.html | Research: journal articles, book chapters, working papers |
| teaching.html | Teaching: E340 row (syllabus) + "Course Book" paragraph (Chapter 1 sample PDF in `book/`; full draft by email only) |
| style.css | All styling (IU crimson #990000 accent on white) |

## Sharing published papers

- **Open access (CC BY / CC BY-NC-ND):** post the publisher PDF, labelled "PDF (open access)". This covers PNAS 2023, Health Affairs Scholar 2026 and JEEM 2025.
- **Not open access (Elsevier JEEM 2027, Cambridge EDE 2026):** the site shows "Email me for a copy" + DOI (sending a copy to individual colleagues and students is allowed). Their publisher PDFs were moved out of the site folder (2026-12-06) because anything in this public repo can be downloaded by anyone. To post them properly, use your accepted manuscript (the final version after peer review, before typesetting) with a cover page, labelled "Author manuscript". For EDE you can also add a free Cambridge Core Share link (article page → Share).
- **Author manuscripts already posted:** FPE 2024. It has a cover page with the citation, DOI link and required licence text (Elsevier: CC BY-NC-ND 4.0). Add the same kind of cover page to future accepted manuscripts.
- **Routledge chapter:** `papers/chapter2022-tree-cover-andhra-pradesh.pdf` is the published (typeset) chapter, book pp. 154–180, labelled "PDF" — your choice (2026-11-14) over the accepted manuscript, which is kept at `~/Documents/_work_docs/chapter2022-tree-cover-andhra-pradesh-AAM.pdf`.
- **Working papers:** labelled "Working paper draft".

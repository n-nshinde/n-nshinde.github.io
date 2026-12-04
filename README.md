# Nilesh Shinde — academic website

Plain HTML + CSS. No build step. Hosted free on GitHub Pages.

## Put it online (one time, ~10 minutes)

1. Sign in to GitHub as **n-nshinde**.
2. Click **+ → New repository**. Name it exactly `n-nshinde.github.io`. Set it to **Public**. Click **Create repository**.
3. On the new repo page click **uploading an existing file**. Drag in everything inside this folder, including the `papers`, `images`, `syllabi`, `book` and `data` folders. Click **Commit changes**.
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
| JEEM 2027 — Land Registration and Conflict (publisher PDF, not linked) | papers/jeem2026-land-registration-conflict.pdf |
| EDE 2026 — Snowpack and Winter Wheat (publisher PDF, not linked) | papers/ede2026-snowpack-winter-wheat.pdf |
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

Before uploading, open the local files in Chrome, e.g. `open -a "Google Chrome" teaching.html`; the links to the PDFs work locally. A PDF can be opened at a given page with `open -a "Google Chrome" "file://$PWD/slides/e340-lecture-01.pdf#page=7"` (page 7 is a video slide).

## Update the live site

Upload the changed files with **Add file → Upload files** (same names replace the old ones), then wait 1–2 minutes and hard-refresh with **Cmd + Shift + R**.

**Waiting to upload (changed locally on 2026-11-14):**
- `index.html`, `style.css` (Home highlights are text only; do NOT upload `images/highlights/`)
- `research.html`, `map.html`, `teaching.html`, `workshop.html`, `resources.html` — `style.css?v=10`; irrigation title, Hoque name, chapter "PDF" label
- `cv.pdf` — corrected coauthor names, Matt Woerman on Agrarian Cost, irrigation title
- `papers/chapter2022-tree-cover-andhra-pradesh.pdf` — published Routledge chapter
- `README.md`

**Also waiting to upload (changed locally on 2026-11-18):**
- `resources.html` — new Students page: general advice ("Plan your path"), "Research with me" at the end, steps 5–6, The Remix, Chernozhukov book, Data Science for Public Policy
- `style.css` — new "Students page" styles at the end (cache number now `?v=12`)
- `index.html`, `research.html`, `map.html`, `teaching.html`, `workshop.html` — only the `style.css?v=12` change

**Also waiting to upload (changed locally on 2026-11-20):**
- `teaching.html` — new "Lecture Slides" section (28 PDFs) and a "Slides" link on the E340 row
- folder `slides/` — `e340-lecture-01.pdf` … `e340-lecture-29.pdf` (no 17: midterm exam), about 48 MB in total. Upload the folder in two or three batches if GitHub's web upload complains.

**Also waiting to upload (changed locally on 2026-12-01):**
- `research.html`, `map.html`, `cv.pdf` — "The Agrarian Cost of Groundwater Depletion in India" (with Prashikdivya Gajbhiye and Matt Woerman) removed for now from the Research page, the Research Map (India) and the CV. To bring it back, re-add the `<li>` in `research.html` (status "Under review", "Email me for draft" link), the `['Water', …]` line under India in `map.html`, and the `\paper{…}` entry after the Tennessee soil paper in `shinde-cv.tex`. David A. Keiser may be added as a coauthor when it returns.

**Also waiting to upload (changed locally on 2026-12-04):**
- `research.html`, `map.html`, `cv.pdf` — two new working papers (with Tengda Gong and Hugo Sant'Anna), "Email me for draft" links: "Save a Tree, Lose a Job? Green Credit Conditionality and Formal Employment in the Brazilian Amazon" and "Temperature Extremes, Mortality, and Adaptation in Brazil". Both added under Brazil on the Research Map and to the CV. Also upload `README.md`.

Not for upload (local only): `research-pilot.html` (4-paper text-summary pilot for the Research page, not approved yet), `resources-pilot.html` (old Students draft, now out of date; safe to delete), folder `images/papers/`.

Clear this list once they are live.

Every page loads `style.css?v=12`. After changing `style.css`, bump the number (`?v=13`, …) in all six HTML files so browsers fetch the new styles.

## Edit later

On GitHub, open any file → pencil icon → edit → **Commit changes**. The site updates in about a minute.

- New paper: copy one `<li>` in `research.html` and change the text. Format: title, then "(with coauthors) Year. *Journal*, volume: pages." and the links. If it is recent, also update "Recent papers" in `index.html`.
- New course: copy one `<article class="row">` in `teaching.html`.
- Update the lecture slides: in `~/Documents/_teaching/SPEA-E340/2027_1_Spring/01_lectures/E340_Spring_2027_Final_Slides/`, run `Rscript build_web_pdfs.R` (all decks, or e.g. `Rscript build_web_pdfs.R 04 19`), then `/opt/anaconda3/bin/python3 shrink_web_pdfs.py`. That writes the PDFs straight into `slides/` here. The web versions show each video as a clickable picture with its YouTube link, and draw graphs as vectors.
- Update the book sample: rebuild `E340_Textbook/build/sample_ch01/sample_ch01.tex` (latexmk, with `TEXINPUTS=style/vendor//:`), then copy the PDF to `book/e340-book-chapter1-sample.pdf`.
- Update the CV: edit `~/Documents/_work_docs/cv/shinde-cv.tex`, run `pdflatex shinde-cv.tex` there (or use Overleaf), copy `shinde-cv.pdf` here as `cv.pdf`, then upload `cv.pdf`. Keep paper titles and status the same as `research.html`.
- New student resource: add an `<li>` to the right step (or under the right `<p class="sub">` group) in `resources.html`; check the link opens first. Use simple language and no contractions.
- Coauthor names: copy them exactly as printed on the paper (e.g. "Mohammad Mainul Hoque", "Elaine L. Hill", "Isaiah Bryant-Sheth", "Danae Hernandez-Cortes"); for grants and unpublished work, check each person's own web page.
- Titles, coauthor order and years follow the journal record (Crossref/DOI) for published papers and the CV for working papers. Keep `index.html` and `research.html` consistent.
- New paper also goes on the map: add a `['Topic', 'Title']` line under its country in the `REGIONS` list at the bottom of `map.html` (topics: Land, Forests, Water, Climate, Health, Pollution). A new country: add its 3-letter code to `REGIONS`.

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
| map.html | Research Map: world map with study countries shaded; clicking a country lists its papers with topic labels (uses data/countries.geojson, Natural Earth) |
| teaching.html | Teaching: E340 row (syllabus, slides) + "Lecture Slides" (28 PDFs in `slides/`, Spring 2027) + "Course Book" paragraph (Chapter 1 sample PDF in `book/`; full draft by email only) |
| workshop.html | Community: Social Cost of Water Pollution Workshop, Dhar India Studies Program, CLACS |
| resources.html | Students: general advice first, then a short note about working with me. Order: intro → "Plan your path" (two boxes: undergraduates, graduate students; `.tracks.two`) → "Getting started in research" (six steps that expand on click; each is a `<details>` block that starts with an "Undergraduates: … Graduate students: …" line, `<p class="lvl">`) → "Research with me" (short list for IU undergraduates, master's and Ph.D. students, plus one email line). Steps: 1 Start with a question, 2 Learn causal inference (The Remix, Chernozhukov et al. book), 3 Build your coding skills, 4 Work with spatial, satellite and survey data (sub-groups `<p class="sub">`), 5 Learn the physical side, 6 Write, share and reproduce. Writing rules: simple language, no contractions; Ph.D. applicants are pointed to O'Neill admissions, not asked to email. Styles: "Students page" block at the end of `style.css`. |
| style.css | All styling (IU crimson #990000 accent on white) |
| data/countries.geojson | Country outlines for the Research Map (Natural Earth, public domain) |

## Sharing published papers

- **Open access (CC BY / CC BY-NC-ND):** post the publisher PDF, labelled "PDF (open access)". This covers PNAS 2023, Health Affairs Scholar 2026 and JEEM 2025.
- **Not open access (Elsevier JEEM 2027, Cambridge EDE 2026):** the site shows "Email me for a copy" + DOI (sending a copy to individual colleagues and students is allowed). Their publisher PDFs are in `papers/` for your own reference but are not linked; anything uploaded to this public repo can be downloaded by anyone, so leave them out of uploads to keep them private. To post them properly, use your accepted manuscript (the final version after peer review, before typesetting) with a cover page, labelled "Author manuscript". For EDE you can also add a free Cambridge Core Share link (article page → Share).
- **Author manuscripts already posted:** FPE 2024. It has a cover page with the citation, DOI link and required licence text (Elsevier: CC BY-NC-ND 4.0). Add the same kind of cover page to future accepted manuscripts.
- **Routledge chapter:** `papers/chapter2022-tree-cover-andhra-pradesh.pdf` is the published (typeset) chapter, book pp. 154–180, labelled "PDF" — your choice (2026-11-14) over the accepted manuscript, which is kept at `~/Documents/_work_docs/chapter2022-tree-cover-andhra-pradesh-AAM.pdf`.
- **Working papers:** labelled "Working paper draft".

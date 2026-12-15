# Nilesh Shinde — academic website

Plain HTML + CSS. No build step. Hosted free on GitHub Pages at **https://n-nshinde.github.io**.

The site is deliberately minimal (redesigned 2026-12-06): three pages — **Home · Research · Teaching** — plus the CV.

## Files

| File | What it is |
|---|---|
| `index.html` | Home: photo, short bio (incl. the Water Pollution Workshop and one line for students), buttons CV · Google Scholar · ORCID, then "Highlights from recent work" (one-line findings, text only) |
| `research.html` | Research: Journal Articles, Book Chapters, Working Papers |
| `teaching.html` | Teaching: E340 (syllabus) + "Course Book" (Chapter 1 sample; full draft by email) |
| `style.css` | All styling (IBM Plex Sans, IU crimson #990000 as the only accent). Loaded as `style.css?v=13` |
| `cv.pdf` | CV. Source: `~/Documents/_work_docs/cv/shinde-cv.tex` (kept outside this folder) |
| `images/shinde.jpg` | Photo |
| `papers/` | Paper PDFs (table below) |
| `syllabi/e340-syllabus.pdf` | Syllabus (plain black and white, no dates or contact details) |
| `book/e340-book-chapter1-sample.pdf` | Book sample, Chapter 1 |
| `checkin/index.html` | E340 check-in: forwards the QR codes on the slides to the Shiny class app (not linked from the menu; keep it) |
| `sitemap.xml`, `robots.txt`, `googlec304dff5b154af68.html` | Search engines (the last one is Google's site check; keep it) |

### Paper PDFs

Named `venueYEAR-short-title.pdf` (published), `rr-short-title.pdf` (revise and resubmit), `wp-short-title.pdf` (working paper).

| Paper | File | Label on site |
|---|---|---|
| JEEM 2025 — Beyond the Canopy | papers/jeem2025-beyond-the-canopy.pdf | PDF (open access) |
| PNAS 2023 — Collective Property Rights | papers/pnas2023-collective-property-rights.pdf | PDF (open access) |
| Health Affairs Scholar 2026 — Primary Care and Weather | papers/has2026-primary-care-weather.pdf | PDF (open access) |
| FPE 2024 — Tree Plantations in Sub-Saharan Africa | papers/fpe2024-tree-plantations.pdf | Author manuscript |
| Book chapter 2022 — Tree Cover in Andhra Pradesh (published Routledge chapter) | papers/chapter2022-tree-cover-andhra-pradesh.pdf | PDF |
| R&R JDE — Unintended Benefits of Large Irrigation Projects (SSRN 5439837) | papers/rr-irrigation-groundwater-recharge.pdf | Working paper draft |
| WP — Gross External Damages of Water Pollution (NBER) | papers/wp-water-pollution-damages.pdf | Working paper draft |
| WP — Clearing to Claim (RCI WP 14) | papers/wp-clearing-to-claim.pdf | Working paper draft |
| WP — Local Governance in Brazil | papers/wp-local-governance-brazil.pdf | Working paper draft |
| WP — Drought-Induced Deforestation | papers/wp-drought-deforestation.pdf | Working paper draft |

JEEM 2027 (Land Registration) and EDE 2026 (Snowpack) are not open access: the site shows "Email me for a copy" + DOI. Two working papers have no posted draft and show "Email me for draft" (Groundwater command-and-control R&R; Thirteenth Month).

Each PDF must be under 25 MB to upload in the browser (current files are all under 5 MB; compress images to ~150 dpi if needed).

## Upload status

**Checked against the live site on 2026-12-15.** Everything else is already live, including the new `cv.pdf`.

1. **Upload** (Add file → Upload files; same names replace the old ones): `index.html` (consistent venue labels in Highlights), `README.md`.
2. **Delete on GitHub** (open file → ⋯ → Delete file → Commit): `workshop.html`, `resources.html`, `research-pilot.html`, `resources-pilot.html`, `papers/jeem2026-land-registration-conflict.pdf`, `papers/ede2026-snowpack-winter-wheat.pdf`. These are still public at their old addresses; the two publisher PDFs should not be posted.
3. Wait 1–2 minutes, open the site and hard-refresh (**Cmd + Shift + R**). The six deleted addresses should show 404.

Keep `checkin/` (E340 QR codes point to it). Clear this section once the site is live.

## Removed content (archived, not deleted)

Everything taken off the site is in `~/Documents/_work_docs/site-archive/`:

- `site-before-minimal-2026-12-06/` — full copy of the site before the 2026-12-06 redesign (Community and Students pages, Map, Research overview on Home, etc.)
- `map-2026-12-06/` — `map.html`, `data/countries.geojson`, `map-styles.css`
- `removed-2026-12-06/` — `workshop.html` (Community), `resources.html` (Students), the pilot pages, `slides/`, highlight figures, and the two non-open-access publisher PDFs

To restore a page: copy it back into this folder, add its link to the menu in all pages, add it to `sitemap.xml`, and restore its styles from the archived copy of `style.css`.

Papers not on the site (kept in the CV under Work in Progress): Forest Disease, Cassava, Tennessee soil, Save a Tree, Temperature Extremes. Move a paper to Working Papers once a draft exists or it is submitted. "The Agrarian Cost of Groundwater Depletion in India" (with Prashikdivya Gajbhiye and Matt Woerman) was removed 2026-12-01; David A. Keiser may be added as a coauthor if it returns.

## Edit later

On GitHub, open any file → pencil icon → edit → **Commit changes**. The site updates in about a minute. To preview locally first, open the file in Chrome (e.g. `open -a "Google Chrome" index.html`).

- **New paper:** copy one `<li>` in the right section of `research.html` and change the text. Format: title, then "(with coauthors) Year. *Journal*, volume: pages." and the links. Show a status for working papers only if it is "Revise and resubmit at *Journal*"; never "Under review". If it is recent, consider a one-line finding under "Highlights from recent work" in `index.html` (keep it to about five). Highlight labels use full names, no abbreviations: "*Journal Name*, Year" (published), "Series Working Paper N, Year" (working paper), "Revise and resubmit, *Journal*".
- **Post a draft:** put the PDF in `papers/` and change "Email me for draft" to `<a href="papers/wp-short-title.pdf">Working paper draft</a>`.
- **New course:** copy one `<article class="row">` in `teaching.html`.
- **Update the CV:** edit `~/Documents/_work_docs/cv/shinde-cv.tex`, run `latexmk -pdf shinde-cv.tex` there, copy `shinde-cv.pdf` here as `cv.pdf`, upload it. Keep paper titles and status the same as `research.html`. CV style: 11pt, four pages; grant lines "Funder, Grant type, Date (with coauthors)", no project titles; full names, with a short form in parentheses only if it is used again; no final periods on list lines.
- **Update the book sample:** rebuild `E340_Textbook/build/sample_ch01/sample_ch01.tex` (latexmk, with `TEXINPUTS=style/vendor//:`), then copy the PDF to `book/e340-book-chapter1-sample.pdf`.
- **After changing `style.css`:** bump `?v=13` to `?v=14` in all three HTML files so browsers fetch the new styles.
- **Names and titles:** copy coauthor names exactly as printed on the paper; published titles, years and volumes follow Crossref (DOI); working papers follow the CV. Keep `index.html` and `research.html` consistent.
- **Writing:** simple language, no contractions, no repeated text across pages.

## Sharing published papers

- **Open access** (PNAS 2023, Health Affairs Scholar 2026, JEEM 2025): publisher PDF, labelled "PDF (open access)". Strip any "Downloaded from … Indiana University" stamps from library downloads before posting.
- **Not open access** (Elsevier JEEM 2027, Cambridge EDE 2026): "Email me for a copy" + DOI. To post them, use the accepted manuscript (after peer review, before typesetting) with a cover page (citation, DOI, licence), labelled "Author manuscript". For EDE a free Cambridge Core Share link also works. Never upload the publisher PDFs: everything in this public repo can be downloaded.
- **FPE 2024:** accepted manuscript with cover page (Elsevier CC BY-NC-ND 4.0).
- **Routledge chapter:** the published chapter, labelled "PDF" (your choice, 2026-11-14). The accepted manuscript is at `~/Documents/_work_docs/chapter2022-tree-cover-andhra-pradesh-AAM.pdf`.

## Design

IBM Plex Sans, white background, IU crimson links, no boxes or figures. A Joseph Shapiro-style theme (Georgia serif, black text, blue links) was previewed 2026-11-14 and not adopted; it is a small CSS override if wanted later.

## Hosting notes

- GitHub Pages on the free plan needs a public repository; everything in it is downloadable.
- Custom domain (optional): buy one (~$12/yr), then GitHub **Settings → Pages → Custom domain** and follow the DNS instructions.

# Haifa Zhang — Academic Homepage

English academic homepage: https://zhanghaifa.github.io/

## Update

- Edit `profile.js` for the biography, advisors, and contact information.
- Edit `content.js` for publications, figure captions, and experimental results. Papers appear on the page in the order they are listed in this file; each needs a `date` such as `November 2026`, and may set `primaryClass` (default `cs.CV`) and, when `accepted` is true, a `venue`.
- For an accepted journal paper, set `venue` and list the journal authors in `authors`. If the linked preprint has different authors, set `preprintAuthors` to generate a separately labeled arXiv citation. Set `shortName` to feature the paper below the bio. Keep `date` as the arXiv posting month.
- For a published conference paper, keep `accepted` true and add `proceedings` with `booktitle`, `volume`, `pages`, and `doi` to show its publication status, link to the proceedings, and generate a conference citation. The arXiv and PDF links stay available.
- Add a `researchN` / `researchNText` pair in `content.js` to add a research interest. Use `researchNOutlook` for an optional second paragraph.
- Edit `styles.css` for the visual design.
- Run `node scripts/build.cjs` after changing any of these files or `site.js`.
- Commit the source files and the generated `index.html`, then push to `main`.

GitHub Pages serves the files at the repository root. No dependency installation or runtime server is needed. Keep this repository name and the homepage address unchanged so the printed QR code continues to work.

The page contains complete English text without JavaScript. JavaScript updates editable text and enables the figure viewer; the figure links and expandable paper explanations also have native HTML fallbacks. The generated page uses content-based asset versions to pick up updated styles and text.

## Paper figures and results

Figures come from the linked papers, and each result links to its source table. Keep the dataset, baseline, and evaluation conditions with the corresponding values. The original travel portrait is included as `portrait.jpg`.

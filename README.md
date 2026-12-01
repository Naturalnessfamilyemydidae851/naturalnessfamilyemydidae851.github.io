# Cory E. Goldstein — Academic Website

Static site (plain HTML, CSS, JavaScript). No build tools or paid services needed.

## Publish with GitHub Pages
1. Create a **public** repository named `YOUR-GITHUB-USERNAME.github.io`.
2. Choose **Add file → Upload files** and upload the *contents* of this folder (not the ZIP itself): `index.html`, `styles.css`, `script.js`, `README.md`, `.nojekyll`, and the `assets` folder. If your browser hides `.nojekyll`, it is optional.
3. Commit to `main`, then open **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/(root)`, and save.
4. After a minute or two the site is live at `https://YOUR-GITHUB-USERNAME.github.io/`.

## Updating
- Text, sections, links: edit `index.html`.
- Colours and fonts: edit the variables at the top of `styles.css`.
- Photos: replace files in `assets/img/` (keep the same names, or update the `<img>` tags).
- New CV: replace `assets/Goldstein-CV-December-2026.docx` (or change the link in `index.html`).

## Before publishing
- Publication titles link to a Google Scholar search, not to DOIs, because DOIs were not in the CV. Replace any link with a DOI URL if you prefer.
- The page shows your work email only. Your phone number and personal email from the CV are not shown.
- Co-supervised students are named, as in your CV. Remove them from the Teaching section if you prefer.
- The CV is downloadable from the site. Remove the download buttons and the file in `assets/` if you do not want that.

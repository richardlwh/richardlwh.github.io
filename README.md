# richardlwh.github.io

Personal website, served by GitHub Pages from the `main` branch. Plain HTML and CSS, no build step.

## Editing

- `index.html`: home page (photo, bio, contact, follow links).
- `research.html`: papers.
- `cv.html`: shows and links `assets/cv.pdf`; replace that file to update the CV.
- `style.css`: layout and colors (light and dark).
- `assets/`: `photo.jpg`, `cv.pdf`, paper PDFs. `photo.png` and `bio.rtf` are local source files and are not published.

The header and footer are repeated in each page, so a new nav item has to be added to all three.
Search for `PLACEHOLDER` to find spots still to fill in.

Publish with `git add -A && git commit -m "Update" && git push`; the site refreshes within a minute or two.

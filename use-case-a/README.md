# GWM as an Agentic Tool: Response-Spectrum Matching from a Phone

Work by Jiro Muse, guided and reviewed by Jinsuo Nie.

Independent technical note on GWM (Greedy Wavelet Method) operated through a personal AI agent accessible from a phone — use case A,
`R = R(L(S))`: establishing the tool on Linux, RSN9 validation, and LS/R
results for the top-10 shape-ranked seeds, 10 random seeds, and 10
Function-B design-ensemble cases. The note is self-contained and does not assume familiarity with any accompanying announcement. PSD conformance and use case B are outside its scope.

This folder is ready for GitHub Pages as-is:

- `index.html` — the page (inline CSS, system fonts, no JavaScript,
  no external dependencies; the only external links are ordinary hyperlinks
  to the GWM repository and the GWM introduction page)
- `assets/` — the 31 figures, referenced by relative paths
  (`assets/...`), so the page works at any repository name or subfolder
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Option 1: new repository (own link)

1. On GitHub, create a public repository, for example `GWM-Use-Case-A`.
2. Upload the **contents** of this folder (`index.html`, `assets/`,
   `.nojekyll`, and this `README.md`) to the repository root — not the
   folder itself. Drag-and-drop upload in the web UI works; keep the
   `assets` folder structure intact.
3. In the repository, open **Settings → Pages**, set
   **Source: Deploy from a branch**, branch `main`, folder `/ (root)`,
   and save.
4. After a minute or two the page is live at
   `https://ronaldnie.github.io/GWM-Use-Case-A/`
   (the path is case-sensitive and must match the repository name exactly).

## Option 2: subfolder of the existing introduction site

1. In the `GWM-Introduction` repository, create a folder, for example
   `use-case-a/`.
2. Upload `index.html`, `assets/`, and `.nojekyll` into that folder.
3. The page is then live at
   `https://ronaldnie.github.io/GWM-Introduction/use-case-a/`
   with no Pages settings change.

## Editing later

Edit `index.html` directly (for example in Geany) and re-upload it;
figure files only need re-uploading if they change. Do not rename
`index.html` or the `assets` folder, or the relative figure links break.

Prepared in a personal capacity; the views expressed are those of Jinsuo Nie.

Math on the page is native MathML (no JavaScript or web fonts needed).
A single-file standalone version with all figures embedded is kept
alongside this bundle for direct clicking/sharing; for GitHub upload
use this folder/zip as before.
Figures use lazy loading with async decoding, explicit 2040x1258
dimensions, and content-visibility so offscreen figures do not
block first render; resolution is unchanged.
Random-number seed rule: every random draw uses weekend-date seed 20261219 (Saturday, December 19, 2026); random-seed selection and design-phase streams are initialized separately with that seed.

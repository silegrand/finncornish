# Finn Cornish — portfolio site

A single-page portfolio. `index.html` is self-contained: fonts, styles and page code
are all inlined, so there is no build step and no dependencies to install.

## Deploy on GitHub Pages

1. Create a new repository. If you want the site to live at
   `https://<your-username>.github.io`, name the repository exactly
   `<your-username>.github.io`. Any other name gives you
   `https://<your-username>.github.io/<repo-name>/`.
2. Upload the contents of this folder to the repository root:
   - `index.html`
   - `cv.pdf`
   - `.nojekyll`
3. In the repository, go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, set branch to `main` and
   folder to `/ (root)`, then **Save**.
5. Wait a minute or two and the URL appears at the top of that same Pages screen.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site. Must stay named `index.html` to be served as the home page. |
| `cv.pdf` | What the "Download CV" button downloads. Replace this file to update the CV — keep the filename. |
| `.nojekyll` | Tells GitHub not to run Jekyll over the files. Leave it alone. |

## Things to change before it goes live

- **`cv.pdf`** is the CV as supplied. Replace it with the latest version.
- **LinkedIn link** in the Contact section points at
  `linkedin.com/in/finn-cornish`. Correct it if the real profile URL differs.
- **Portfolio images** are placeholders: freely-licensed photographs standing in
  until real production stills exist. They load from Wikimedia Commons, so the
  page needs an internet connection to show them (fine for a hosted site).
  When you swap in real stills, put them in an `images/` folder next to
  `index.html` and the footer credit line can be deleted.
- **Vimeo / IMDb** chips in Contact are marked "soon" — replace with real links
  or delete them.

## Custom domain (optional)

Add a file named `CNAME` containing just the domain, e.g. `finncornish.com`,
then point a CNAME DNS record at `<your-username>.github.io`.

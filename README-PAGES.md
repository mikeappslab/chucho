# Chucho product site (GitHub Pages)

Plain static pages — no build step, no JavaScript.

Files: `index.html` (product page), folder pages (`privacy/`, `terms/`,
`support/`), thin `*.html` redirects for old URLs, `style.css`, logo files,
`images/` (screenshots, `og-image.jpg` social preview) and `.nojekyll`
(tells GitHub Pages to serve the files as-is).

Search and AI files: `sitemap.xml`, `llms.txt` (plain-text summary for AI
assistants) and `robots.txt`. Crawlers only read `robots.txt` at the domain
root, so it has no effect under `/chucho/` or `/street-spanish-speak/`; copy
it to a `mikeappslab.github.io` repository or a custom domain to activate it.

When features, screenshots or the FAQ change, update the visible page, the
JSON-LD block in its `<head>`, `llms.txt`, and the `lastmod` dates in
`sitemap.xml` together.

Canonical URLs assume a future site at
`https://mikeappslab.github.io/chucho/`.

## Option A — publish from this repo

1. Push this repository to GitHub.
2. GitHub → **Settings → Pages**.
3. Source: **Deploy from a branch**, branch `main`, folder **`/docs`**. Save.
4. After a minute the site is live at
   `https://<username>.github.io/<repository>/`.

## Option B — a separate repo just for the site (recommended, like Bebito)

1. Create a repo, e.g. `mikeappslab/chucho`.
2. Copy the **contents** of this `docs/` folder into the repo root.
3. Settings → Pages → Deploy from a branch, branch `main`, folder **`/ (root)`**.
4. Site URL: `https://mikeappslab.github.io/chucho/`.

## Links for App Store Connect

Use these URLs in App Store Connect:

- Privacy Policy URL: `https://mikeappslab.github.io/chucho/privacy/`
- Terms of Use (EULA) URL: `https://mikeappslab.github.io/chucho/terms/`
- Support URL: `https://mikeappslab.github.io/chucho/support/`

## App Store product link (fill in)

The landing page CTA and JSON-LD use placeholders until you paste the live
product URL and Apple ID:

1. In `index.html`, replace `YOUR_APP_STORE_URL` on the Download CTA and in
   the JSON-LD `downloadUrl` field.
2. Uncomment the Smart App Banner meta and set `app-id=` to the numeric
   Apple ID (not the bundle ID).
3. Mirror the product URL in `llms.txt` (Platform line).

## Keeping the text in sync

The wording matches the in-app legal pages under `/legal/*`. If you change
one, change the other and update the "Last updated" / effective date.

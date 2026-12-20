# YSI — overview page

A single-page public overview of **YSI**, a desktop application for reinforced concrete
design and review to ACI 318-19, with loads, drift and stability to ASCE 7-22 and a live
read-only link to SAP2000 and ETABS.

The application source is in a private repository. This repository holds only the public
page.

## Publishing

1. Create a **public** repository named `ysi-app` under your GitHub account.
2. Put these files at its root (`index.html`, `img/`, `.nojekyll`, this README).
3. Commit and push.
4. On GitHub: **Settings → Pages → Build and deployment**, set *Source* to
   **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
5. After a minute or two the page is live at
   `https://<your-username>.github.io/ysi-app/`.

## Updating

Edit `index.html`, replace the screenshots in `img/`, commit and push. The page redeploys
on its own.

## Files

```
index.html      the whole page, styles included
img/beams.png       Beams module
img/footings.png    Foundations module
.nojekyll       tells GitHub Pages to serve the files as they are
```

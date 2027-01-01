# Spark Drawing QA - Pages

Static GitHub Pages site for **Spark Drawing QA** (checks and corrects many drawings at once in AutoCAD and Civil 3D 2022-2027).
No build step, no external resources (no CDN fonts or scripts).

Published at <https://braileee.github.io/Spark.DrawingQA.Pages/>

| URL | Origin |
|---|---|
| `/` (`index.html`) | hand-written product page, with the section `support` |
| `/help/` | generated from `docs/Help/index.html` of Spark.DrawingQA |
| `/privacy-policy.html` | generated from `docs/Help/PrivacyPolicy.html` |
| `/eula.html` | generated from `docs/EULA.txt` |
| `/subscribe.html` | hand-written; the *Subscribe* button of the app opens it. After publishing put the address of the listing into its link `id="store"` |

The form of the Autodesk store and the app use these addresses.

## Enable GitHub Pages

Settings > Pages > *Build and deployment* > Source: *Deploy from a branch* > Branch `main`, folder `/ (root)`.

## Update

In the Spark.DrawingQA checkout, after changing `docs/` or `store/`:

```
python tools/sync-pages.py ../Spark.DrawingQA.Pages
python ../Spark.DrawingQA.Pages/tools/check-links.py     # links, assets, well-formed HTML
```

then commit and push this repository.

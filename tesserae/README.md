# Tesserae web app (docs/)

Static site for GitHub Pages: no build step, no network requests, no account.

- `index.html` is the whole app. Fonts are local in `fonts/` (both SIL OFL; licenses included).
- Deploy: push this `docs/` folder, then Settings > Pages > Source: Deploy from a branch > `main` / `/docs`.
- Data lives in the browser's localStorage and exports as plain JSON (Export JSON).
- The Ask AI button only appears when the page runs inside Claude's viewer; on Pages it is hidden.
- Language skins are in the `T` object near the top of `index.html`. English is the author's; Spanish and Telugu are unreviewed drafts.

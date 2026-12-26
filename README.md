# Cyber ASCII Scorpion

An interactive, animated scorpion drawn entirely from ASCII glyphs on an HTML canvas.
Pure HTML + JavaScript: no build step, no dependencies, no server code.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app. **Must be named exactly `index.html`** (lowercase) so the web server finds it. |
| `favicon.svg` | Tab icon (also stops the browser asking for a missing `/favicon.ico`). |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are. |
| `README.md` | This file. |

## Why you got a 404

GitHub Pages opens `index.html` from the root of the published folder. The original file was
called `cyber_ascii_scorpion_v8.html`, so the site address had no page to load.

## Deploy on GitHub Pages

1. Put these files at the **root** of your repository (so `index.html` sits next to `README.md`,
   not inside another folder).
2. On GitHub open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose
   branch **main** and folder **/ (root)**, then **Save**.
4. Wait about a minute, then open `https://<your-username>.github.io/<repository-name>/`.

If it still shows 404, check that the filename is lowercase `index.html`, that Pages shows
"Your site is live", and that you are not opening the `github.com/...` page of the file instead of the
`github.io` address.

## Run it locally

Double-click `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Notes

- Sound starts after the first tap, click or key press (browsers block audio before that).
- The Content-Security-Policy in `index.html` blocks all network requests, so the app can never load
  anything from outside the folder.

# ✶ The Cabinet

A small shelf of hand-poured browser games. Each game is a single self-contained
HTML file — no build step, no dependencies, no accounts. Served straight from
GitHub Pages.

## Games

| Game | What it is | Path |
|------|------------|------|
| **Decant** | A liquid sorting puzzle — classic, hidden & daily modes, 6 difficulties | [`games/decant/`](games/decant/) |

## Run locally

Any static server works:

```sh
python3 -m http.server 8741
# → http://localhost:8741
```

## Add a game

1. Create `games/<slug>/index.html` — keep it self-contained (inline CSS/JS).
2. In the root `index.html`, copy the `<a class="card">` block on the shelf
   (there's a how-to comment right above it), point its `href` at
   `games/<slug>/`, and swap in your own art, title, and description.
3. Optional: link back to the shelf from your game's header with
   `<a href="../../">✶</a>`.

## Publish on GitHub Pages

1. Push this repo to GitHub.
2. On GitHub: **Settings → Pages → Build and deployment** — set **Source** to
   *Deploy from a branch*, pick `main` and `/ (root)`, save.
3. The site appears at `https://<user>.github.io/<repo>/` a minute later.

All links are relative, so it works under the repo subpath as-is.

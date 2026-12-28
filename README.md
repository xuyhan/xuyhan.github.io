# xuyhan.github.io

My personal website — live at **[han.wales](https://han.wales)** (also served at
`xuyhan.github.io`). Plain HTML/CSS/JS: no build step, no dependencies, no framework.

Quiet, minimalist styling: one self-hosted typeface (EB Garamond), a near-monochrome
palette, and restrained links. The colour theme follows the visitor's OS by default,
with a small top-right toggle to override it (choice persisted in localStorage).
Responsive flexbox layout that reflows on mobile.

## Layout

```
index.html        homepage — bio, links, portrait, selected work
cv.html           web CV (linked from the header; no PDF is published)
patterns.html     generative sketches
stylesheet.css    all styling — :root variables at the top; flip --font to change typeface
script.js         footer year
fonts/            EB Garamond woff2 — self-hosted variable font, latin subset
images/           portrait (one drawing per theme), link-preview photo, favicon
files/            ba-thesis.pdf, meng-thesis.pdf (linked from the CV)
CNAME             custom domain (han.wales)
.nojekyll         serve files as-is — no Jekyll build
```

## Edit

Everything is in `index.html`:

- **Work** — one `<li>` per entry: the title as a link, then where it appeared.
- **Portrait** — `images/portrait-dots.png` (light) and `images/portrait-dots-dark.png` (dark).
  Each is 9,800 dots placed by the golden angle, the same rule as the first sketch on the
  Patterns page, with each dot sized by the tone of a photo.
- **Colours / content width** — CSS variables at the top of `stylesheet.css`.

After changing `stylesheet.css` or `script.js`, raise the `?v=` number where the pages link to them.
Browsers keep those files for ten minutes, so without it a returning visitor gets the new page with
the old styles.

## Preview locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deploy

GitHub Pages serves the **`main`** branch (root). Push and the live site updates within a minute:

```bash
git add -A && git commit -m "…" && git push
```

Pages config: **Settings → Pages → Deploy from a branch → `main` / `(root)`.**

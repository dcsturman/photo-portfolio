# photos.sturman.org

Daniel Sturman's photography portfolio — a static site (plain HTML/CSS/JS, no
build step) hosted on GitHub Pages.

## Files

| File | What it is |
|------|------------|
| `index.html`  | Page structure |
| `styles.css`  | All styling |
| `app.js`      | The horizontal photo strip, full-size viewer, and statement overlay |
| `photos.js`   | **The control file** — photo order and captions |
| `photo-meta.js` | *Generated* — each photo's pixel dimensions, so the gallery can lay out before any image downloads. Don't hand-edit; run the prep script |
| `images/`     | The photographs |
| `CNAME`       | Custom domain for GitHub Pages (`photos.sturman.org`) |
| `.nojekyll`   | Tells GitHub Pages to serve files as-is (no Jekyll build) |

## Editing the gallery

Everything you'd normally change lives in `photos.js`:

- **Order** — photos run left to right in the order listed; move a line to
  reorder.
- **`caption`** — the text shown under each photo.

Drop new images into `images/`, then run:

```sh
./scripts/prep-photos.sh
```

It adds a skeleton line to the end of `photos.js` for each new photo (you
write the caption and move the line to where it belongs in the sequence), flags anything inconsistent, regenerates `photo-meta.js`,
and losslessly optimizes any oversized JPEGs. **Run it after adding photos** —
otherwise `photo-meta.js` is stale and the new photos briefly lay out at the
wrong aspect ratio before they load.

## Viewing photos

- The photos sit in one horizontal strip. **Swipe**, scroll, use the ← / →
  buttons or the arrow keys, or **click** a neighbouring photo to bring it to
  the centre.
- **Click the centred photo** (or press *Enter*) to see it full size. Arrow keys
  or swipes move through the sequence there too; click, or press *Esc*, to close.
- The URL tracks the current photo (`#4`), so you can link straight to one.

## Speed

The first few photos load immediately; the rest are lazy-loaded as they near
the screen. `photo-meta.js`
lets the page draw the correct layout before any photo has loaded.

## Editing the artist statement

The statement is in **`artist-statement.md`** and is loaded into the page at
runtime — edit that file (plain Markdown: blank line between paragraphs,
`*italic*`, `**bold**`, `# heading`). No need to touch `index.html`.

## Image export

Export photos for the web at a **fixed long edge of ~2048 px** (not a
percentage), **sRGB**, JPEG quality ~80. This keeps files small (~0.5 MB) and
the gallery fast.

## Local preview

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deployment

Hosted on GitHub Pages from the `main` branch. Pushing to `main` publishes the
site. The custom domain is configured via the `CNAME` file plus a DNS record
for `photos.sturman.org`.

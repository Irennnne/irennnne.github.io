# irennnne.github.io

Personal homepage of Jieming Yu (Irene): https://irennnne.github.io

Plain HTML and CSS with no build step. GitHub Pages serves the files as they are (`.nojekyll` turns Jekyll off).

```
index.html            the whole site, one page
404.html              shown for old or missing URLs
assets/css/site.css   styles and light/dark colour tokens
assets/img/           portrait, favicon, and paper figures (pubs/)
```

## Updating

- **News**: copy one `<li>` in the `#news` list, change the `<time>` and the text. Newest goes first.
- **Publication**: copy one `<li>` in `<ol class="pubs">`.
  - Venue tag: `<span class="venue is-pub">` is for published work (tinted). Use plain `<span class="venue">` for preprints.
  - Wrap your own name in `<span class="me">`. Use `<sup>*</sup>` for equal contribution and `<sup>†</sup>` for corresponding author.
  - Each link button is `<a class="btn" href="...">Label</a>`. An award is `<span class="badge">...</span>`.
  - Figure: put the paper's main figure in `assets/img/pubs/` (WebP or PNG, about 1200px wide, white background) and point the `<img>` inside `<button class="pub-fig">` at it. Clicking it opens a larger view.
- Change the "Last updated" line in the footer when you edit.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

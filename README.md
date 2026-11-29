# irennnne.github.io

Personal homepage of Jieming Yu (Irene): https://irennnne.github.io

Plain HTML and CSS with no build step. GitHub Pages serves the files as they are (`.nojekyll` turns Jekyll off).

```
index.html            the whole site, one page
404.html              shown for old or missing URLs
assets/css/site.css   styles and light/dark colour tokens
assets/img/           portrait and favicon
```

## Updating

- **News**: copy one `<li>` in the `#news` list, change the `<time>` and the text. Newest goes first.
- **Publication**: copy one `<li>` in `<ol class="pubs">`.
  - Venue box: `<div class="venue is-pub">` is for published work (tinted). Use plain `<div class="venue">` for preprints and work under review.
  - Wrap your own name in `<span class="me">`. Use `<sup>*</sup>` for equal contribution and `<sup>†</sup>` for corresponding author.
  - Each link button is `<a class="btn" href="...">Label</a>`. An award is `<span class="badge">...</span>`.
- **Code card**: copy one `<a class="repo">`. The star count loads live from GitHub and is hidden while it is 0.
- Change the "Last updated" line in the footer when you edit.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

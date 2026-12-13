# Personal publication site

Plain HTML and CSS. No build step, Jekyll, package manager or generated site framework.

## Local preview

```sh
python3 -m http.server 8000
```

Open http://localhost:8000.

## Publishing

Create a public GitHub repository named `soyrochus.github.io`. Push the contents of this directory to `main`. In Settings > Pages, choose Deploy from a branch, `main`, `/(root)` and Save. The expected site URL is https://soyrochus.github.io/.

## New articles

Place each self-contained HTML file in `articles/` and add a link or article card to `index.html`. The `.nojekyll` file disables Jekyll processing. The first article is preserved byte-for-byte from the original HTML. The homepage and article use Ubuntu through Google Fonts with system font fallbacks.

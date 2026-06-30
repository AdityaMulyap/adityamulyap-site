# adityamulyap.com — archived snapshot

This repository is an **archived static snapshot** of my personal website,
[adityamulyap.com](https://adityamulyap.com/).

- **Captured on:** 2026-06-30
- **Source:** https://adityamulyap.com/

The page is fully self-contained: the CSS and JavaScript are inlined in
`<style>`/`<script>` blocks and the hero image is embedded as a base64 data URI,
so `index.html` renders offline on its own. The only external dependency is the
Inter typeface, which is loaded at view time from the Google Fonts CDN; without a
network connection the page falls back to a system sans-serif.

## How it was captured

```sh
wget --mirror --convert-links --adjust-extension --page-requisites \
     --no-parent -e robots=off -P adityamulyap-site https://adityamulyap.com/
```

The mirror nested the output under an `adityamulyap.com/` subfolder, which was
flattened so that `index.html` sits at the repository root.

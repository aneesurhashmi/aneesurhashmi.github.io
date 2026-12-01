# aneesurhashmi.github.io

Personal website of Anees Hashmi. It's plain static HTML with no build step and no dependencies.

```
index.html        the whole site (styles and scripts inline)
img/              portrait + AnatomiX figure
anatomix/         AnatomiX project page (CVPR 2026 Findings)
files/resume.pdf  CV
.nojekyll         tells GitHub Pages to serve files as-is
```

**Preview locally:** `python3 -m http.server` then open http://localhost:8000

**Updating content:**
- News: add an `<li>` at the top of `#newsList`. Add the `hl` class to highlight it, or `old` to tuck it behind "Show earlier news".
- Publications: copy a `<li class="pub">` block into the right year group. `data-tags` drives the filter chips: `first`, `mllm`, `gen`, `eff`, `seg`.

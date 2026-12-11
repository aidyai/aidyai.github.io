# Idara Samuel Osu — Portfolio & Blog

Minimalist Jekyll-style personal site and blog using Tavus-inspired editorial typography (`Instrument Serif` + self-hosted `Inter` + `DM Mono`), warm paper ground (`#f6f5f1`), brighter 3-zone Bayer-dithered landscape/cloud textures, and full technical SEO.

## Structure & SEO Assets

- `index.html` — Single-column portfolio (`About Me`, `Experience`, `Projects & Open Source`, `What I Build`, `Blog`, `Education`, `Get in Touch`) with JSON-LD `ProfilePage` / `Person` / `SoftwareSourceCode` graph.
- `blog.html` — Jekyll-style post list linking to standalone articles in `posts/`.
- `posts/*.html` — Individual standalone blog post pages with `BlogPosting` Schema.org JSON-LD.
- `contact.html` — Contact and profile links (`ContactPage` Schema.org JSON-LD).
- `sitemap.xml`, `robots.txt`, `feed.xml`, `llms.txt` — Search-engine sitemap, crawler rules, RSS 2.0 feed, and AI-crawler index.
- `style.css` — Shared minimalist stylesheet with top, middle, and bottom Bayer-dithered layers (`assets/dither-top.png`, `assets/dither-mid.png`, `assets/dither-bottom.png`).

## Local Preview

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

# Portfolio site — deployment guide

Plain HTML/CSS, no build step, no framework. Fonts are self-hosted (Inter), so nothing depends on an external CDN.

## Before you publish

1. **Replace placeholder links** in `index.html`:
   - `mailto:email@example.com` → your real email (appears twice)
   - `https://github.com/yourhandle` → your GitHub
   - `https://linkedin.com/in/yourhandle` → your LinkedIn
2. **Add your résumé.** Export your final résumé (with real metrics, not the `[X]` placeholders) as a PDF, name it `resume.pdf`, and drop it in this same folder. The site already links to it.

## Deploy to GitHub Pages (yourname.github.io)

1. Create a new GitHub repo named exactly `yourusername.github.io` (replace with your actual GitHub username).
2. Push these files to the repo root:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/yourusername/yourusername.github.io.git
   git push -u origin main
   ```
3. In the repo settings → **Pages**, set the source to the `main` branch, root folder. (Often this is automatic for a `username.github.io` repo — GitHub serves it directly with no extra config.)
4. Your site will be live at `https://yourusername.github.io` within a minute or two.

## Local preview before deploying

From this folder, run:
```bash
python3 -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

## Files

- `index.html` — all page content and structure
- `style.css` — all styling
- `assets/fonts/` — self-hosted Inter font files (woff2)
- `resume.pdf` — **you need to add this** (see above)

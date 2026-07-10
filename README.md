# Portfolio site — deployment guide

Plain HTML/CSS, no build step, no framework. Fonts are self-hosted (Inter), so nothing depends on an external CDN.

## Before you publish

1. **Replace placeholder links.** Search `index.html` for these and swap in your real ones (each appears twice — hero and footer):
   - `mailto:email@example.com` → your real email
   - `https://github.com/yourhandle` → your GitHub profile URL
   - `https://linkedin.com/in/yourhandle` → your LinkedIn profile URL
2. **Set your real site URL.** Once you know your GitHub Pages URL, replace `https://yourusername.github.io/` in the `<meta property="og:url">` tag near the top of `index.html`. This is what makes link previews (LinkedIn, Slack, Twitter/X) show the right URL when someone pastes your link.
3. **Résumé is already included** as `resume.pdf` (converted from the PDF you uploaded). If you update your résumé later, just overwrite this file with the same name — the site already links to it from the hero and footer.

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
- `assets/og-card.png` — the image shown when your link is pasted into LinkedIn/Slack/X
- `favicon.svg` — the browser-tab icon (reuses the waveform mark from the hero)
- `resume.pdf` — your résumé, already included

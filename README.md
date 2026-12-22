# Artiano

One-page site for the Artiano creative agency. Static HTML, no build step. English by default, Arabic (RTL) from the header button.

- Edit work links, videos and social links at the top of the `<script>` in `index.html` (`WORK` and `SOCIALS`).
- Work preview videos live in `assets/work/` (`yusef.mp4`, `abdelaziz.mp4`, `pixelelectro.mp4`, `ahmed.mp4`).

## Deploy
- GitHub: `git init -b main && git add -A && git commit -m "Artiano site" && git remote add origin <repo-url> && git push -u origin main`
- Vercel: import the repo at vercel.com/new (framework preset "Other", no build command, output directory = root).

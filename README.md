# Yueee — Multi-page GitHub Pages starter

This repository contains a small static site under `docs/` intended for GitHub Pages. Pages included:
- `index.html` — Home
- `about.html` — About
- `projects.html` — Projects
- `contact.html` — Contact
- `styles.css` — Shared site styles

How to publish (quick):
1. Add/copy the `docs/` folder to the `main` branch of `https://github.com/Yueee77/Yueee`.
2. In the repo: Settings → Pages
   - Under "Source" choose: Branch `main` and folder `/docs`
   - Save; GitHub shows your site URL (usually `https://Yueee77.github.io/Yueee/`).
3. Wait a minute or two, then visit the URL.

Commands to add & push these files from your machine:
1. If you want to create a branch and open a PR:
   - git checkout -b add-pages
   - mkdir -p docs
   - (create the files in docs/ with the provided contents)
   - git add docs
   - git commit -m "Add multi-page site for GitHub Pages"
   - git push origin add-pages
   - Open a PR on GitHub and merge when ready.

2. If you prefer to push directly to main (make sure main is up-to-date):
   - git checkout main
   - git pull origin main
   - mkdir -p docs
   - (create the files in docs/ with the provided contents)
   - git add docs
   - git commit -m "Add multi-page site for GitHub Pages"
   - git push origin main

Notes:
- To use a custom domain, add `docs/CNAME` with your domain and set DNS appropriately.
- To collect contact form submissions without a mail client, use a form service (Netlify Forms, Formspree) and update the form action.

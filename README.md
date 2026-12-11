# charlesmarais – personal website

A plain HTML/CSS/JS site, with no build step and no dependencies.

## Preview locally
Open `index.html` in a browser, or in VS Code install the "Live Server" extension and click **Go Live**.

## Structure
- `index.html`: all page content (edit text here)
- `styles.css`: colours, fonts and layout (brand colours are at the top under `:root`)
- `script.js`: mobile menu, scroll animations, number count-up
- `assets/img/`: web-optimised photos
- `assets/docs/Charles-Marais-CV.pdf`: downloadable CV (references removed)

## Publish with GitHub Pages
1. Create a new repo on GitHub (e.g. `charlesmarais-website`) and push this folder.
2. In the repo, go to Settings → Pages → Source: "Deploy from a branch", choose `main` and `/ (root)`.
3. Your site goes live at `https://<username>.github.io/<repo>/`.
4. Custom domain: add it under Settings → Pages → Custom domain, then point your DNS at GitHub Pages.

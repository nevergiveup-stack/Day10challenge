# Day10 Challenge Landing Page

This repository contains a single-page landing experience for the Day10 Challenge. The page is ready to be published with GitHub Pages using the included deployment workflow.

## GitHub Pages deployment
- The workflow in `.github/workflows/deploy.yml` publishes the root of the repository to GitHub Pages when pushes land on the `work` branch (or when run manually).
- Make sure GitHub Pages is set to use GitHub Actions as the source in the repository settings.

## Local preview
Open `index.html` directly in your browser or serve the folder with any static file server, for example:

```bash
python -m http.server 8000
```

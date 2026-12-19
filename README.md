# Gideon Kofi Amo Appau — Academic Website

Personal academic website built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme, customized with a deep-teal palette.

## Edit content
- **Homepage / bio:** `_pages/about.md` (profile photo: `assets/img/profile.png`)
- **Projects:** `_projects/*.md` (listed on `_pages/projects.md`)
- **Publications / thesis:** `_bibliography/papers.bib`
- **CV:** `_data/cv.yml` and PDF at `assets/pdf/Appau_Gideon_CV.pdf`
- **Theme colors / fonts:** `_sass/_variables.scss`, `_sass/_themes.scss` (Roboto + Roboto Slab)

## Deploy (GitHub Pages via GitHub Actions)
1. Push the `main` branch to `Amo-Gideon/Amo-Gideon.github.io`.
2. In the GitHub repository, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The `.github/workflows/deploy.yml` workflow builds Jekyll (with ImageMagick for responsive images) and publishes to the `gh-pages` branch.

## Local preview (requires Ruby 3.3+ and ImageMagick)
```bash
bundle install
bundle exec jekyll serve
```

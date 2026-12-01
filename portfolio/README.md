# Personal portfolio website

Source code for my personal portfolio, built with [Quarto](https://quarto.org) and published with GitHub Pages.

- Live site: https://jihokim02.github.io
- Rendered HTML lives in `docs/` (GitHub Pages serves this folder).

## How to update

1. Install [R](https://cran.r-project.org/), [RStudio](https://posit.co/download/rstudio-desktop/), and [Quarto](https://quarto.org/docs/get-started/).
2. Open `portfolio.Rproj` in RStudio and edit the `.qmd` files.
3. Render the site from the RStudio **Build** tab (**Render Website**), or run `quarto render` in the terminal. The finished site is written to `docs/`.
4. Commit and push to GitHub.

## Project structure

| Path | What it is |
| --- | --- |
| `_quarto.yml` | Site settings: navbar, theme, output folder |
| `index.qmd` | About page (home page) |
| `projects.qmd` | Projects page |
| `files/resume.pdf` | Resume linked from the navbar |
| `images/profile.png` | Profile photo |
| `styles.css` | Small style tweaks |
| `docs/` | Rendered website (generated, do not edit by hand) |

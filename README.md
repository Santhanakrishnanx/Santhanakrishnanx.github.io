# santhanakrishnanx.github.io

Personal portfolio of **G Santhana Krishnan** (M.Tech, IIT Ropar), focused on HPC, GPU performance engineering and LLM-driven CUDA optimization.

Live site: https://santhanakrishnanx.github.io/

## Structure

```
index.html          single-page site
css/style.css       styles
js/main.js          nav, tabs, figure lightbox, scroll reveal
assets/img/         figures cropped from the MEP++ poster and the ICCMC 2025 paper
assets/docs/        résumé, CV, poster and paper PDFs
assets/favicon.svg
.nojekyll           serve files as-is (no Jekyll build)
```

## Run locally

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Push to `main`. GitHub Pages serves this repository at the URL above
(Settings → Pages → Source: *Deploy from a branch*, `main`, `/ (root)`).

To update the résumé, replace `assets/docs/Santhana-Krishnan-HPC-Resume.pdf` with a file of the same name.

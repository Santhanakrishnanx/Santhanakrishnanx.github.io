# G. Santhana Krishnan — HPC & GPU Computing Portfolio

A responsive, dark-themed static portfolio website focused on HPC, GPU computing, CUDA optimization, and AI systems.

## Preview locally

You can open `index.html` directly in a browser. For a local web server, run this from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Free hosting with GitHub Pages

1. Sign in to GitHub and create a **public** repository named `yourusername.github.io` (replace `yourusername` with your GitHub username).
2. Extract this ZIP file.
3. Upload the contents of the `hpc-portfolio` folder to the repository root. Make sure `index.html` is at the root, not inside another nested folder.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
6. After GitHub Pages finishes deploying, your site will be available at `https://yourusername.github.io`.

GitHub Pages is free for public repositories on GitHub Free. Hosting availability and terms are subject to GitHub's policies; no provider can promise lifetime service.

## Before publishing

- Confirm that all project descriptions and dates are current.
- Check the MEP++ GitHub URL and replace it if your preferred repository URL changes.
- Add a RA-Bench repository link when you have a public repository URL ready.
- Review the two resume PDFs. They are included in `assets/resumes/` and are downloadable from the website.
- The site intentionally omits your phone number; add it only if you want it publicly visible.

## Files

- `index.html` — page content and structure
- `styles.css` — responsive dark theme and layout
- `script.js` — mobile navigation and subtle scroll reveal
- `assets/resumes/HPC-Resume.pdf` — HPC-focused resume
- `assets/resumes/AI-Software-Resume.pdf` — AI/software-focused resume

## Research assets included

- `assets/research/mep-methodology-flowchart.png` — methodology flowchart extracted from the HIPC 2026 SRS poster.
- `assets/research/mep-results-panel.png` — results panel extracted from the same poster.
- `assets/research/MEP-Plus-Plus-HIPC-2026-SRS-Poster.pdf` — original poster PDF.
- `assets/research/ICCMC-2025-Fusion-Super-Resolution-Paper.pdf` — additional computer-vision publication PDF.

The MEP++ results are presented using the figures and labels reported in the poster. The ICCMC-2025 paper is listed separately as an additional publication, since it is a computer-vision paper rather than an HPC project.

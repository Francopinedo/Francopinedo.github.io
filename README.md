<div align="center">

# Franco Pinedo · Portfolio

**Software Engineer · DevOps** — PHP/Laravel, Python, CI/CD and security.

[![Live site](https://img.shields.io/badge/Live_site-francopinedo.github.io-9BE8C8?style=for-the-badge&logo=githubpages&logoColor=0B1210)](https://francopinedo.github.io)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-222?logo=github&logoColor=white)

</div>

My personal portfolio: a fast, single-file site (HTML, CSS and vanilla JavaScript) with no frameworks and no build step.

## Features

- **Bilingual (ES / EN):** the language is detected from the browser and remembered with `localStorage`.
- **Dark by default, light on demand:** theme built with CSS custom properties and a manual toggle that is saved between visits.
- **Career heatmap (2014–2026):** a GitHub-style grid built from my CV timeline. Dates come from my CV; the intensity of each square is an estimate.
- **Live GitHub activity:** the contributions grid appears automatically when `CONFIG.github` is set.
- **Projects with filters and detail modal:** public repositories link to their code; private work is shown with conceptual SVG illustrations that are clearly labeled as such.
- **Accessibility and SEO:** semantic landmarks, keyboard-navigable cards, native `<dialog>` modal, `prefers-reduced-motion` support, Open Graph tags and Schema.org `Person` JSON-LD.
- **Per-language CV download:** the button serves the Spanish or English PDF depending on the selected language.

## Project structure

```text
.
├── index.html                    # The whole site: HTML + CSS + JS
├── Franco_Pinedo_CV.pdf          # Spanish CV
├── Franco-Pinedo-Resume-EN.pdf   # English resume
├── images/                       # Optional project screenshots (proyecto-1.jpg, proyecto-8.jpg, ...)
└── README.md
```

## Customize

All personal data lives in the `CONFIG` object at the top of the script in `index.html`:

| Field | What it does |
|---|---|
| `email`, `linkedin`, `github` | Contact links. Setting `github` enables the live contributions grid |
| `cv.es`, `cv.en` | File names of the CV PDFs (must match exactly, including case) |
| `projects` | Demo and code links per project. Any value left as `"[COMPLETAR]"` is hidden |

To replace a project illustration with a real screenshot, add `images/proyecto-N.jpg` and set `isMockup: false` on that project. The image is shown automatically and the "conceptual illustration" label is removed.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server:

```bash
python -m http.server 8080
# then visit http://localhost:8080
```

## Deploy (GitHub Pages)

1. Name the repository `<your-username>.github.io` so the site is served from the root URL.
2. Push the files to the `main` branch.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
4. The site goes live at `https://<your-username>.github.io` within a couple of minutes.

## Notes

- Fonts (Inter and JetBrains Mono) load from Google Fonts. Everything else, including the technology icons, is embedded in the file.
- The optional GitHub contributions grid reads public data from a third-party API; if it is unavailable, that card simply stays hidden.

## Contact

[LinkedIn](https://linkedin.com/in/francopinedo23) · [francopinedo.dev@gmail.com](mailto:francopinedo.dev@gmail.com)

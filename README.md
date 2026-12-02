# Franco Pinedo — Portfolio

Personal portfolio for **Franco Pinedo** (Software Engineer · DevOps), built as a fast, zero-dependency, single-file web application.

## Features

- **Zero build step:** Pure HTML, CSS, and vanilla JavaScript in a single `index.html`.
- **Bilingual (ES / EN):** Full i18n support with `localStorage` persistence and browser language detection.
- **Dark / Light theme:** CSS custom properties with automatic preference detection and manual toggle.
- **Accessible & SEO-ready:** Semantic landmarks, keyboard-navigable project cards, native `<dialog>` modal, `prefers-reduced-motion` support, Open Graph tags, and Schema.org `Person` JSON-LD.
- **Interactive sections:**
  - Engineering pulse card & 2014–2026 career heatmap.
  - Optional live GitHub contributions grid (activated when `CONFIG.github` is set).
  - Filterable project showcase with custom inline SVG conceptual illustrations (and automatic fallback when real screenshots are added).

## Project Structure

```text
Portfolio/
├── index.html                    # Main portfolio (HTML + CSS + JS)
├── images/                       # (Optional) Project screenshots: proyecto-1.jpg ... proyecto-7.jpg
├── Franco_Pinedo_CV.pdf          # (Required if cv.es is set) Spanish CV
├── Franco-Pinedo-Resume-EN.pdf   # (Required if cv.en is set) English Resume
├── .gitignore
└── README.md
```

## Local Preview

Open `index.html` directly in your browser, or serve it locally with any static server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deployment (GitHub Pages)

1. Complete `CONFIG.github`, `CONFIG.projects`, and upload your CV PDFs (or set unused entries to `"[COMPLETAR]"`).
2. Push this repository to GitHub on the `main` branch.
3. Go to **Settings → Pages → Build and deployment**, select **Deploy from a branch**, and choose `main` / `/ (root)`.
4. Your portfolio will be live at `https://<your-github-username>.github.io/<repo-name>/`.

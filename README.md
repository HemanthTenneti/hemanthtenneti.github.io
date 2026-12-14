# Hemanth Tenneti — portfolio (v1)

The first version of my personal portfolio: a single scrolling page with an intro loader, an about section, a project grid and contact links. It has since been redesigned; this repo keeps the original.

## Features

- **Intro loader** animated with a GSAP timeline
- **Smooth scrolling** with Lenis, and scroll-driven reveals with GSAP ScrollTrigger
- **Project grid** with a modal for each project's links and assets. Projects are defined in one file, `src/lib/projects.js` (AdMiro, Vyapaar India, File Sorter, whtrapp and Customer Churn Prediction)
- **Resume and portfolio PDFs** served from `public/`
- **SEO:** metadata, Open Graph, `robots.txt`, `sitemap.xml`, web manifest and `llms.txt`
- **Switzer** variable font, self-hosted, with a warm dark palette and grain and glow textures

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router, Turbopack), React 19, JavaScript |
| Styling | Tailwind CSS 4 |
| Animation | GSAP (`@gsap/react`, ScrollTrigger), Lenis |

## Getting started

```bash
git clone https://github.com/HemanthTenneti/hemanthtenneti.github.io.git
cd hemanthtenneti.github.io
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server (Turbopack) |
| `npm run build` / `npm start` | Production build and server |
| `npm run lint` | Lint with ESLint |

## Project structure

```
src/
  app/
    page.js             hero, about, projects and contact sections
    layout.js           font, metadata and Open Graph
    components/         Loader, NavBar, ProjectsGrid, ProjectAssetModal
  lib/projects.js       project data
public/                 images, thumbnails, PDFs, sitemap and manifest
```

To change the projects, edit `src/lib/projects.js`.

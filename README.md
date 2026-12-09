# Abhishek Raj — Portfolio

Personal developer portfolio built with React 18, Vite 5, Three.js and Tailwind CSS 3. Features a sleek matte-black theme, high-contrast typography, interactive developer terminal, 3D scene, and showcases engineering builds.

🌐 **Live URL**: [https://abhishekraaj07.github.io](https://abhishekraaj07.github.io)

## 🛠️ Tech Stack

- **React 18** + **Vite 5** — component UI and build tooling (`vite build`, output in `dist/`)
- **Three.js** — interactive 3D scene (`Scene3D.jsx`, `Interactive3DViewer.jsx`)
- **Tailwind CSS 3** + PostCSS — utility styling
- **lucide-react**, `clsx`, `tailwind-merge` — icons and class utilities
- Pure Dark Palette: `#070709` matte-black with subtle grid and precision hairline borders
- Responsive & Accessible: WCAG AA contrast, fluid mobile layout
- Interactive Features: 1-click clipboard copy with feedback & live New Delhi (IST) clock

## Development

```bash
npm ci
npm run dev     # Vite dev server
npm run build   # vite build -> dist/
npm run preview # preview the production build
```

## Deployment

Deployed to GitHub Pages via GitHub Actions (`.github/workflows/deploy.yml`): on push to `main` the workflow runs `npm ci` and `npm run build`, uploads `dist/` as a Pages artifact, and deploys it. The committed `dist/` folder is not the deployment source — it is build output and is git-ignored.

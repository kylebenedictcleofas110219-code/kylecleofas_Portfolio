# Kyle Benedict B. Cleofas — Embedded Systems & Hardware Portfolio

A personal portfolio showcasing embedded systems, microcontroller prototypes, digital logic hardware, and robotics projects. Built with React, TypeScript, Vite, and Tailwind CSS.

## Requirements

- Node.js 20.19+ or 22.12+
- npm

## Run locally

```bash
npm install
npm run dev
```

Vite prints the local URL when the development server starts.

## Validate and build

```bash
npm run lint
npm run build
```

The production site is generated in `dist/`. It is intentionally excluded from Git; deploy that directory using your hosting provider's build/deploy integration.

## Project structure

- `src/components/` — portfolio sections and interactive UI
- `src/data/portfolioData.ts` — profile, project, and experience content
- `src/assets/images/` — project images
- `public/assets/` — static assets

## Upload to GitHub

Create an empty repository on GitHub, then run these commands from the project directory. Replace the URL with your repository's URL:

```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

Dependencies, build output, local environment files, and AI Studio working files are excluded by `.gitignore`. `.env.example` contains configuration notes only; no API keys are required.

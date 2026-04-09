# Step School

A Vite + React + TypeScript web application styled with Tailwind CSS and powered by shadcn-ui components.

## Overview

This repository contains a modern frontend app built with:

- Vite
- React 18
- TypeScript
- Tailwind CSS
- shadcn-ui / Radix UI primitives
- Material UI icons and React Query for data-driven UI

## Getting Started

Install dependencies and run the development server:

```bash
npm install
npm run dev
```

Open the app at `http://localhost:5173`.

## Build

Create an optimized production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## Deployment

This project includes a GitHub Pages deployment script:

```bash
npm run deploy
```

The `predeploy` script runs `npm run build` before publishing the `dist` folder.

## Repository Structure

Key source folders:

- `src/` — application source code
- `src/components/` — reusable UI components and page sections
- `src/pages/` — route pages and feature screens
- `public/` — static assets

## Notes

- `vite` is installed as a local dependency and used through npm scripts.
- The project uses `gh-pages` to publish the built site.

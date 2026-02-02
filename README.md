# jannigrabe.com

Personal developer portfolio built with **Astro** + **Tailwind CSS**.

## Features

- Minimal, responsive portfolio layout
- SEO: title/description, canonical, Open Graph + Twitter meta, JSON-LD (`Person` + `WebSite`)
- Automatic **light/dark** theme via `prefers-color-scheme`
- Social icons + calendar CTA

## Getting started

```sh
npm install
npm run dev
```

Then open:

- http://localhost:4321

## Build

```sh
npm run build
npm run preview
```

## Editing content

- Main page: `src/pages/index.astro`
- Site metadata + links: `src/consts.ts`
- Global layout (SEO + structure): `src/layouts/BaseLayout.astro`
- Global styling + theme variables: `src/styles/global.css`

## Assets

- Profile image (used on the homepage):
  - Source: `public/jan-niklas-grabe.jpg`
  - Optimized: `public/jan-niklas-grabe.webp`
- Favicons live in `public/` (`favicon.svg`, `favicon.ico`, `favicon.png`).

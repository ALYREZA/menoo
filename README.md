# Menoo

Landing website for Menoo — QR menu for cafes and restaurants inside Telegram.

## Tech Stack
- **Astro**: ^5.x
- **React**: ^19.x (via `@astrojs/react`)
- **Tailwind CSS**: ^4.x (Vite plugin, class-based dark mode)
- **Deployment**: Vercel (`@astrojs/vercel` adapter with web analytics enabled)

## Quick Start
```sh
pnpm install
pnpm dev
```
Dev server runs at `http://localhost:4321`.

## Scripts
- `pnpm dev`: Start the dev server
- `pnpm build`: Production build to `./dist`
- `pnpm preview`: Preview the production build
- `pnpm astro`: Run Astro CLI (e.g., `pnpm astro check`)

## Project Structure
```text
/
├── public/
│   └── favicon.svg
├── src/
│   ├── assets/
│   │   ├── astro.svg
│   │   └── background.svg
│   ├── components/
│   │   ├── BenefitsSection.astro
│   │   ├── ContactSection.astro
│   │   ├── DarkModeToggle.astro
│   │   ├── FeatureSection.astro
│   │   ├── Footer.astro
│   │   ├── Hero.astro
│   │   ├── InteractiveFeatures.astro
│   │   └── Welcome.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   └── index.astro
│   └── style/
│       └── global.css
├── astro.config.mjs
├── tailwind.config.js
└── package.json
```

## Notable Implementation Details
- **RTL + Persian**: The site uses `lang="fa"` and `dir="rtl"` in `src/layouts/Layout.astro` and the Vazirmatn font.
- **Dark mode**: Class-based dark mode (`html.dark`) with a `DarkModeToggle` component.
- **Styling**: Tailwind v4 via Vite plugin configured in `astro.config.mjs`.

## Deployment
This project is configured for Vercel via `@astrojs/vercel`. To deploy:
1. Push to a Git repository (e.g., GitHub).
2. Create a Vercel project and import the repo.
3. Framework preset: Astro; Build command: `pnpm build`; Output: `dist`.

## License
Proprietary. All rights reserved.

# Sankranti 2k27 — IIEST Shibpur

Official Next.js web application for the **Sankranti** college celebrations at **IIEST Shibpur**, rebuilt as a clean 2027 edition from the previous year's reference codebase (`Sankranti2k27-iiests`).

## Tech Stack

- **Framework:** Next.js 16 (App Router, Turbopack), React 19, TypeScript
- **Styling & Motion:** Tailwind CSS, `tailwindcss-animate`, PostCSS, Framer Motion
- **Icons & UI:** `lucide-react`, `@tabler/icons-react`, `clsx`, `tailwind-merge`
- **Analytics:** `@vercel/analytics`, `@vercel/speed-insights`

## Project Structure

- `app/` — App Router entry points and pages
  - `layout.tsx`, `globals.css`, `page.tsx` — Root layout, global styles, and landing page
  - `sankranti/page.tsx` — Sankranti celebrations page
  - `gallery/` — Photo gallery index, `data.ts`, `gallery.css`, and dynamic `[year]/[section]` (`page.tsx`, `GalleryClient.tsx`)
- `components/` — Feature and shared UI modules
  - `bhogi/` — `Hero.tsx`, `About.tsx`, `History.tsx`, `Event.tsx`, `Gallery.tsx`
  - `sankranti/page.tsx` — Sankranti component view
  - `ui/` — `navbar.tsx`, `footer.tsx`, `carousel.tsx`, `3d-card.tsx`, `Sparkles.tsx`, `DhotiMerchCard.tsx`, `FoodRegisCard.tsx`, `RampWalkCard.tsx`, `bhogi.css`
- `lib/utils.ts` — Shared helper utilities
- `public/` — Static assets (`LOGO.svg`, `bhogi/`, `decor/`, `galleryphotos/`, `sankranti/`)
- Root config — `next.config.ts`, `tailwind.config.ts`, `postcss.config.js`, `eslint.config.mjs`, `tsconfig.json`, `components.json`, `AGENTS.md`, `package.json`

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Run the development server:

```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

- `npm run dev` — Start local dev server with Turbopack
- `npm run build` — Build for production
- `npm run start` — Run the production server
- `npm run lint` — Run ESLint

## Notes for 2027 Updates

- Check `AGENTS.md` for any repo-specific agent or coding guidelines before editing components.
- Replace/add event photos, schedules, and registration links in `app/gallery/data.ts`, `public/`, and the `components/` cards as details are finalized.
- If deploying outside Vercel, review `@vercel/analytics` and `@vercel/speed-insights` usage in the root layout.

## Deployment

Deploy on [Vercel](https://vercel.com) or build with `npm run build` and `npm run start` for Node/reverse-proxy hosting.
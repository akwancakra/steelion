# Steelion - Tech Stack & Libraries

Dokumen ini merangkum stack project Steelion setelah inisialisasi.

## Core Stack

- SvelteKit 2
- Svelte 5
- TypeScript 5
- Vite 7
- Tailwind CSS 4 (`@tailwindcss/vite`)

## Runtime Scope

- Frontend-only landing page
- Belum ada backend route (`+server.ts`) atau `+page.server.ts`

## UI and Assets

- Main UI source: `src/lib/sections/*` (Svelte components per section)
- Legacy HTML archive: `src/lib/content/landing.html` dan `code.html`
- Fonts: Google Fonts (`Manrope`)
- Icons:
  - Google Material Icons
  - Font Awesome 6.4.0 (CDN)

## Styling Strategy

- Utility classes Tailwind di markup landing
- Design tokens global didefinisikan di `src/app.css`:
  - `primary`
  - `background-light` / `background-dark`
  - `surface-light` / `surface-dark`
  - `card-dark`
- Dark mode activated via class `dark` pada `<html>`

## Build and Dev Commands

- `npm run dev` -> local development
- `npm run check` -> type + Svelte check
- `npm run build` -> production build
- `npm run preview` -> preview build

## Key Dependencies

- `@sveltejs/kit`
- `@sveltejs/adapter-auto`
- `@tailwindcss/vite`
- `tailwindcss`
- `svelte`
- `typescript`
- `vite`



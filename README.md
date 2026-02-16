# Steelion Landing Page

Landing page industrial modern berbasis SvelteKit dengan arsitektur section-based, UI komponen reusable, animasi reveal per section, dan testimonial carousel.

## Overview

- Type: frontend-only landing page
- Framework: SvelteKit + Svelte 5
- Styling: Tailwind CSS 4
- Route utama: `src/routes/+page.svelte`
- Komposisi section: `src/lib/sections/*`
- Mode tema: light-only (dark mode dinonaktifkan untuk landing)

## Features

- Section modular (hero, stats, feature cards, services, expertise, global reach, testimonials, footer)
- Navbar interaktif:
  - transparan di top
  - glass effect saat scroll
  - hide/show berdasarkan arah scroll
  - menu dropdown untuk tablet/mobile
- Hero content custom + CTA input
- Animated counters pada section stats
- Reveal animation saat section pertama kali masuk viewport (once)
- Testimonial carousel (prev/next + autoplay)
- Semua image non-draggable secara global
- Asset gambar lokal dari `static/images`

## Tech Stack

- `@sveltejs/kit` (SvelteKit 2)
- `svelte` (Svelte 5)
- `vite`
- `tailwindcss` + `@tailwindcss/vite`
- `bits-ui` + komponen `shadcn-svelte` style di `src/lib/components/ui`
- `embla-carousel-svelte` untuk carousel

## Project Structure

```text
steelion/
├─ docs/
├─ static/
│  └─ images/
├─ src/
│  ├─ lib/
│  │  ├─ components/
│  │  │  ├─ ui/
│  │  │  ├─ AnimatedCounter.svelte
│  │  │  └─ SectionReveal.svelte
│  │  ├─ hooks/
│  │  ├─ content/
│  │  └─ sections/
│  │     ├─ LandingNavbar.svelte
│  │     ├─ LandingHero.svelte
│  │     ├─ LandingStats.svelte
│  │     ├─ LandingFeatureCards.svelte
│  │     ├─ LandingServicesGrid.svelte
│  │     ├─ LandingExpertise.svelte
│  │     ├─ LandingGlobalReach.svelte
│  │     ├─ LandingTestimonials.svelte
│  │     ├─ LandingFooterCta.svelte
│  │     └─ index.ts
│  ├─ routes/
│  │  ├─ +layout.svelte
│  │  └─ +page.svelte
│  ├─ app.css
│  └─ app.html
├─ package.json
└─ README.md
```

## Getting Started

### Prerequisites

- Node.js 20+ (LTS disarankan)
- npm 10+

### Install

```powershell
git clone https://github.com/akwancakra/steelion.git
cd steelion
npm install
```

### Development

```powershell
npm run dev
```

Default URL biasanya `http://localhost:5173` (atau port lain jika sedang terpakai).

### Type Check

```powershell
npm run check
```

### Production Build

```powershell
npm run build
npm run preview
```

## Available Scripts

- `npm run dev` - jalankan local dev server
- `npm run build` - build production
- `npm run preview` - preview hasil build
- `npm run check` - `svelte-check` + type validation
- `npm run check:watch` - check mode watch

## Content Editing Guide

### Update copy per section

Edit langsung file di `src/lib/sections/`:

- Hero: `src/lib/sections/LandingHero.svelte`
- Stats metric: `src/lib/sections/LandingStats.svelte`
- Feature cards: `src/lib/sections/LandingFeatureCards.svelte`
- Services: `src/lib/sections/LandingServicesGrid.svelte`
- Expertise accordion: `src/lib/sections/LandingExpertise.svelte`
- Global reach: `src/lib/sections/LandingGlobalReach.svelte`
- Testimonials: `src/lib/sections/LandingTestimonials.svelte`
- Footer: `src/lib/sections/LandingFooterCta.svelte`

### Update gambar

- Simpan gambar di `static/images`.
- Gunakan path publik: `/images/nama-file.ext`.
- Contoh yang sudah dipakai:
  - `/images/feature-discovery-audit.png`
  - `/images/feature-design-validation.png`
  - `/images/feature-launch-optimization.png`
  - `/images/expertise-line-engineering.png`
  - `/images/expertise-automation-architecture.png`
  - `/images/expertise-flow-fulfillment.png`

## Notes

- Dark mode untuk landing dinonaktifkan (light-only behavior).
- Komponen UI di `src/lib/components/ui` berisi banyak komponen reusable; tidak semuanya dipakai di landing saat ini.
- Beberapa warning non-blocking dari komponen shared bisa tetap muncul saat `npm run check`, namun build tetap sukses.

## Documentation Index

- Inisialisasi project: `docs/project-initialization.md`
- Struktur project: `docs/project-structure.md`
- Detail tech stack & library: `docs/tech-stack.md`

## Credits

- Nama: Akwan Cakra Tajimalela
- GitHub: https://github.com/akwancakra
- LinkedIn: https://www.linkedin.com/in/akwan-cakra-tajimalela
- Email: wanprojects20@gmail.com



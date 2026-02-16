# Steelion - Project Structure

## Current Structure

```text
steelion/
├─ docs/
│  ├─ project-initialization.md
│  ├─ project-structure.md
│  └─ tech-stack.md
├─ src/
│  ├─ lib/
│  │  ├─ components/
│  │  │  └─ landing/
│  │  │     ├─ LandingNavbar.svelte
│  │  │     ├─ LandingHero.svelte
│  │  │     ├─ LandingStats.svelte
│  │  │     ├─ LandingFeatureCards.svelte
│  │  │     ├─ LandingServicesGrid.svelte
│  │  │     ├─ LandingExpertise.svelte
│  │  │     ├─ LandingGlobalReach.svelte
│  │  │     ├─ LandingTestimonials.svelte
│  │  │     ├─ LandingFooterCta.svelte
│  │  │     └─ index.ts
│  │  └─ content/
│  │     └─ landing.html
│  ├─ routes/
│  │  ├─ +layout.svelte
│  │  └─ +page.svelte
│  ├─ app.css
│  ├─ app.d.ts
│  └─ app.html
├─ static/
├─ .gitignore
├─ code.html
├─ package.json
├─ screen.png
├─ svelte.config.js
├─ tsconfig.json
└─ vite.config.ts
```

## File Responsibility

- `src/routes/+page.svelte`
  - Landing page route (`/`) yang compose section component Svelte.

- `src/lib/sections/*`
  - Source utama UI landing per section (navbar, hero, stats, dst).

- `src/lib/content/landing.html`
  - Arsip HTML landing hasil adaptasi awal dari `code.html` (tidak dipakai runtime).

- `src/routes/+layout.svelte`
  - Layout global + metadata dasar.

- `src/app.css`
  - Global Tailwind import + theme token (warna, font) + custom CSS kecil.

- `src/app.html`
  - Template dokumen HTML (font links, icons, dark mode bootstrap script).

- `code.html`
  - Reference source awal sebelum migrasi ke komponen Svelte.

## Section Map Landing

Urutan section utama di landing:

1. Navbar
2. Hero
3. Stats
4. Feature cards
5. Services grid
6. Expertise section
7. Global reach section
8. Testimonials
9. Footer CTA



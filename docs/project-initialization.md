# Steelion - Project Initialization Guide

Dokumen ini menjelaskan cara inisialisasi dan menjalankan Steelion setelah dimigrasikan ke SvelteKit.

## 1. Prerequisites

- Node.js 20+ (disarankan LTS terbaru)
- npm 10+

## 2. Install Dependencies

```powershell
cd D:\Codingan\svelte\steelion
npm install
```

## 3. Run Development Server

```powershell
npm run dev
```

App akan berjalan di URL local (default Vite: `http://localhost:5173`).

## 4. Validation

Jalankan pengecekan type dan Svelte:

```powershell
npm run check
```

## 5. Build for Production

```powershell
npm run build
npm run preview
```

## 6. Where the Existing Landing Code Lives

- Original reference: `code.html`
- Markup aktif untuk app sekarang: `src/lib/content/landing.html`
- Route render: `src/routes/+page.svelte`

## 7. Notes

- Project ini difokuskan untuk **landing page only**.
- Tidak ada API/backend route pada tahap ini.
- Styling sudah dipindah ke Tailwind package-based setup (`@tailwindcss/vite`) lewat `src/app.css`.


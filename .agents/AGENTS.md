# AGENTS.md - Workspace Rules (react-movie-app)

Aturan spesifik repositori `react-movie-app` (CineGallery, React 19, TypeScript, Vite 8, Tailwind CSS v4, Clean Architecture). Seluruh standar umum rekayasa, alur Git, isolasi linter/formatter, keamanan, dan aktivasi skill (`react-guidelines`, `typescript-guidelines`, `impeccable`, `humanizer`, `architecture-decision-records`, `workspace-documentation`) diwarisi dari `AGENTS-GLOBAL.md`.

## 1. Arsitektur Lapisan (Clean Architecture)

- Batas ketergantungan wajib dijaga searah: `src/presentation/` memanggil use case pada `src/domain/`, sedangkan `src/domain/` hanya bergantung pada kontrak `MovieRepository` tanpa mengakses implementasi `src/data/` maupun klien API `src/core/`.
- Seluruh respons TMDB API wajib divalidasi dengan skema Zod (`src/data/schemas/`) sebelum dipetakan menjadi entitas domain (`src/data/mappers/`).
- Pengelolaan state server menggunakan TanStack Query v5, sedangkan state klien memakai Zustand dengan persistensi `localStorage` (`storageKey = 'movie-app-theme'` pada `src/core/providers/themeProvider.tsx` dipertahankan).

## 2. Konfigurasi Lingkungan & Publikasi

- Variabel lingkungan klien menggunakan `VITE_TMDB_READ_ACCESS_TOKEN` sesuai `.env.example`.
- Publikasi produksi berjalan ke Vercel (`vercel.json`) pada domain `https://cinematic-gallery.vercel.app`.

## 3. Dokumentasi & Verifikasi

- Berkas dokumentasi aktif proyek terdiri atas `docs/PRD.md`, `DEV_LOG.md`, dan catatan keputusan arsitektur di `docs/adr/adr-xxx-<slug>.md`.
- Validasi lokal wajib lulus sebelum penyerahan perubahan:

```bash
npm run lint
```

```bash
npx tsc --noEmit
```

```bash
npm run build
```

```bash
npm audit
```

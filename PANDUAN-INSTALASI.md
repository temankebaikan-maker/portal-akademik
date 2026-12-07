# Rapor Digital Offline — Paket Aplikasi Instalasi (Android, iOS, & Desktop)

Paket ini berisi aplikasi **Rapor Digital v10 (Edisi PWA / Installable App)** yang dapat diinstal langsung sebagai aplikasi mandiri di HP Android, iPhone/iPad (iOS), maupun Desktop (Windows, macOS, Linux) tanpa perlu diunduh berulang kali sebagai file mentah di pengelola file.

## Isi Paket
- `index.html` — Kode utama aplikasi Rapor Digital (sudah dilengkapi dukungan PWA & tombol **Instal Aplikasi**).
- `manifest.json` — Konfigurasi identitas aplikasi, tampilan layar penuh (`standalone`), dan ikon.
- `sw.js` — *Service Worker* untuk caching otomatis agar aplikasi dapat dibuka dan digunakan secara *offline* setelah diinstal.
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — Ikon resmi aplikasi untuk Android, iOS, dan Desktop.

## Cara Menjalankan & Menginstal ke Perangkat
1. **Unggah seluruh isi folder ini** ke layanan hosting gratis berbasis HTTPS (misalnya **GitHub Pages**, **Netlify**, **Vercel**, atau server lokal sekolah).
2. Buka tautan/URL aplikasi tersebut dari browser perangkat:
   - **Android (Chrome / Edge):** Ketuk tombol **Instal Aplikasi** di bagian atas aplikasi atau pilih menu browser (`⋮`) → **Instal aplikasi**.
   - **iPhone / iPad / iOS (Safari):** Ketuk tombol **Bagikan (Share)** → pilih **Tambah ke Layar Utama (Add to Home Screen)**.
   - **Desktop Windows / Mac (Chrome / Edge):** Klik tombol **Instal Aplikasi** di header aplikasi atau klik ikon **Instal** di bilah alamat browser.
3. Setelah terinstal, ikon **Rapor Digital** akan muncul di layar utama HP atau menu Start/Applications Desktop dan berjalan seperti aplikasi native meskipun tanpa koneksi internet.

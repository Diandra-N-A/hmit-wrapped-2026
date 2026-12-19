# HMIT ITS 2026 Wrapped — Annual Financial Audit Recap

Website interaktif bergaya **Wrapped / Recap (Framer-inspired, bilingual EN + ID)** untuk laporan audit keuangan tahunan **Himpunan Mahasiswa Teknologi Informasi ITS (HMIT ITS) — Kabinet Rangkai Asa 2026/2027** per 19 Desember 2026.

## Fitur Utama
- **Interactive Wrapped Story Mode (7 Slides):** Presentasi layar penuh ala Spotify/Instagram Wrapped lengkap dengan navigasi keyboard (`←` `→` `Esc`), swipe mobile, dan efek confetti.
- **Monthly Cashflow Rollercoaster:** Grafik interaktif pemasukan & pengeluaran Maret–Desember 2026 dengan toggle **Operasional Murni** vs **Semua Mutasi** dan inspektor cerita per bulan.
- **Department Spending Arena (8 Departemen):** Perbandingan total pencairan kas bruto vs porsi reimburse TU Birokrasi (Dagri #1 paling aktif hingga KWU #8 Rp0 burn + proyeksi cuan).
- **Top 3 MVP Talangan Hall of Fame:** Podium apresiasi fungsionaris penopang cashflow event dengan toggle **Overall Request Top 3** vs **Solo Personal Clutch** + Honorable Mentions.
- **Kas Bulanan Leaderboard (termasuk BPH):** Klasemen kepatuhan iuran kas 83 fungsionaris yang bisa diurutkan berdasarkan `% Kepatuhan`, `Total Rupiah`, atau `Lunas 11/11`, plus **Speedrun Lunas Squad**.
- **GoPay QRIS Breakdown & 2027 Legacy Cash Simulator:** Visualisasi 156 transaksi QRIS (19 Jun–18 Des) + simulator interaktif dana warisan Kabinet 2027/2028 (saldo riil + estimasi KWU Rp3,3 Jt + slider MEDFO + toggle cadangan 3 klaim panitia).
- **Level-Up Playbook 2027/2028:** 6 rekomendasi prioritas SOP keuangan berbasis temuan audit nyata.

## Cara Deploy ke GitHub Pages (3 Langkah)

Website ini **100% static HTML/CSS/JS** (tanpa build step, tanpa Node.js/npm).

### Opsi A — Via GitHub Web UI (Paling Cepat)
1. Buat repository baru di GitHub (mis. `hmit-wrapped-2026`, visibility **Public**).
2. Upload semua file di folder ini (`index.html`, `.nojekyll`, `README.md`) ke branch `main`.
3. Buka **Settings → Pages → Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` · folder `/ (root)` → klik **Save**.
4. Tunggu ~1 menit, lalu akses di `https://<username>.github.io/hmit-wrapped-2026/`.

### Opsi B — Via Git CLI
```bash
git init
git add .
git commit -m "Launch HMIT ITS 2026 Financial Wrapped"
git branch -M main
git remote add origin https://github.com/<username>/hmit-wrapped-2026.git
git push -u origin main
```
Lalu aktifkan GitHub Pages di **Settings → Pages → Branch `main` / `(root)`**.

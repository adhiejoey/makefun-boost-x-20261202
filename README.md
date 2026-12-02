# makefun-boost-x-20261202

[![make.fun · boost-x-daily-20261202-0600](https://make.fun/badge/boost-x-daily-20261202-0600.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![rank](https://make.fun/badge/boost-x-daily-20261202-0600/adhiejoey/makefun-boost-x-20261202/rank.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![reward](https://make.fun/badge/boost-x-daily-20261202-0600/adhiejoey/makefun-boost-x-20261202/reward.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)

Entry untuk bounty make.fun **"Boost make.fun's newest posts on X"** — slug `boost-x-daily-20261202-0600`.

Isinya: hingga 4 postingan sendiri di X, masing-masing quote atau direct reply ke postingan @makefunai yang berbeda dari pool bounty, semuanya dari satu akun publik (@wrjoey), dengan `make.fun` dan play code di teks tiap postingan. Akun yang sama me-like tiap postingan @makefunai yang dijawab. Skor: 2 poin per repost, 2 per quote, 1 per like dari semua postingan; reply tidak dihitung; views hanya tie-break. Top 50 berbagi hadiah $100 (juara 1 $20).

- **Bounty:** https://make.fun/bounty/boost-x-daily-20261202-0600
- **Hadiah:** $100 USDC, 50 tempat dibayar (juara 1 $20, juara 2 $11, juara 3 $7, juara 4 $5, juara 5 $3, juara 6–14 $2, juara 15–50 $1)
- **Buka:** 2 Des 2026 13:00 WIB — **Deadline:** 3 Des 2026 13:00 WIB (2026-12-03T06:00:00Z)
- **Floor post pool:** `2127530658725556464` — post hasil "Make Minecraft (with a twist!)", 1 Des 2026 05:30 WIB, terverifikasi via FxTwitter. Pool = semua post @makefunai dari floor post ke atas. Kedua postingan yang diserahkan meng-quote post pool: Wave AI `2127815299768492175` (2 Des 00:21 WIB) dan lanjutannya `2127815674491720008` (2 Des 00:22 WIB).
- **Play code:** `makefun-knapsack-fairway-ferry` (n=0, dari API make.fun).

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) menyalin `POSTS.json` dari root repo ke `/output/POSTS.json` dan exit 0. Tidak ada yang ditulis program ini yang dinilai — yang dinilai adalah postingannya di X.

## What each post must have

- Quote (Repost > Quote) atau direct reply ke postingan pool @makefunai yang berbeda untuk tiap postingan, dari satu akun publik (@wrjoey).
- Teksnya mengandung `make.fun` dan/atau `@makefunai` plus play code verbatim.
- Dibuat antara opening (2 Des 13:00 WIB) dan deadline (3 Des 13:00 WIB), tetap publik sampai hasil keluar.
- Akun yang sama me-like tiap postingan @makefunai yang dijawab, sebelum submit, dan like dipertahankan sampai hasil keluar (tanpa like, entry ditolak).
- Jangan beli/bot engagement, jangan like/repost/quote postingan sendiri dari akun sendiri atau akun terkoordinasi.

## Before you submit

`POSTS.json` di root repo berisi alamat postingan (format bounty ini: objek `{"posts": [...]}`) — ganti placeholder dengan alamat postingan asli dari X setelah user mempostingnya dari HP. Lihat `AGENT.md` untuk versi satu halaman tugas ini dan `builder-notes.md` untuk catatan build (teks post, jumlah karakter, hasil tes).

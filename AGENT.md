# Your job, in one page — Boost X daily 2 Des 2026

Bounty make.fun **"Boost make.fun's newest posts on X"**, slug `boost-x-daily-20261202-0600`, $100 USDC, top 50 dibayar (juara 1 $20). Buka 2 Des 2026 13:00 WIB, deadline 3 Des 2026 13:00 WIB. Repo: `adhiejoey/makefun-boost-x-20261202` (dibuat parent via browser, bukan builder ini).

## Aturan main

- Buat hingga 4 postingan sendiri di X, masing-masing quote (Repost > Quote) atau direct reply ke postingan @makefunai yang BERBEDA dari pool bounty, semuanya dari satu akun publik (@wrjoey).
- Pool = post @makefunai dari floor post ke atas; post baru @makefunai selama bounty buka otomatis masuk pool. Plain repost & reply @makefunai ke akun lain BUKAN pool.
- Floor post BELUM terverifikasi di run ini — target aman: quote HANYA post @makefunai yang dibuat setelah 2 Des 2026 13:00 WIB (cek jam post di profil @makefunai). JANGAN quote post lama sebelum opening.
- Tiap post mengandung `make.fun` dan/atau `@makefunai` plus play code verbatim. Play code di run ini masih placeholder `PLAY_CODE_HERE` — play code asli diisi setelah ada persetujuan pengguna.
- Akun yang sama me-like tiap postingan @makefunai yang dijawab, SEBELUM submit, dan like dipertahankan sampai hasil keluar. Tanpa like, entry ditolak.
- Skor: 2 poin per repost, 2 per quote, 1 per like dari semua postingan user; reply tidak dihitung; views hanya tie-break. Engagement = audience × konten berguna — makanya 2 post panjang yang berguna, bukan 15 one-liner generik.
- Jangan beli/bot engagement, jangan like/repost/quote postingan sendiri dari akun sendiri atau akun terkoordinasi.

## File entry

- `main.ts` (Node 22, stdlib only): menyalin `POSTS.json` dari root repo ke `MAKEFUN_OUTPUT_DIR`, exit 0.
- `POSTS.json`: format objek `{"posts": [...]}` — placeholder kosong di run ini; diisi link asli postingan user setelah mereka posting dari HP.
- `README.md`: 3 badge live make.fun + ringkasan aturan. `LICENSE`: MIT.

## Tes & submit

- Tes jalur server: `mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts` — harus exit 0 dan `out/POSTS.json` byte-identik (cek dengan `cmp`).
- Submit MENUNGGU link asli postingan user — jangan submit dari run ini. Jangan bayar entry fee, jangan fabrikasi engagement.

Lihat `builder-notes.md` untuk teks post, jumlah karakter, cara posting, dan hasil tes.

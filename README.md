# Nihongodayo · JLPT N1

Aplikasi hafalan dan kuis kosakata JLPT N1 (3.334 kata, 114 hari, 30 kata per hari).

## Isi repo
- `index.html` — aplikasi utama
- `vocab.js` — data kosakata (kanji, kana, arti)
- `sw.js` — cache offline (nama cache: `nihongodayo-n1-v6`)
- `manifest.json` — pengaturan install ke layar utama
- `icon.svg`, `icon-192.png`, `icon-512.png` — ikon aplikasi

## Upload ke GitHub
1. Ekstrak zip, buka folder `Nihongodayo-N1`.
2. Di repo `Nihongodayo-N1`: **Add file → Upload files**, seret **semua isi** folder (bukan folder induknya).
3. Jika muncul file dengan nama sama, pilih **Replace**. Semua file wajib diganti, terutama `sw.js`.
4. Commit ke branch `main`.
5. **Settings → Pages → Deploy from a branch → main / (root) → Save**.
6. Tunggu 1–2 menit, lalu buka `https://alditubagus.github.io/Nihongodayo-N1/`.

## Install di HP
- Android (Chrome): ⋮ → **Install app** atau **Tambahkan ke layar utama**.
- iPhone (Safari): ikon Bagikan → **Tambahkan ke Layar Utama**.

Jika tampilan masih lama: hapus data situs di browser, atau uninstall aplikasi lalu install ulang.

## Cara kerja
- Setiap set berisi 1000 kata, dibagi per 30 kata menjadi hari.
- Hari berikutnya terbuka setelah kuis 100 soal hari sebelumnya selesai.
- Kata yang salah di kuis masuk tab **Ulangi** dan dihapus setelah dijawab benar.

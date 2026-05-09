# CHANGELOG

History perubahan utama yang dilakukan ke website FEB UNIGA.

Format: tanggal — what — kenapa.

---

## 2026-05-09 — Manual translation system (replace Google Translate)
- **Apa**: Ganti widget Google Translate yang dipakai sebelumnya dengan **manual swap** berbasis attribute `data-en` di setiap elemen.
- **Kenapa**: Google Translate widget rate-limit (302 redirect ke `google.com/sorry`) bikin teks "putus-putus" pas user switch ke EN — beberapa section dapat translasi, sebagian enggak.
- **Detail**:
  - Tambah ~50 attribute `data-en="..."` di section homepage (hero, stats, prodi cards, footer custom, dll).
  - Replace fungsi `translateTo()` di JS jadi swap `innerHTML` berdasarkan `data-en`. Backup HTML asli di `data-id-html` untuk restore.
  - Tambah CSS override `body[data-feb-lang="en"] #main::before { content: "..." }` untuk pseudo-element "BERITA & KEGIATAN TERBARU".
  - Fix syntax error (stray `}`) yang sempat bikin JS error & toggle EN gak jalan sama sekali.
- **Hasil**: switch ID/EN sekarang instan & lengkap untuk semua section custom homepage.

## 2026-05-09 — Mobile header logo size + footer credit
- **Apa**:
  - Override CSS mobile: paksa logo header jadi `60×60px` (sebelumnya melar 331×331px karena CSS rule `height:auto` ngembang ke full container).
  - Tambah teks "Developed by weverx.com" di footer.
- **Kenapa**: User report logo raksasa di mobile + minta credit footer.

## 2026-05-08 — Custom domain feb.unigamalang.ac.id (tanpa www) + HTTPS
- **Apa**: Pindah custom domain dari `www.feb.unigamalang.ac.id` ke `feb.unigamalang.ac.id`. Aktifkan HTTPS + HTTPS Redirect.
- **Kenapa**: User minta bare domain (tanpa `www.`).
- **Issue yang ditemukan**: DNS punya typo 1 huruf di token verifikasi — `gv-zkgnmzjovvjrcf` (n) di DNS, tapi Blogger expect `gv-zkgmmzjovvjrcf` (m). Setelah dibetulin DNS-nya, Blogger save success.

## 2026-05-08 — Mobile responsive fix
- **Apa**: Setting Blogger "Choose Mobile Theme" → ubah dari **Default** ke **Custom**.
- **Kenapa**: Setting Default bikin Blogger pakai template legacy stripped untuk HP, jadi hilang semua custom CSS responsive.

---

## Template entry untuk update mendatang

Kalau kamu nambah perubahan, copy template ini:

```
## YYYY-MM-DD — [judul singkat]
- **Apa**: [perubahan apa]
- **Kenapa**: [reason]
- **Detail** (opsional): [step-by-step kalau penting]
- **Hasil**: [validation, ada test, screenshot, dll]
```

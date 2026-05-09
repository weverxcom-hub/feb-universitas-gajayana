# FEB UNIGA — Website Source Backup

Backup source theme & dokumentasi untuk **https://feb.unigamalang.ac.id**
(Blogger blog ID `4144729239265947589`).

> Dipakai sebagai **safety net**: kalau ada apa-apa dengan website
> (theme rusak, kena hack, ke-revert orang lain), kamu tinggal **paste ulang
> `theme.xml`** ke Blogger Theme Editor dan website kembali persis seperti
> kondisi sekarang.

---

## File yang ada di folder ini

| File | Apa | Kapan diedit |
|---|---|---|
| `theme.xml` | **Full Blogger theme XML** (semua HTML/CSS/JS yang menyusun layout). Ini source of truth. | Tiap kali kamu mau ubah layout / teks homepage / styling. |
| `README.md` | Dokumen ini (start here). | — |
| `WHAT-IS-DONE.md` | Status: apa yang sudah selesai, apa yang belum, ide pengembangan. | Update tiap habis revisi besar. |
| `CHEATSHEET.md` | Panduan singkat edit hal-hal umum (ganti logo, ubah teks, tambah link, dst). | — |
| `CHANGELOG.md` | History perubahan yang sudah dilakukan. | Tambah entry tiap edit besar. |
| `BLOGGER-WORKFLOW.md` | Langkah-langkah teknis: cara apply theme, cara backup, cara revert, cara DNS. | — |

---

## TL;DR — workflow standar kamu

1. **Mau edit teks/layout** → buka `theme.xml`, cari teks yang mau diubah, edit, save.
   Lihat **CHEATSHEET.md** untuk lokasi field-field umum.
2. **Apply ke Blogger:**
   - Login ke https://www.blogger.com (akun yang sama dengan blog ini)
   - Pilih blog **FEB Universitas Gajayana**
   - Theme → tombol panah ke bawah di samping "Customize" → **Edit HTML**
   - Editor pakai CodeMirror — klik di area editor, **Ctrl+A** (Select All), **Delete**, lalu **Ctrl+V** paste isi `theme.xml` yang sudah kamu edit
   - Klik **SAVE** (kanan atas)
   - Tunggu ~5 detik → buka https://feb.unigamalang.ac.id di tab incognito untuk cek hasil
3. **Sebelum apply theme baru, BACKUP dulu yang lama:**
   - Theme → titik tiga (⋮) → **Backup**, atau
   - Theme → Edit HTML → Ctrl+A, Ctrl+C, paste ke file baru `theme-backup-YYYYMMDD.xml`
   - Commit ke repo (`git add . && git commit -m "backup before edit"`)
4. **Kalau hasilnya rusak:** paste ulang `theme.xml` versi terakhir yang work dari folder ini → SAVE.

---

## Yang HARUS kamu tahu sebelum edit

### Aturan #1: Selalu backup dulu sebelum SAVE theme baru
Blogger TIDAK punya undo theme. Sekali SAVE theme yang rusak, kalau kamu
gak punya backup, theme lama hilang. **Selalu** Ctrl+A → Ctrl+C isi editor
sekarang → paste ke file baru sebelum kamu replace dengan versi baru.

### Aturan #2: Theme XML itu HTML+CSS+JS yang dibungkus XML
File ini punya:
- `<b:skin>...</b:skin>` — semua CSS template
- `<b:section>...</b:section>` — area widget Blogger (sidebar, header, dll)
- `<b:widget>...</b:widget>` — komponen (menu, posts list, dll)
- `<b:widget id="HTML20"...>` — **ini widget custom kita** yang isi homepage
  (hero, stats, prodi cards, footer custom, language toggle).
  **Hampir semua edit homepage = edit widget HTML20.**

### Aturan #3: Bahasa ganda pakai `data-en` attribute
Setiap teks Indonesia di homepage punya pasangan English-nya di attribute
`data-en="..."`. Contoh:

```html
<h2 class="feb-hero-eyebrow" data-en="Welcome to FEB UNIGA">Selamat Datang di FEB UNIGA</h2>
```

- Teks **antara tag** (`Selamat Datang di FEB UNIGA`) = bahasa **Indonesia** (default).
- Attribute `data-en="..."` = bahasa **Inggris**.
- JS akan swap innerHTML berdasarkan tombol di pojok kanan atas (ID/EN).

**Saat kamu edit teks Indonesia, JANGAN LUPA edit juga `data-en` yang sepasang**,
kalau enggak versi EN tetap pakai teks lama atau jadi gak konsisten.

### Aturan #4: Hati-hati karakter spesial di XML
- `&` harus jadi `&amp;`
- `<` harus jadi `&lt;`
- `>` harus jadi `&gt;`
- Quote ganda di attribute pakai `&quot;` atau pakai single quote `'`
- Contoh dari theme kita: `data-en="Vision &amp; Mission"` (bukan `&`).

Editor Blogger BIASANYA validasi XML — kalau ada karakter yang salah, dia
akan tolak save dengan error yang menyebut line number.

### Aturan #5: Custom domain itu sudah saved permanent
- Domain `feb.unigamalang.ac.id` sudah ter-set di Blogger settings
- DNS di Jagoan Hosting:
  - `feb` CNAME → `ghs.google.com.`
  - `jidcqzgzmlpn` CNAME → `gv-zkgmmzjovvjrcf.dv.googlehosted.com.` (verification token)
  - **JANGAN HAPUS** dua record di atas — kalau kehapus, blog hilang.
- HTTPS sudah on.
- Kalau perlu pindah hosting/DNS: hati-hati, save settings Blogger lagi
  dengan urutan yang bener (DNS dulu propagasi → baru save di Blogger).
  Lihat **BLOGGER-WORKFLOW.md** bagian DNS.

---

## Setup repo (kalau pertama kali clone)

```bash
git clone <URL-repo-kamu>
cd feb-unigamalang-backup
# Cukup. Tidak ada dependency npm/yarn/dll. File ini editable langsung.
```

Editor yang disarankan: **VS Code** dengan extension XML Language Support
(supaya formatting & syntax highlighting terbantu).

---

## Kalau ada yang gak jelas

1. Baca file relevan (mulai dari **CHEATSHEET.md** untuk edit, **BLOGGER-WORKFLOW.md** untuk operasional).
2. Search `theme.xml` pakai keyword teks yang muncul di website (mis. cari "Sambutan Pimpinan").
3. Kalau ragu, **jangan SAVE**. Backup dulu, eksperimen di file lokal, baru apply.

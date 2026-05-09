# CHEATSHEET — Edit Cepat untuk Hal-hal Umum

Cara cepet ngedit website tanpa harus baca semua kode. Setiap entry kasih
tau kamu **kata kunci yang harus di-search di `theme.xml`**, lalu **apa yang
diganti**.

> **Workflow umum:**
> 1. Buka `theme.xml` di editor (VS Code).
> 2. Ctrl+F → cari kata kunci yang disebutkan di bawah.
> 3. Edit teks/value-nya.
> 4. **Kalau ada `data-en="..."` di sebelahnya, edit juga** (versi Inggris).
> 5. Save file. Apply ke Blogger (lihat `BLOGGER-WORKFLOW.md`).

---

## 1. Ganti teks di hero section ("SELAMAT DATANG DI FEB UNIGA", judul, subtitle)

**Search keyword:** `feb-hero-eyebrow` atau `Selamat Datang`

```html
<span class="feb-hero-eyebrow" data-en="Welcome to FEB UNIGA">
  Selamat Datang di FEB UNIGA
</span>
<h1 class="feb-hero-title" data-en="Faculty of Economics &lt;em&gt;&amp;&lt;/em&gt; Business&lt;br/&gt;Gajayana University Malang">
  Fakultas Ekonomi <em>&amp;</em> Bisnis<br/>Universitas Gajayana Malang
</h1>
<p class="feb-hero-subtitle" data-en="Quality-focused, ...">
  Berfokus pada kualitas, ...
</p>
```

- Edit teks **antara tag** untuk versi Indonesia.
- Edit `data-en="..."` untuk versi Inggris (tanpa lupa encode `&` → `&amp;`,
  tag HTML di dalam data-en harus pakai `&lt;` `&gt;`).

---

## 2. Ganti tombol CTA hero ("Faculty Profile" / "Study Programs")

**Search keyword:** `feb-hero-cta`

```html
<a href="..." class="feb-hero-cta primary" data-en="Faculty Profile">Profil Fakultas</a>
<a href="..." class="feb-hero-cta secondary" data-en="Study Programs">Program Studi</a>
```

Ganti `href="..."` ke URL page yang sesuai.

---

## 3. Ganti angka & label di stats grid (3 / 45+ / B / 1980)

**Search keyword:** `feb-stat-value` atau `feb-stat-label`

```html
<div class="feb-stat-card">
  <div class="feb-stat-value">3</div>
  <div class="feb-stat-label" data-en="Study Programs">Program Studi</div>
</div>
```

Ganti angka di `feb-stat-value` (tahun, jumlah, dst) dan label-nya.

---

## 4. Ganti nama prodi / akreditasi / tahun

**Search keyword:** `feb-prodi-card` atau nama prodi-nya (`Akuntansi`, `Manajemen`, `Ekonomi Pembangunan`)

```html
<div class="feb-prodi-card">
  <h3 data-en="Accounting">Akuntansi</h3>
  <div class="feb-prodi-meta">
    <span>S1</span>
    <span data-en="Accreditation B">Akreditasi B</span>
    <span data-en="Since 1980">Sejak 1980</span>
  </div>
  <p>...</p>
  <a href="..." class="feb-arrow" data-en="Learn More">Pelajari Lebih Lanjut</a>
</div>
```

---

## 5. Ganti link / sosmed di footer

**Search keyword:** `feb-footer-col` atau `Hubungi Kami`

Cari kolom yang relevan (Quick Links / External Resources / Contact Us)
dan ubah `<a href="...">` di dalamnya.

**Sosmed icons** ada di section terpisah, search keyword: `data-uk-icon="facebook"`
atau `data-uk-icon="instagram"`. Ganti `href="#!"` ke URL sosmed yang sebenarnya.

---

## 6. Ganti "Developed by weverx.com" di footer

**Search keyword:** `Developed by`

Ada di kolom copyright bawah footer. Edit teks atau ganti link `weverx.com` jika perlu.

---

## 7. Ganti logo di header (mobile maupun desktop)

**Search keyword:** `header_logo` atau `og:image`

Logo di-set via Blogger Header widget (bukan dari `theme.xml` langsung).

**Cara ganti via Blogger UI:**
1. Login Blogger → blog FEB UNIGA → **Layout**
2. Klik widget **Header** (paling atas)
3. Klik **Edit** → upload gambar baru → save
4. Refresh website, hard refresh kalau perlu (Ctrl+Shift+R)

**CSS rules yang membatasi ukuran:**
- Mobile: dipaksa `60×60px` (di `@media (max-width: 768px)`)
  - Search di `theme.xml`: `header_logo img` atau cari komentar `/* mobile logo size override */`
  - Kalau mau ganti ukuran, ubah `height: 60px` jadi angka lain.

---

## 8. Tambah / hapus item di menu navigasi atas

Menu nav adalah widget Blogger LinkList (bukan dari `theme.xml`).

**Cara via Blogger UI:**
1. Layout → cari widget **LinkList** atau **Pages** (label di-tag biasanya: "Menu" / "Header Navigation")
2. Klik **Edit** → tambah / hapus / reorder link → Save Arrangement
3. Refresh website

---

## 9. Ganti warna primer (merah brand)

**Search keyword:** `#e63946` atau `--feb-red` atau `--brand`

Color brand utama di-define di CSS variables atau di-hardcode beberapa
tempat. Cari & replace warna lama dengan warna baru. **Hati-hati**: kalau
ada warna sama yang dipakai untuk hal lain, replace selektif.

Tip: pakai VS Code → Ctrl+Shift+H (Find & Replace in File) → enable
"Match Case" → preview semua occurrence dulu sebelum Replace All.

---

## 10. Tambah teks baru yang harus support 2 bahasa

Saat kamu nambah teks baru, **selalu sertakan `data-en` attribute**:

```html
<!-- BENAR -->
<p data-en="Hello">Halo</p>

<!-- SALAH (cuma ID, kalau switch ke EN tetap "Halo") -->
<p>Halo</p>
```

**Kalau teks-nya punya tag HTML di dalam:**

```html
<!-- ID: <strong>Halo</strong> dunia -->
<!-- EN: <strong>Hello</strong> world -->
<p data-en="&lt;strong&gt;Hello&lt;/strong&gt; world">
  <strong>Halo</strong> dunia
</p>
```

`<` jadi `&lt;`, `>` jadi `&gt;`, `&` jadi `&amp;` di attribute value.

---

## 11. Tambah halaman baru ke Blogger

1. Login Blogger → blog FEB UNIGA → **Pages** (sidebar kiri)
2. **+ New page** → tulis judul & konten → **Publish**
3. URL otomatis: `https://feb.unigamalang.ac.id/p/<slug>.html`
4. Tambah link ke menu nav: lihat #8 di atas.

---

## 12. Tambah / edit post berita

Post Blogger biasa.

1. Login Blogger → **Posts** → **+ New post**
2. Tulis → tambah label/kategori → Publish
3. **Otomatis** muncul di section "Berita & Kegiatan" homepage (top 3 terbaru).
4. Untuk control labelnya yang muncul di homepage: search di `theme.xml` ada Blogger feed widget yang nyaring berdasarkan label tertentu (kalau ada filtering).

---

## 13. Ganti gambar background hero

**Search keyword:** `feb-hero-bg` atau cari URL gambar lama (`https://blogger.googleusercontent.com/...`)

Upload gambar baru ke Blogger via **post draft** (insert image, copy URL,
delete draft), atau pakai Google Drive direct link, lalu replace URL di
`theme.xml`.

---

## Tips umum

- **Test di incognito** setelah apply theme — Blogger sering cache aggressive di tab biasa.
- **Mobile preview**: pakai DevTools (F12 → toggle device toolbar) atau buka langsung di HP.
- **Kalau ragu**: edit di file lokal `theme.xml`, **simpan diff** (`git diff` atau notepad), apply ke Blogger, kalau gak puas → revert.
- **Search > Edit Manual**: jangan baca line by line. Selalu Ctrl+F dengan kata yang muncul di website.

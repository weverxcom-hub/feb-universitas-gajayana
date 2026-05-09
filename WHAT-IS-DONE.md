# Status Website FEB UNIGA — Selesai / Belum / Polish

Per **Mei 2026**. Update file ini tiap habis revisi besar.

---

## ✅ Selesai (live di https://feb.unigamalang.ac.id)

### Infrastruktur
- [x] **Domain custom**: `feb.unigamalang.ac.id` (tanpa www)
- [x] **HTTPS**: aktif, sertifikat valid (auto-renew oleh Google)
- [x] **HTTP → HTTPS redirect**: ON
- [x] **DNS**: CNAME di Jagoan Hosting sudah benar
  - `feb.unigamalang.ac.id → ghs.google.com.`
  - `jidcqzgzmlpn.unigamalang.ac.id → gv-zkgmmzjovvjrcf.dv.googlehosted.com.` (verification)

### Tampilan & UX
- [x] **Mobile responsive**: setting "Mobile Theme" sudah di-set ke **Custom** (sebelumnya Default → bikin mobile pakai layout legacy stripped)
- [x] **Logo header mobile**: dipaksa 60×60px (sebelumnya melar jadi 331×331px)
- [x] **Footer**: tagline "Developed by weverx.com" sudah ditambahkan
- [x] **Language toggle**: tombol ID/EN di pojok kanan atas, switch instant pakai `data-en` attributes (tidak pakai Google Translate)

### Konten homepage (widget HTML20 = `feb-injector`)
- [x] **Hero section**: judul, subtitle, 2 CTA (Faculty Profile / Study Programs)
- [x] **Stats grid**: 3 program studi, 45+ tahun, akreditasi B, sejak 1980
- [x] **Sambutan Pimpinan section**: dummy (perlu konten asli — lihat "Polish")
- [x] **Program Akademik section**: 3 prodi (Akuntansi, Manajemen, Ekonomi Pembangunan) dengan akreditasi & tahun berdiri
- [x] **Berita & Kegiatan**: list 3 post terbaru dari Blogger (otomatis update saat ada post baru)
- [x] **CTA join section**: link ke pendaftaran
- [x] **Footer custom**: 3 kolom (Quick Links, External Resources, Contact Us) + sosmed icon + alamat
- [x] **Language toggle**: ID/EN, semua section di atas sudah punya pasangan EN

---

## ⚠️ Belum / Perlu Konten Asli

Hal-hal di bawah ini **fungsinya sudah jalan**, tapi datanya masih placeholder/dummy.
Kamu tinggal ganti teks/gambarnya di `theme.xml`.

### Konten dummy yang perlu di-replace
- [ ] **Foto Dekan** (di section "Sambutan Pimpinan")
  - Lokasi: cari di `theme.xml` keyword `feb-leader-photo` atau `dean.jpg`
  - Ganti URL gambarnya dengan foto Dekan FEB UNIGA yang asli (upload ke Blogger via post → copy URL gambar, atau pakai Google Drive direct link)
- [ ] **Nama Dekan & jabatan** (di "Sambutan Pimpinan")
  - Cari `feb-leader-name` di `theme.xml`
  - Ganti nama, gelar, jabatan, plus pasangan `data-en`
- [ ] **Isi sambutan Dekan** (paragraf)
  - Cari `feb-leader-quote` atau text "Selamat datang di"
- [ ] **Akreditasi prodi sebenarnya**
  - Saat ini semua tertulis "Akreditasi B" — verifikasi data terbaru BAN-PT/LAM-EMBA per prodi
- [ ] **Tahun berdiri prodi**
  - Akuntansi: 1980, Ekonomi Pembangunan: 1980, Manajemen: 1987 — verifikasi
- [ ] **Visi & Misi page**
  - Link sudah ada di footer & menu, tapi page-nya perlu dibuat (Blogger → Pages → New Page)
- [ ] **Kontak detail**
  - Cek nomor telpon, email, alamat di footer & "Contact Us"
- [ ] **Sosmed**
  - Link Facebook/Instagram/YouTube/WhatsApp di footer pakai `#!` placeholder. Ganti dengan URL asli.

### Page yang perlu dibuat di Blogger (selain post)
- [ ] **/p/profil** — Profil Fakultas
- [ ] **/p/visi-misi** — Visi & Misi
- [ ] **/p/program-studi** — Daftar prodi detail
- [ ] **/p/akademik** — Informasi Akademik
- [ ] **/p/pengabdian** — Pengabdian Masyarakat
- [ ] **/p/kontak** — Kontak

> Cara: Blogger → Pages → New Page → tulis konten → Publish.
> URL otomatis jadi `/p/<slug>.html`. Update menu navigasi kalau perlu.

### Konten Blog yang perlu diisi
- [ ] **Posts berita & kegiatan** — saat ini cuma 2-3 post dummy. Tambah konten asli (kegiatan kampus, pengumuman, dll).

---

## 💎 Polish (nice-to-have, bukan blocker)

### Translasi
- [ ] **Menu navigasi atas (Beranda/Profil/Akademik/dll)** — masih ID. Ini widget menu bawaan Blogger, butuh override JS untuk swap teks-nya.
- [ ] **Widget bawaan Blogger** (recent posts dropdown, kategori, archive, dll) — masih ID.
- [ ] **Tombol "Read More"** di list post — masih dari template asli, kemungkinan ID.
- [ ] **Halaman post detail** — saat ini cuma homepage yang fully translated. Page detail dan post detail belum ada `data-en` attributes.

### Performance
- [ ] **Optimize gambar** — kompres semua gambar di Blogger (TinyPNG / Squoosh). Saat ini beberapa gambar 1-2MB.
- [ ] **Lazy load images** — sudah default di template tapi cek apakah jalan di mobile.
- [ ] **Hapus widget yang tidak dipakai** — Blogger nyimpan banyak widget default (label cloud, blog archive, dll) yang bikin halaman load lebih lama. Hapus di Layout.

### SEO
- [ ] **Meta description** per page — di Blogger Settings → Meta tags
- [ ] **Robots.txt** — pastikan tidak block crawler
- [ ] **Sitemap.xml** — Blogger auto-generate, submit ke Google Search Console
- [ ] **Open Graph tags** untuk preview di sosmed/WhatsApp
- [ ] **Google Analytics / GA4** — pasang tag tracking

### Accessibility
- [ ] **Alt text gambar** — pastikan semua gambar punya alt yang deskriptif
- [ ] **Kontras warna** — cek beberapa elemen (button merah di hero, dll)
- [ ] **Keyboard nav** — test tab order, ada elemen yang ke-skip atau enggak

### Konten dinamis
- [ ] **Form pendaftaran** — saat ini CTA ke external link. Kalau mau form di-page, integrate Google Forms.
- [ ] **Calendar event** — kalau perlu schedule kegiatan
- [ ] **Newsletter signup** — kalau perlu

---

## 🚨 Tidak Disarankan / Hindari

- ❌ **Edit theme langsung di Blogger Editor tanpa backup dulu**. Selalu paste isi sekarang ke file backup baru sebelum replace.
- ❌ **Hapus DNS record `jidcqzgzmlpn`**. Itu verification token Google — hapus = blog hilang dari custom domain.
- ❌ **Ganti template/theme ke template Blogger lain dari toko**. Custom code yang ada di sini akan hilang. Kalau mau ganti, copy-paste section custom (`feb-injector` widget HTML20) ke template baru manual.
- ❌ **Pakai `&` mentah di `data-en` attribute**. Selalu encode jadi `&amp;`.
- ❌ **Edit `<b:skin>` CSS yang sudah ada tanpa backup**. Restore-nya susah. Lebih aman tambah override CSS di akhir, dengan selector yang lebih spesifik.

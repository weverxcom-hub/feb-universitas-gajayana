# BLOGGER WORKFLOW — Apply Theme, Backup, Revert, DNS

Panduan operasional ngurus blog Blogger ini.

---

## 1. Cara apply theme dari `theme.xml` ke Blogger

### Langkah-langkah
1. Buka https://www.blogger.com → login akun yang ada blog FEB UNIGA.
2. Pilih blog **FEB Universitas Gajayana**.
3. Sidebar kiri → **Theme**.
4. **Sebelum apply theme baru**, klik tombol **⋮** (titik tiga di pojok kanan atas card theme) → **Backup** → download file XML cadangan. Simpan di folder ini dengan nama `theme-backup-YYYYMMDD.xml`.
5. Klik panah ke bawah di samping tombol **Customize** → pilih **Edit HTML**.
6. Editor (CodeMirror) akan muncul. Klik di dalam area editor.
7. **Ctrl+A** (Select All) → **Delete** (kosongkan).
8. Buka `theme.xml` di file explorer/editor → **Ctrl+A** → **Ctrl+C**.
9. Kembali ke browser editor Blogger → **Ctrl+V** (paste).
10. Tunggu beberapa detik (file ~530KB, butuh waktu render).
11. Klik tombol **SAVE** di kanan atas editor.
12. Tunggu konfirmasi save sukses.
13. **Verify**: buka https://feb.unigamalang.ac.id di tab incognito (Ctrl+Shift+N), cek tampilan.

### Kalau Blogger tolak save dengan error XML
- Error biasa nyebut line number. Buka `theme.xml` di editor, navigate ke line itu.
- Cek apakah ada karakter `&` yang belum di-encode jadi `&amp;`, atau tag tidak ditutup dengan benar.
- Fix di `theme.xml` lokal → paste ulang → SAVE.

### Kalau theme rusak (tampilan blog jadi error)
- Langsung kembali ke Edit HTML.
- Paste isi `theme.xml` versi terakhir yang work (atau `theme-backup-YYYYMMDD.xml` yang barusan kamu download).
- SAVE.

---

## 2. Cara backup theme dari Blogger ke file lokal

### Cara cepat (untuk snapshot rutin)
1. Theme → **⋮** → **Backup** → file `.xml` ter-download.
2. Pindah ke folder repo, rename: `theme-backup-YYYYMMDD.xml`.
3. `git add . && git commit -m "backup YYYY-MM-DD"`.

### Cara via copy-paste (kalau tombol Backup ke-disable)
1. Theme → Edit HTML → klik di editor → **Ctrl+A** → **Ctrl+C**.
2. Paste ke file baru di repo: `theme-backup-YYYYMMDD.xml`.
3. Commit.

> **Disarankan:** backup minimal 1× sebulan, atau setiap habis edit besar.

---

## 3. Apply ke staging (test dulu sebelum production)

Blogger gak punya staging environment built-in. Workaround:

### Opsi A — Bikin blog dummy untuk staging
1. Bikin blog baru di akun yang sama (Blogger → "+ New blog") dengan nama `feb-staging` atau apapun (URL `.blogspot.com` aja, gak perlu custom domain).
2. Apply `theme.xml` (yang lagi dikerjain) ke blog dummy ini.
3. Test tampilan.
4. Kalau OK, baru apply ke blog production.

### Opsi B — Preview HTML di local
- Theme XML kompleks (banyak Blogger-specific tag `<b:include>`, `<b:loop>`), gak bisa dibuka langsung di browser. Jadi opsi ini terbatas — cuma berguna kalau kamu cuma test JS/CSS dengan ngambil potongan kode.

---

## 4. Custom domain & DNS

### Konfigurasi sekarang (jangan diubah kecuali ganti hosting domain)

**Di Jagoan Hosting (DNS unigamalang.ac.id):**

| Type | Name | Value | TTL |
|---|---|---|---|
| CNAME | `feb` | `ghs.google.com.` | default |
| CNAME | `jidcqzgzmlpn` | `gv-zkgmmzjovvjrcf.dv.googlehosted.com.` | default |

Catatan:
- **Record kedua adalah TOKEN VERIFIKASI dari Google**, dipasang di apex
  `unigamalang.ac.id`. **Jangan dihapus** — kalau hilang, Blogger akan unmount domain dari blog dan blog jadi gak bisa diakses via custom domain.
- Token verification spesifik untuk blog ini. Kalau pindah ke blog lain, butuh token baru dari Blogger (akan dikasih saat error verifikasi pertama).

**Di Blogger settings (https://www.blogger.com/blog/settings/4144729239265947589):**
- Publishing → Custom domain: `feb.unigamalang.ac.id`
- HTTPS Availability: **Available**
- HTTPS Redirect: **ON**

### Kalau perlu ganti domain
1. Hapus custom domain di Blogger settings.
2. Hapus 2 CNAME di DNS Jagoan.
3. Setup domain baru: dapatkan token verification dari Blogger (muncul saat first save), tambah CNAME baru di DNS, save Blogger.
4. Tunggu propagasi (5 menit – 24 jam).
5. Aktifkan HTTPS Availability + HTTPS Redirect.

### Kalau blog tiba-tiba gak bisa diakses via `feb.unigamalang.ac.id`
1. Cek DNS: di terminal, `dig feb.unigamalang.ac.id` → harus return `ghs.google.com.`
2. Cek `dig jidcqzgzmlpn.unigamalang.ac.id` → harus return `gv-zkgmmzjovvjrcf...`
3. Kalau salah satu missing → restore DNS record yang hilang.
4. Kalau DNS bener tapi blog masih error → cek Blogger settings → Publishing → custom domain masih `feb.unigamalang.ac.id`?
5. Kalau settings hilang → re-save `feb.unigamalang.ac.id`. Mungkin butuh wait beberapa jam kalau Google cache token verifikasi lama.

---

## 5. Akun Blogger

- Email login: **rhari.setiawan@gmail.com** (cek terakhir aktif Mei 2026)
- Blog ID: **4144729239265947589**
- URL Blogger: https://febuniversitasgajayana.blogspot.com (URL fallback, masih jalan)
- Custom domain: https://feb.unigamalang.ac.id (URL utama)

> **PENTING:** kalau email login hilang akses (kena suspend / lupa password / 2FA hilang), recovery butuh proses. Disarankan:
> - Pasang 2FA di akun Google ini
> - Simpan recovery codes di tempat aman (password manager)
> - Tambah secondary email untuk recovery

---

## 6. Apa yang TIDAK perlu di-track di repo ini

- `theme-backup-YYYYMMDD.xml` per-tanggal: track aja sebagian (mis. tiap milestone besar). Gak perlu commit setiap hari.
- Cookies / credentials Blogger: **JANGAN PERNAH** commit cookies/password ke repo. Selalu di luar repo.
- Konten posts (Blogger handle di sisi server-nya, gak perlu backup di sini).

---

## 7. Kalau perlu bantuan ulang

- Devin (chat ini): kasih file `theme.xml` versi terbaru, jelasin apa yang mau diubah.
- Blogger Help: https://support.google.com/blogger
- Komunitas: https://support.google.com/blogger/community

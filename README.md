# Portfolio Vanya Hasya

Web statis (satu `index.html`) untuk Vanya, dengan struktur yang sama seperti portfolio Irene Calula: semua isi ada di objek `SITE` di dalam `index.html`, plus folder `foto/`, `video/`, dan `brand/`.

**Pembagian akses edit:**

| Bagian | Yang edit | Caranya |
|---|---|---|
| Rate card (harga, paket, catatan) | **Vanya** | Google Sheet miliknya, tab `RateCard` |
| Semua yang lain (bio, foto, video, brand, statistik, kontak) | **Developer** | Edit `SITE` di `index.html` → push ke GitHub → Netlify deploy otomatis |

Vanya **tidak butuh akses GitHub atau Netlify**. Dia hanya punya akses edit ke satu Google Sheet. Web mengambil isi sheet itu (read-only) setiap kali dibuka, jadi dia tidak bisa mengubah bagian lain web. Semua teks dari sheet di-*escape*, jadi isi yang salah ketik pun tidak bisa merusak tampilan.

---

## 1. Struktur folder

```
index.html
ratecard-template.xlsx   ← template Google Sheet untuk Vanya (tidak wajib di-upload ke GitHub)
foto/
  vanya-hero.jpg         ← foto utama di bingkai oval (hero)
  about-1.jpg            ← foto perangko di "About me"
  about-2.jpg
  ootd-1.jpg  travel-garden.jpg  pilates-1.jpg  diving-1.jpg
  pageant-1.jpg  skincare-1.jpg   ← galeri "Photo diary"
  og-preview.jpg         ← gambar preview saat link dibagikan
video/
  chierra-1.mp4  pilates-1.mp4  review-1.mp4  travel-1.mp4
brand/
  chierra.png            ← (opsional) logo, png transparan
```

> **Penting:** foto yang sekarang ada di `foto/` masih hasil potong dari PDF lama (resolusinya kecil dan ada sisa doodle Canva). Ganti dengan foto asli dari Vanya, pakai nama file yang sama. Foto/video yang belum ada otomatis tampil sebagai placeholder pink dengan nama file yang dicari.

- Nama file boleh `.jpg / .jpeg / .png / .webp` (huruf besar/kecil juga boleh). Loader akan mencoba semua variasi.
- Video sebaiknya **MP4 (H.264)**, maksimal ±20 MB per file supaya cepat dibuka di HP.
- Mau tambah atau ganti item galeri/video/brand? Edit array `photos`, `videos`, `brands` di `SITE`.
- Link TikTok Vanya belum ada di PDF. Isi di `SITE.contact.links` (tombol TikTok otomatis muncul setelah diisi).
- Setelah domain Netlify jadi, ganti URL di tag `og:url` dan `og:image` di bagian `<head>`.

## 2. Setup rate card (Google Sheet) — sekali saja

1. Buka Google Drive (akun kamu atau akun Vanya) → **New → File upload** → pilih `ratecard-template.xlsx`.
2. Klik kanan file → **Open with → Google Sheets**, lalu **File → Save as Google Sheets**. Hapus file .xlsx-nya supaya tidak bingung.
3. **Share** → tambahkan email Vanya sebagai **Editor**. Jangan aktifkan "Anyone with the link can edit".
4. **File → Share → Publish to web**:
   - Link: pilih tab **RateCard** (bukan "Entire document")
   - Format: **Comma-separated values (.csv)**
   - Klik **Publish**, salin link yang muncul (bentuknya `https://docs.google.com/spreadsheets/d/e/.../pub?gid=...&single=true&output=csv`)
5. Tempel link itu ke `index.html`:
   ```js
   rateCard: {
     sheetCsvUrl: "https://docs.google.com/spreadsheets/d/e/.../pub?gid=0&single=true&output=csv",
   ```
6. Commit & push. Selesai. Mulai sekarang Vanya cukup edit sheet-nya.

**Catatan:**
- Google memperbarui link CSV yang di-publish setiap ±5 menit, jadi perubahan dari Vanya muncul di web dalam beberapa menit.
- Kalau sheet gagal dimuat (internet bermasalah, link salah, sheet di-unpublish), web otomatis memakai `rateCard.fallback` di `index.html`, jadi rate card tidak pernah kosong. Sesekali samakan fallback dengan isi sheet terbaru.
- Web juga menyimpan rate card terakhir di browser pengunjung, jadi kunjungan berikutnya tampil instan.

### Format kolom sheet

| kolom | isi | contoh |
|---|---|---|
| `kategori` | grup / tombol filter | Instagram, TikTok, Visit Store, Collab Event, Bundling, Ads |
| `paket` | nama paket | Feed Post |
| `harga` | angka, rentang, "mulai …", atau kosong | `1500000` · `1200000 - 2000000` · `mulai 1500000` · (kosong = *Ask for quote*) |
| `harga_coret` | opsional, harga sebelum promo | `2000000` |
| `detail` | deskripsi singkat, boleh beberapa baris | |
| `label` | opsional, badge kecil | Best value, Promo, New |
| `tampil` | `YA` / `TIDAK` | |

Baris dengan `kategori` = **Catatan** muncul sebagai poin di kotak "Good to know" di bawah rate card. Harga `jt`/`rb` (mis. `1,5jt`) juga dikenali.

Setiap paket otomatis punya tombol **Book this ♡** yang membuka WhatsApp admin (Ashila) dengan pesan berisi nama paket.

## 3. Upload ke GitHub + Netlify

1. Buat repo baru di GitHub (mis. `vanya-portfolio`), upload semua isi folder ini (drag & drop di halaman repo juga bisa).
2. Netlify → **Add new site → Import an existing project → GitHub** → pilih repo.
   - Build command: *(kosongkan)*
   - Publish directory: `/` (root)
3. **Site configuration → Change site name** → mis. `vanyahasya` → web jadi `https://vanyahasya.netlify.app`.
4. Setiap push ke GitHub = Netlify deploy ulang otomatis. Rate card tidak perlu deploy ulang karena diambil dari Google Sheet.

## 4. Cek setelah online

- Buka web → scroll ke Rate card → isinya harus sama dengan Google Sheet.
- Minta Vanya ubah satu harga, tunggu ±5 menit, refresh → harga harus ikut berubah.
- Coba semua tombol WhatsApp di HP.

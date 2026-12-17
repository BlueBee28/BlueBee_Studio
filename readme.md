# BlueBee Studio 3.0

**Kumpulan tools kalkulator cetak untuk percetakan & penerbit** — dari layout cover, imposisi potong (paper cut), auto layout, shuffle halaman, sampai estimasi harga cetak. Gratis, tanpa install, dan berjalan 100% lokal di browser Anda.

> Dibuat sebagai aplikasi web **single-page** murni HTML/CSS/JavaScript (tanpa framework, tanpa build step).

---

## Daftar Tools

| # | Tool | Fungsi |
|---|------|--------|
| 1 | **Cover Layout** | Hitung layout cetak cover buku: punggung (spine), bleed, margin, hingga posisi kertas — lengkap dengan preview visual. |
| 2 | **Paper Cut** | Hitung layout potong & imposisi halaman pada kertas print, termasuk jumlah pcs dan sisa pemakaian kertas. |
| 3 | **Shuffle Pages** | Acak urutan halaman PDF untuk layout N-up siap cetak, lengkap dengan panduan penempatan per lembar. |
| 4 | **Auto Layout** | Susun otomatis banyak layout cetak di media bahan print — atur bleed, margin & posisi kertas, lalu unduh SVG / EPS. |
| 5 | **QR Generator** | Buat QR code dari teks atau link, atur warna, ukuran & koreksi error, lalu unduh PNG / EPS resolusi tinggi. |
| 6 | **Preview Lubang** | Hitung & lihat posisi lubang mata layang banner: per sisi atau jarak otomatis — lubang sudut dihitung sekali. |
| 7 | **Remove Background** | Hapus background foto otomatis dengan AI (model RMBG-1.4) langsung di browser, bandingkan asli & hasil dengan slider, lalu unduh PNG transparan. |
| 8 | **Web Pendukung** | Kumpulan link website pendukung pekerjaan cetak & desain — buka langsung dari satu tempat. |
| 9 | **Hitung Harga** | Kalkulator harga cetak lengkap: biaya bahan & jasa, potong, PPN, diskon, hingga harga per buku. |
| 10 | **Referensi Kertas** | Database ukuran & berat kertas: A-series, B-series, HVS, Art Paper, Ivory, Carton, dan perbandingan visual. |

## Fitur Utama

- **Presisi milimeter** — perhitungan bleed, margin, tebal punggung buku, hingga akurasi 0,5 mm.
- **40+ preset ukuran kertas** siap pakai.
- **Export PDF & PNG** untuk preview layout, serta **SVG / EPS** untuk Auto Layout & QR Generator.
- **Mode gelap / terang** dengan transisi halus, tersimpan otomatis.
- **Auto-save** — semua input tersimpan di `localStorage`, aman saat halaman di-refresh.
- **Responsif** — tampilan menyesuaikan desktop, tablet, dan ponsel.
- **Tanpa akun, tanpa server** — semua perhitungan dilakukan di sisi klien (client-side).

## Teknologi

| Bagian | Teknologi |
|--------|-----------|
| Markup & UI | HTML5, CSS3 (custom properties, grid, flexbox) |
| Logika | JavaScript vanilla (ES5/ES6), tanpa framework |
| Export PDF | [jsPDF 2.5.1](https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js) — dimuat dari CDN |
| Pemrosesan PDF | [pdf.js 3.11.174](https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js) — dimuat otomatis saat dibutuhkan |
| QR Code | [qrcode-generator 1.4.4](https://github.com/kazuhikoarase/qrcode-generator) (lisensi MIT) — *embedded* agar berfungsi offline |
| Remove Background | Model [RMBG-1.4](https://huggingface.co/briaai/RMBG-1.4) by BRIA AI (ONNX) — diunduh saat fitur pertama kali dipakai |
| Ikon | SVG inline (Lucide-style) |
| Font | [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts |

## Struktur Proyek

```
BlueBee-Studio-3.0/
├── index.html    # Struktur halaman: landing page + seluruh UI studio
├── style.css     # Seluruh styling: design system, tema terang/gelap, responsif
├── script.js     # Seluruh logika aplikasi + lib qrcode-generator
└── readme.md      # Dokumen ini
```

## Menjalankan Secara Lokal

**Cara 1 — paling simpel:**

1. Download / clone repositori ini.
2. Klik dua kali file `index.html` — selesai.

**Cara 2 — via server lokal** (disarankan, karena beberapa browser membatasi fitur tertentu saat file dibuka langsung):

```bash
# Python 3
python -m http.server 8080

# lalu buka http://localhost:8080
```

> **Catatan koneksi:** perhitungan inti (Cover Layout, Paper Cut, Hitung Harga, Referensi Kertas, Preview Lubang, QR Generator) berjalan **offline**. Fitur berikut membutuhkan internet karena mengambil pustaka/model dari CDN: font Inter, export PDF (jsPDF), Shuffle Pages (pdf.js), dan Remove Background (model AI).

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub (misal: `bluebee-studio`).
2. Upload ketiga file `index.html`, `style.css`, dan `script.js` ke branch utama (misal via tombol **Add file → Upload files**).
3. Buka **Settings → Pages**.
4. Pada *Source*, pilih **Deploy from a branch** → branch `main` → folder `/ (root)` → **Save**.
5. Tunggu 1–2 menit, situs akan tayang di `https://username.github.io/bluebee-studio/`.

Alternatif tanpa web UI:

```bash
git clone <url-repo-anda>
cd bluebee-studio
# salin 3 file ke folder ini, lalu:
git add .
git commit -m "BlueBee Studio 3.0 - versi terpisah (index.html, style.css, script.js)"
git push origin main
```

## Catatan Teknis

- `script.js` terdiri dari tiga bagian **yang urutannya harus dipertahankan**: (1) library qrcode-generator, (2) blok utama — init & tools inti, (3) blok tools baru (Auto Layout, QR Generator, Preview Lubang, Remove Background, Web Pendukung) beserta finalisasi render. Blok (2) sengaja menunda render tab tool baru melalui `window.__bbPendingTab`, yang difinalisasi di akhir blok (3) — mengubah urutan ini akan memicu `ReferenceError` (TDZ).
- Favicon berupa gambar PNG yang di-embed sebagai data URI (base64) di `index.html`, sehingga tidak perlu file gambar terpisah.
- Aplikasi ini awalnya berbentuk satu file HTML tunggal; pemisahan menjadi tiga file dilakukan tanpa mengubah isi kode sama sekali (lossless).

## Kredit & Lisensi Pihak Ketiga

- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) © Kazuhiko Arase — MIT License
- [jsPDF](https://github.com/parallax/jsPDF) — MIT License
- [pdf.js](https://github.com/mozilla/pdf.js) — Apache License 2.0
- [RMBG-1.4](https://huggingface.co/briaai/RMBG-1.4) © [BRIA AI](https://bria.ai/) — lisensi khusus penggunaan non-komersial (bria-rmbg-1.4)
- Font [Inter](https://github.com/rsms/inter) — SIL Open Font License 1.1

---

Created By BlueBee Studio

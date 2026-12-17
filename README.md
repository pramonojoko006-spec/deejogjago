# deejogjago — Rental Mobil Jogja

Website statis ringan (satu file `index.html`, tanpa framework, tanpa gambar eksternal)
untuk persewaan mobil di Yogyakarta. Dihosting gratis di GitHub Pages.

## Sebelum publish — lengkapi dulu

1. Di `index.html`, bagian `EDIT BAGIAN INI SAJA`:
   - `WA_NUMBER` → nomor WhatsApp asli, format `62` + nomor tanpa `0`
     (contoh: `6281234567890`).
   - `ARMADA` → nama mobil, kursi, transmisi, dan harga asli.
2. Domain utama: `deejogjago.my.id` (sudah terpasang di canonical, sitemap,
   robots, dan file `CNAME`). Domain kedua `deejogjago.web.id` diarahkan
   (redirect 301) ke domain utama dari panel Sumopod — GitHub Pages hanya
   menerima satu custom domain per repository.

## Publish ke GitHub Pages

1. Buat repository publik bernama `deejogjago`, unggah semua file di folder ini
   ke branch `main`.
2. Di repo: **Settings → Pages → Build and deployment → Source: Deploy from a
   branch → Branch: `main` / (root)** → Save.
3. Di **Settings → Pages → Custom domain**, isi domain, lalu centang
   **Enforce HTTPS** setelah sertifikat aktif (bisa butuh beberapa menit–jam).

## DNS di registrar domain

Untuk domain utama (`deejogjago.my.id`) di panel DNS Sumopod, buat 4 record **A** ke GitHub Pages:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

Untuk `www`, buat record **CNAME**:

```
www  →  pramonojoko006-spec.github.io
```

Hapus record A/CNAME lama yang bentrok (mis. parking page registrar).

## Biar mudah ditemukan Google

- Daftarkan domain di **Google Search Console**, verifikasi, lalu submit
  `sitemap.xml`.
- Buat **Google Business Profile** (gratis) dengan nama, alamat, jam buka, dan
  link website yang sama — ini yang paling berpengaruh untuk pencarian
  "rental mobil jogja" di Google Maps.
- Minta pelanggan puas memberi ulasan di Google.
- Judul, deskripsi, dan data terstruktur (schema `AutoRental`) sudah terpasang
  di `index.html`; halaman memuat tanpa aset eksternal sehingga cepat di HP.

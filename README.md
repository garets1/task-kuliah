# TaskKuliah — Landing Page

Landing page promosi untuk prototype TaskKuliah, produk yang membantu mahasiswa mencatat dan memantau tugas perkuliahan dalam satu dashboard.

## Isi

- `index.html` — landing page responsif dengan CSS dan JavaScript di dalam satu file.
- Tombol prototype terhubung ke file Figma TaskKuliah.
- CTA Google Form sudah disiapkan, tetapi perlu diisi dengan URL formulir validasi kelompok.

## Menjalankan secara lokal

Buka `index.html` langsung di browser, atau gunakan ekstensi Live Server di Visual Studio Code.

## Menghubungkan Google Form

Buka `index.html`, cari baris berikut di bagian `<script>`:

```js
const GOOGLE_FORM_URL = "GANTI_LINK_GOOGLE_FORM_TASKKULIAH";
```

Ganti placeholder tersebut dengan link Google Form validasi TaskKuliah, misalnya:

```js
const GOOGLE_FORM_URL = "https://docs.google.com/forms/d/e/FORM_ID/viewform";
```

Jangan gunakan link Google Form QuickSOS untuk TaskKuliah.

## Deploy ke GitHub Pages

1. Upload `index.html` dan `README.md` ke root repository.
2. Buka **Settings → Pages** di repository GitHub.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu proses deployment selesai; alamat website akan terlihat pada halaman Settings → Pages.

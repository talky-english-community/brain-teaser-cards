# Kartu Brain Teaser — cara pasang

Halaman ini berisi kartu brain teaser kata bahasa Inggris dalam satu layar HP.

Isi: 2 set × 10 kartu = 20 kartu.

Pilih **Set 1** atau **Set 2** dari tombol di bagian atas. Geser kartu ke kiri untuk kartu berikutnya, ke kanan untuk kembali. Setelah siswa menebak, ketuk **Reveal answer** untuk menampilkan jawabannya saja.

Progres dan skor disimpan di HP (localStorage). Setelah dipasang, halaman bisa dibuka tanpa internet.

## Langkah pasang ke GitHub Pages (sekali saja)

1. Buat repo baru di GitHub, contoh: `kartu-brain-teaser`. Pilih **Public**.
2. Klik **Add file → Upload files**. Unggah semua file di folder ini:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `README.md` (boleh dilewati)
3. Klik **Commit changes**.
4. Buka **Settings → Pages**. Di bagian **Branch**, pilih `main` dan folder `/ (root)`. Klik **Save**.
5. Tunggu 1–2 menit. Alamatnya muncul di halaman itu:

   `https://NAMA-AKUN.github.io/kartu-brain-teaser/`

6. Buka alamat itu di Chrome di HP. Tunggu sampai halaman terbuka penuh.
7. Chrome → menu titik tiga → **Tambahkan ke layar utama** (Add to Home screen).

   Di iPhone: Safari → ikon Bagikan → **Add to Home Screen**.

Setelah langkah 6, halaman tersimpan di HP dan bisa dibuka tanpa internet.

## Kalau alamat dibuka tapi yang muncul teks kode

File `index.html` harus ada di halaman paling atas repo, bukan di dalam subfolder.

## Mengubah isi

Semua kartu ada di `index.html`, di bagian `const SETS = [...]` di dalam tag `<script>`.

Setelah diganti, naikkan versi cache di `sw.js`: `kartu-brain-teaser-v8` menjadi `kartu-brain-teaser-v9` (dan seterusnya).

Kalau tidak, HP masih memakai versi lama.

# Prediksi Perpustakaan — Versi HTML

Website statis berbasis HTML, CSS, dan JavaScript untuk GitHub Pages.

## Cara menjalankan
1. Ekstrak ZIP.
2. Buka `index.html` di browser, atau jalankan folder ini dengan VS Code Live Server.
3. Untuk GitHub Pages, unggah `index.html`, folder `assets/`, dan `README.md` ke root repository.

## Fitur
- Dashboard ringkasan dan grafik peminjaman.
- CRUD data buku, anggota, dan peminjaman.
- Prediksi agregat bulanan dengan Moving Average 3, 6, dan 12 bulan.
- Evaluasi MAE, MSE, dan MAPE.
- Peringkat buku berdasarkan transaksi.
- Laporan, ekspor CSV, dan cetak/Simpan PDF.
- Penyimpanan data browser menggunakan localStorage.

## Catatan penting
Ini adalah versi HTML statis, bukan aplikasi Laravel. Tidak ada koneksi ke MySQL atau sinkronisasi antarperangkat. Data tersimpan pada browser/perangkat tempat data dimasukkan. Data contoh disediakan agar halaman dapat langsung dicoba. Impor riwayat bulanan pada halaman Prediksi menggunakan CSV dengan dua kolom: `YYYY-MM,jumlah` (contoh `2026-01,12`).

Jangan unggah file `.env`, kredensial, atau data pribadi anggota ke repository publik.

# Laporan Pengujian Black-Box Testing — KatalogWisata.id

Pengujian fungsional dilakukan secara langsung pada aplikasi **Katalog Wisata Nusantara (`web-katalog-wisata`)** di lingkungan lokal (`http://localhost:3000`) dan production Vercel (`https://web-katalog-wisata.vercel.app`).

## Tabel Skenario Uji (Test Case)

| ID | Fitur Diuji | Skenario & Data Uji | Hasil Diharapkan | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Tampilan Beranda & Efek Visual | Membuka URL utama `/` pada browser desktop. | Hero section, efek Spotlight, navbar, dan 3 kartu destinasi tampil lengkap serta kartu melayang saat di-hover. | Seluruh elemen tampil rapi dan animasi hover Motion berjalan halus. | **PASS** |
| **TC-02** | Filter Kategori Spesifik | Mengklik tombol kategori `Bahari` pada bagian Destinasi Unggulan. | Hanya menampilkan kartu destinasi berkategori Bahari (*Kepulauan Raja Ampat*) dan tombol `Bahari` menjadi aktif. | Daftar tersaring menjadi 1 kartu sesuai kategori `Bahari`. | **PASS** |
| **TC-03** | Reset Filter Kategori | Setelah memilih kategori `Bahari`, mengklik kembali tombol `Semua`. | Seluruh 3 destinasi unggulan kembali ditampilkan pada grid. | Ketiga kartu destinasi muncul kembali secara utuh. | **PASS** |
| **TC-04** | Modal Detail Destinasi | Mengklik tombol `Detail Destinasi` pada kartu atau tombol `Rekomendasi Populer` di Hero. | Modal pop-up terbuka dengan animasi, menampilkan kategori, deskripsi lengkap, lokasi, jam buka, dan kisaran harga tiket. | Modal tampil dengan informasi lengkap sesuai destinasi yang dipilih. | **PASS** |
| **TC-05** | Menutup Modal Detail | Mengklik tombol `Tutup`, ikon `X`, atau area gelap di luar kotak modal. | Modal tertutup dengan halus dan pengguna kembali ke halaman utama. | Modal langsung tertutup tanpa error. | **PASS** |
| **TC-06** | Akses Rute Tidak Valid (Negatif) | Mengakses URL yang tidak terdaftar, misalnya `/halaman-tidak-ada`. | Aplikasi tidak crash dan menampilkan halaman 404 bawaan Next.js. | Halaman *404 Not Found* tampil normal. | **PASS** |
| **TC-07** | Responsivitas Layar Mobile | Membuka website pada ukuran layar ponsel (`< 768px`). | Tata letak grid berubah dari 3 kolom menjadi 1 kolom vertikal tanpa terpotong ke samping. | Tampilan menyesuaikan layar ponsel dengan rapi. | **PASS** |

## Ringkasan Hasil Pengujian
- **Total Test Case:** 7
- **Lulus (PASS):** 7 (100%)
- **Gagal (FAIL):** 0 (0%)
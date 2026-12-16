# KatalogWisata.id — Katalog Wisata Nusantara

Aplikasi web modern bertema katalog destinasi wisata Indonesia yang dibangun menggunakan **Next.js 16 (App Router)**, **Tailwind CSS**, **shadcn/ui**, **Motion**, dan **Lucide React** sebagai luaran Praktikum Pemrograman Web (IFRWP5151).

**Live Deployment (Vercel):** [https://web-katalog-wisata.vercel.app]  
**Laporan Pengujian Black-Box:** [TESTING.md]

## 1. Fitur Utama Aplikasi
- **Hero Section Modern:** Tampilan tema gelap (*Dark Mode*) dengan efek sorotan cahaya **Spotlight** ala Aceternity UI.
- **Kartu Destinasi Interaktif:** Daftar destinasi wisata unggulan menggunakan komponen `Card` dan `Badge` dari `shadcn/ui` yang dilengkapi animasi hover **Motion** (`AnimatedCard`).
- **Filter Kategori:** Penyaringan destinasi secara langsung berdasarkan kategori (`Semua`, `Pegunungan`, `Bahari`, `Konservasi`).
- **Modal Detail Destinasi:** Pop-up interaktif yang menampilkan deskripsi lengkap, lokasi, jam operasional, dan kisaran harga tiket masuk.
- **Desain Responsif:** Menyesuaikan tampilan desktop maupun perangkat mobile.

## 2. Teknologi yang Digunakan (Tech Stack)
- **Framework:** Next.js 16 (App Router, React 19, TypeScript)
- **Styling & UI:** Tailwind CSS, shadcn/ui, Aceternity UI Style (`Spotlight`, `AnimatedCard`)
- **Animasi & Ikon:** Motion (`motion/react`), Lucide React
- **Deployment:** Vercel Cloud Platform

## 3. Panduan Instalasi Lokal

Pastikan komputer Anda sudah terpasang **Node.js (v18 atau terbaru)** dan **Git**.

1. Clone repositori ini ke komputer lokal:  
   `git clone [https://github.com/juanz99/web-katalog-wisata.git]`
2. Masuk ke direktori proyek:  
   `cd web-katalog-wisata`
3. Instal seluruh dependensi proyek:  
   `npm install`
4. Jalankan server pengembangan (development):  
   `npm run dev`
5. Buka browser dan akses `http://localhost:3000`.
6. *(Opsional)* Untuk menguji mode production di lokal, jalankan:  
   `npm run build` lalu `npm run start`

## 4. Batasan Sistem (System Limitations)
- Data destinasi wisata masih bersifat statis di sisi klien (*frontend-only*) dan belum terhubung ke basis data eksternal.
- Belum mendukung fitur pencarian kata kunci (*search bar*) maupun halaman admin untuk tambah/ubah/hapus data destinasi.
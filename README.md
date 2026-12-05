<p align="center">
  <img src="public/images/logo-clearn.png" alt="CLEARN Logo" width="200"/>
</p>

<h1 align="center">CLEARN</h1>
<h3 align="center">Collaborative Learning Education And Resource Network</h3>

<p align="center">
  Platform pembelajaran daring kolaboratif yang memungkinkan instruktur membuat kursus, mengelola materi, serta mahasiswa belajar secara interaktif dengan sistem kuis, proyek akhir, dan sertifikat.
</p>

<p align="center">
  <a href="#fitur-aplikasi">Fitur</a> •
  <a href="#cara-setup-di-lokal">Instalasi</a> •
  <a href="#cara-mengakses">Akses</a> •
  <a href="#teknologi-yang-digunakan">Teknologi</a>
</p>

---

## 📖 Deskripsi Aplikasi

**CLEARN** adalah platform pembelajaran daring (e-learning) yang dirancang untuk mendukung proses belajar mengajar secara kolaboratif. Aplikasi ini menyediakan infrastruktur lengkap mulai dari pembuatan kursus oleh instruktur, pengelolaan materi dan kuis, hingga pelacakan progress belajar mahasiswa.

### 🎯 Tujuan

- Menyediakan platform pembelajaran daring yang terintegrasi dan mudah diakses.
- Memfasilitasi instruktur dalam membuat, mengelola, dan menjual kursus secara daring.
- Memberikan pengalaman belajar yang interaktif bagi mahasiswa melalui materi, kuis, dan proyek akhir.

### 👥 Pengguna

| Aktor | Deskripsi |
|-------|-----------|
| **Admin** | Mengelola seluruh aspek platform termasuk verifikasi instruktur, kategori, kursus, dan keuangan. |
| **Instruktur** | Membuat dan mengelola kursus, mengunggah materi, membuat kuis, serta menilai mahasiswa. |
| **Mahasiswa** | Mendaftar, mengikuti kursus, mengakses materi, mengerjakan kuis, dan mendapatkan sertifikat. |

---

## ✨ Fitur Aplikasi

### 🔧 Admin

| Fitur | Deskripsi |
|-------|-----------|
| Dashboard | Ringkasan statistik pengguna, kursus, dan keuangan |
| Verifikasi Instruktur | Menyetujui atau menolak pendaftaran instruktur baru |
| Kelola Pengguna | Melihat dan mengelola data seluruh pengguna |
| Kelola Kategori | CRUD kategori kursus |
| Persetujuan Kursus | Meninjau, menyetujui, atau menolak kursus dari instruktur |
| Keuangan | Memantau transaksi dan pendapatan platform |

### 🎓 Instruktur

| Fitur | Deskripsi |
|-------|-----------|
| Dashboard | Statistik kursus, siswa, dan pendapatan |
| Kelola Kursus | CRUD kursus (draf, verifikasi, publikasi) |
| Kelola Sesi & Materi | Mengatur sesi pembelajaran dan mengunggah materi pelajaran |
| Kelola Kuis | Membuat, mengedit, dan menghapus kuis beserta soal dan opsi jawaban |
| Kelola Proyek Akhir | Membuat proyek akhir dan menilai pengumpulan mahasiswa |
| Penilaian | Menilai hasil kuis dan proyek akhir mahasiswa |
| Kelola Peserta | Melihat daftar mahasiswa yang terdaftar di kursus |
| Keuangan | Melihat pendapatan dari kursus yang dijual |

### 📚 Mahasiswa

| Fitur | Deskripsi |
|-------|-----------|
| Registrasi & Login | Mendaftar akun baru sebagai mahasiswa |
| Jelajahi Kursus | Mencari dan melihat detail kursus yang tersedia |
| Enroll Kursus | Mendaftar ke kursus (gratis atau berbayar via Midtrans) |
| Akses Materi | Membaca dan melihat materi pelajaran per sesi |
| Mengerjakan Kuis | Menjawab soal kuis dengan batas waktu |
| Submit Proyek Akhir | Mengumpulkan hasil proyek akhir |
| Sertifikat | Melihat, mengklaim, dan mengunduh sertifikat kelulusan |
| Riwayat Pembayaran | Melihat riwayat transaksi pembelian kursus |
| Rating Kursus | Memberikan penilaian terhadap kursus yang diikuti |
| Progress Belajar | Memantau progres penyelesaian materi dan kuis |

---

## 🛠️ Cara Setup di Lokal

### Prasyarat

- [PHP](https://www.php.net/) >= 8.3
- [Composer](https://getcomposer.org/)
- [Node.js](https://nodejs.org/) >= 18.x
- [MySQL](https://www.mysql.com/) atau MariaDB
- Web server (Apache/Nginx) atau gunakan `php artisan serve`

### Instalasi

```bash
# 1. Clone repository
git clone https://github.com/Prodi-TRPL/2B-Pagi-2026-Web-CLEARN.git

# 2. Masuk ke folder project
cd CLEARN

# 3. Install dependency PHP
composer install

# 4. Install dependency Node.js
npm install

# 5. Salin file konfigurasi environment
copy .env.example .env

# 6. Generate application key
php artisan key:generate

# 7. Konfigurasi database di file .env
#    Buka file .env dan sesuaikan pengaturan berikut:
#    DB_CONNECTION=mysql
#    DB_HOST=127.0.0.1
#    DB_PORT=3306
#    DB_DATABASE=clearn
#    DB_USERNAME=root
#    DB_PASSWORD=

# 8. Jalankan migrasi database
php artisan migrate

# 9. Jalankan seeder untuk data awal
php artisan db:seed

# 10. Buat symbolic link untuk storage
php artisan storage:link

# 11. Jalankan Vite untuk compile aset frontend (terminal terpisah)
npm run dev

# 12. Jalankan server Laravel (terminal terpisah)
php artisan serve
```

> 💡 **Tips:** Jalankan `npm run dev` dan `php artisan serve` di terminal terpisah agar keduanya berjalan bersamaan.

---

## 🔑 Cara Mengakses

Buka browser dan akses aplikasi melalui:

```
http://127.0.0.1:8000
```

### Akun Seeder

Setelah menjalankan `php artisan db:seed`, Anda dapat login menggunakan akun berikut:

| Aktor | Email | Password |
|-------|-------|----------|
| Admin | `admin@gmail.com` | `password123` |
| Instruktur | `arif@gmail.com` | `password123` |
| Instruktur | `alya@gmail.com` | `password123` |
| Instruktur | `rivo@gmail.com` | `password123` |
| Instruktur | `aysel@gmail.com` | `password123` |
| Instruktur | `fai@gmail.com` | `password123` |
| Instruktur | `asa@gmail.com` | `password123` |
| Mahasiswa | `test@example.com` | `password123` |

---

## 🧰 Teknologi yang Digunakan

### Backend

| Teknologi | Versi | Keterangan |
|-----------|-------|------------|
| PHP | >= 8.3 | Bahasa pemrograman utama |
| Laravel | 13.x | Framework PHP |
| MySQL | - | Database relasional |

### Frontend

| Teknologi | Versi | Keterangan |
|-----------|-------|------------|
| Tailwind CSS | 4.x | Utility-first CSS framework |
| Alpine.js | 3.x | Framework JavaScript ringan |
| Vite | 8.x | Build tool untuk aset frontend |

### Package Tambahan

| Package | Keterangan |
|---------|------------|
| [barryvdh/laravel-dompdf](https://github.com/barryvdh/laravel-dompdf) | Generasi PDF (sertifikat) |
| [midtrans/midtrans-php](https://github.com/Midtrans/midtrans-php) | Integrasi payment gateway Midtrans |
| [simplesoftwareio/simple-qrcode](https://github.com/SimpleSoftwareIO/simple-qrcode) | Generasi QR Code |
| [intervention/image](https://github.com/Intervention/image) | Manipulasi gambar |
| [laravel/breeze](https://github.com/laravel/breeze) | Autentikasi scaffolding |

---

## 📁 Struktur Folder

```
CLEARN/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/          # Controller panel admin
│   │   │   ├── Auth/           # Controller autentikasi
│   │   │   ├── Mentor/         # Controller panel instruktur
│   │   │   └── Student/        # Controller panel mahasiswa
│   │   └── Middleware/         # Middleware role & auth
│   └── Models/                 # Model Eloquent
├── database/
│   ├── migrations/             # Skema database
│   └── seeders/                # Data sampel & awal
├── public/
│   └── images/                 # Aset gambar publik
├── resources/
│   └── views/
│       ├── admin/              # View panel admin
│       ├── auth/               # View autentikasi
│       ├── landing/            # View halaman landing
│       ├── mentor/             # View panel instruktur
│       ├── student/            # View panel mahasiswa
│       └── settings/           # View pengaturan profil
├── routes/
│   └── web.php                 # Definisi route aplikasi
└── vite.config.js              # Konfigurasi Vite
```

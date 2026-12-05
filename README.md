# PPDB Online

Aplikasi **PPDB Online (Penerimaan Peserta Didik Baru)** merupakan aplikasi berbasis web yang digunakan untuk mempermudah calon peserta didik dalam melakukan pendaftaran secara online. Aplikasi ini dibuat menggunakan PHP Native, MySQL, Bootstrap, dan JavaScript.

## 📌 Deskripsi Aplikasi

PPDB Online menyediakan formulir pendaftaran digital yang memungkinkan calon peserta didik mengisi data diri, memilih jurusan, serta menentukan alamat tempat tinggal berdasarkan wilayah administratif Indonesia.

Sistem juga menyediakan halaman konfirmasi sebelum data dikirim dan halaman hasil pendaftaran setelah data berhasil disimpan.

## 🎯 Tujuan

- Mempermudah proses pendaftaran calon peserta didik.
- Mengurangi penggunaan formulir pendaftaran secara manual.
- Mempermudah pengelolaan dan penyimpanan data pendaftaran.
- Meminimalkan kesalahan pengisian data melalui validasi formulir.
- Menyediakan informasi hasil pendaftaran secara langsung.

## ⚙️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| PHP Native | Pemrosesan data dan logika aplikasi |
| MySQL / MariaDB | Penyimpanan data pendaftaran |
| HTML5 | Struktur halaman web |
| CSS3 | Pengaturan tampilan |
| Bootstrap 5 | Desain antarmuka responsif |
| JavaScript | Interaksi dan validasi formulir |
| JSON | Penyimpanan data wilayah Indonesia |
| PDO | Koneksi dan pengolahan database |

## ✨ Fitur Aplikasi

1. **Halaman Utama**
   - Menampilkan informasi PPDB Online.
   - Menampilkan pilihan jurusan RPL dan TKJ.
   - Menyediakan tombol untuk memulai pendaftaran.

2. **Formulir Pendaftaran**
   - Mengisi identitas calon peserta didik.
   - Mengisi informasi tempat dan tanggal lahir.
   - Memilih jenis kelamin.
   - Memilih asal sekolah.
   - Memilih jurusan yang tersedia.

3. **Alamat Dinamis**
   - Memilih provinsi.
   - Memilih kabupaten/kota berdasarkan provinsi.
   - Memilih kecamatan berdasarkan kabupaten/kota.
   - Memilih desa/kelurahan berdasarkan kecamatan.
   - Mengisi detail alamat secara manual.

4. **Konfirmasi Pendaftaran**
   - Menampilkan ringkasan data sebelum dikirim.
   - Memberikan kesempatan untuk memeriksa kembali data.
   - Memungkinkan calon peserta didik kembali dan mengedit data sebelum konfirmasi akhir.

5. **Validasi Data**
   - Memastikan kolom wajib telah diisi.
   - Memastikan NISN terdiri dari 10 digit.
   - Memastikan NISN tidak terdaftar sebelumnya.
   - Memvalidasi nomor telepon dan pilihan jurusan.

6. **Hasil Pendaftaran**
   - Menampilkan informasi keberhasilan pendaftaran.
   - Menampilkan nama lengkap, NISN, dan jurusan.
   - Menampilkan tanggal serta nomor pendaftaran.

## 🗂️ Struktur Folder

```text
ppdb/
│
├── index.php
├── formulir.php
├── koneksi.php
├── proses.php
├── hasil.php
├── README.md
│
├── wilayah/
│   ├── provinsi.json
│   ├── kabupaten.json
│   ├── kecamatan.json
│   └── desa.json
│
└── assets/
    ├── css/
    │   └── style.css
    │
    └── js/
        └── script.js
```

## 💾 Database

Nama database: `db_ppdb`

Nama tabel: `pendaftaran`

Struktur tabel yang digunakan:

| Nama Kolom | Tipe Data |
|---|---|
| id | INT, Primary Key, Auto Increment |
| nama_lengkap | VARCHAR(100) |
| nisn | VARCHAR(10), Unique |
| tempat_lahir | VARCHAR(50) |
| tanggal_lahir | DATE |
| jenis_kelamin | VARCHAR(20) |
| alamat | TEXT |
| asal_sekolah | VARCHAR(100) |
| no_hp | VARCHAR(15) |
| jurusan | VARCHAR(10) |
| Tanggal_daftar | TIMESTAMP |

Seluruh informasi alamat, mulai dari provinsi hingga detail alamat, disimpan dalam satu kolom `alamat`.

## 🚀 Cara Menjalankan Aplikasi

1. Pastikan XAMPP sudah terpasang.
2. Aktifkan Apache dan MySQL melalui XAMPP Control Panel.
3. Salin folder aplikasi ke direktori:

   `C:\xampp\htdocs\`

4. Pastikan nama folder aplikasi adalah `ppdb`.
5. Buka phpMyAdmin melalui:

   `http://localhost/phpmyadmin`

6. Buat database dengan nama `db_ppdb`.
7. Buat tabel `pendaftaran` sesuai struktur database di atas.
8. Buka file `koneksi.php` dan sesuaikan konfigurasi database jika diperlukan.
9. Pastikan seluruh file JSON tersedia di dalam folder `wilayah`.
10. Jalankan aplikasi melalui browser:

   `http://localhost/ppdb`

## 🔄 Alur Penggunaan Aplikasi

```text
Halaman Utama
      |
      v
Formulir Pendaftaran
      |
      v
Pengisian Data Calon Siswa
      |
      v
Konfirmasi Data
      |
      v
Proses Penyimpanan
      |
      v
Hasil Pendaftaran
```

## 🔒 Keamanan dan Validasi

Aplikasi menerapkan beberapa mekanisme dasar untuk menjaga ketepatan data, antara lain:

- Validasi input pada sisi pengguna dan server.
- Penggunaan PDO Prepared Statements untuk pengolahan database.
- Pengecekan NISN agar tidak terjadi pendaftaran ganda.
- Penggunaan `htmlspecialchars()` untuk membantu mencegah penyisipan HTML berbahaya saat menampilkan data.

## 👨‍💻 Pengembang

**Proyek:** PPDB Online  
**Kategori:** Aplikasi Penerimaan Peserta Didik Baru  
**Platform:** Website  
**Bahasa Pemrograman:** PHP, HTML, CSS, dan JavaScript  
**Database:** MySQL / MariaDB

---

*PPDB Online — Mempermudah proses pendaftaran peserta didik baru secara digital.*
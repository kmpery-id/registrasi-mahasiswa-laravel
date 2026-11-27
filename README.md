<h1 align="center">🎓 Registrasi Mahasiswa (Laravel)</h1>
<p align="center">
  Aplikasi registrasi mahasiswa dengan pendaftaran akun, login, dan<br>
  <b>pembatasan akses berdasarkan peran</b> (admin dan user) memakai middleware Laravel.<br>
  <i>Tugas Kuliah Pemrograman Web Berbasis Framework (TPWF) · Universitas Dipa Makassar</i>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Laravel_13-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/Blade-F05340?style=flat-square&logo=laravel&logoColor=white" alt="Blade">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
</p>

> 🔒 Source code bersifat **private**. Repo ini adalah etalase project: deskripsi, fitur, dan tangkapan layar.

![Dashboard admin](screenshots/dashboard.png)

## Fitur Utama

- **Daftar akun & login**: bisa masuk memakai username atau email, dengan opsi "Ingat saya".
- **Form registrasi mahasiswa**: nama, NIM, email, program studi, dan alamat, dengan validasi.
- **Peran pengguna**: akun yang mendaftar berstatus *user*, sedangkan *admin* bisa mengakses semua menu.
- **Middleware**: `guest`, `auth`, dan `admin` membatasi halaman sesuai status login dan peran. Setiap halaman menampilkan route dan middleware yang aktif sebagai bahan belajar.
- **Dashboard admin**: ringkasan jumlah registrasi dan akun, serta data akun user.
- **Mode gelap/terang.**

## Tangkapan Layar

| Login | Daftar Akun |
|---|---|
| ![Login](screenshots/login.png) | ![Daftar](screenshots/daftar.png) |

| Data Registrasi | Data Akun User (Admin) |
|---|---|
| ![Data registrasi](screenshots/data.png) | ![Data akun](screenshots/akun.png) |

<sub>Seluruh data mahasiswa pada tangkapan layar adalah data contoh.</sub>

## Teknologi

| Bagian | Teknologi |
|---|---|
| Framework | Laravel 13 (Blade, Eloquent, Middleware) |
| Antarmuka | Tailwind CSS |
| Database | MySQL |

---

<p align="center">Dibuat oleh <a href="https://github.com/kmpery-id">Km Pery Permana</a> · Makassar</p>

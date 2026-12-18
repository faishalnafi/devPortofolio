# DevPortofolio

Aplikasi web portofolio pengembang dan blog berbasis **Laravel 8** yang dilengkapi halaman beranda, portofolio, registrasi/SSO, serta aset template dashboard **WowDash**.

## Fitur & Rute Utama

- `/` — Halaman utama (*Home Page*)
- `/portofolio` — Halaman daftar portofolio (*Portofolio Page*)
- `/sso` — Halaman registrasi / SSO (*Register Page*)
- `/default` — Halaman bawaan Laravel

## Tech Stack

- **Backend**: PHP `^7.3|^8.0`, Laravel Framework `^8.75`, Laravel Sanctum
- **Frontend**: Blade Templates, Vite / Laravel Mix, WowDash Bootstrap HTML Template
- **Database**: MySQL / MariaDB

## Instalasi Lokal

1. Jalankan `composer install` dan `npm install`.
2. Salin `.env.example` menjadi `.env`, lalu jalankan `php artisan key:generate`.
3. Sesuaikan konfigurasi database di `.env` dan jalankan `php artisan migrate`.
4. Jalankan server lokal:
   ```bash
   php artisan serve
   ```

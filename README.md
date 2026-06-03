# auth-demo — Laravel Authentication & Breeze

Aplikasi web berbasis **Laravel 11** dengan sistem autentikasi lengkap menggunakan **Laravel Breeze** (Blade stack). Proyek ini mencakup fitur login, register, reset password, manajemen profil, serta halaman admin berbasis role.

---

## Requirements

Pastikan PC kamu sudah terinstall:

| Tools | Versi Minimum |
|---|---|
| PHP | >= 8.2 |
| Composer | >= 2.x |
| Node.js & npm | >= 18.x |
| MySQL / MariaDB | >= 8.0 |
| Git | Latest |

---

## Langkah Instalasi & Menjalankan Project

### 1. Clone Repository

```bash
git clone https://github.com/username/auth-demo.git
cd auth-demo
```

### 2. Install Dependencies PHP

```bash
composer install
```

### 3. Install Dependencies Frontend

```bash
npm install
```

### 4. Salin File Environment

```bash
cp .env.example .env
```

### 5. Generate Application Key

```bash
php artisan key:generate
```

### 6. Konfigurasi Database

Buat database baru bernama `auth_demo` di MySQL/phpMyAdmin, kemudian buka file `.env` dan sesuaikan bagian berikut:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=auth_demo
DB_USERNAME=root
DB_PASSWORD=
```

### 7. Jalankan Migrasi Database

```bash
php artisan migrate
```

### 8. Build Frontend Assets

```bash
# Untuk production
npm run build

# Atau untuk development (dengan hot reload)
npm run dev
```

### 9. Jalankan Development Server

```bash
php artisan serve
```

Akses aplikasi di **http://localhost:8000** 🎉

---

## Set Role Admin (Opsional)

Jika ingin mencoba fitur halaman **Admin**, daftarkan akun terlebih dahulu melalui `/register`, kemudian jalankan perintah berikut:

```bash
php artisan tinker
```

Lalu di dalam tinker:

```php
User::where('email', 'emailkamu@example.com')->update(['role' => 'admin']);
exit
```

---

## Konfigurasi Email (Opsional)

Fitur **reset password** membutuhkan konfigurasi SMTP. Isi bagian berikut di file `.env`:

```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=emailkamu@gmail.com
MAIL_PASSWORD=app-password-gmail
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=emailkamu@gmail.com
MAIL_FROM_NAME="Auth Demo"
```

> **Tidak ingin setup email?** Biarkan `MAIL_MAILER=log` — link reset password akan tersimpan di `storage/logs/laravel.log` untuk keperluan testing.

---

## Fitur yang Tersedia

| URL | Fitur | Role |
|---|---|---|
| `/register` | Daftar akun baru (dengan field No. HP) | Public |
| `/login` | Login | Public |
| `/dashboard` | Halaman utama setelah login | User, Admin |
| `/profile` | Edit profil & No. HP | User, Admin |
| `/forgot-password` | Reset password via email | Public |
| `/admin` | Daftar semua user | Admin only |

---

## Role User

| Role | Akses |
|---|---|
| `user` | Dashboard, Profile |
| `admin` | Dashboard, Profile, `/admin` |

---

## Tech Stack

- **Framework** — Laravel 11.x
- **Auth Starter Kit** — Laravel Breeze (Blade stack)
- **Frontend Styling** — Tailwind CSS
- **Database** — MySQL
- **Template Engine** — Blade

---

## Struktur Direktori Penting

```
auth-demo/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/                  # Controller login, register, dll
│   │   │   ├── AdminController.php    # Controller halaman admin
│   │   │   └── ProfileController.php  # Controller halaman profil
│   │   ├── Middleware/
│   │   │   └── AdminMiddleware.php    # Middleware cek role admin
│   │   └── Requests/
│   │       ├── Auth/LoginRequest.php
│   │       └── ProfileUpdateRequest.php
│   └── Models/
│       └── User.php
├── database/
│   └── migrations/                    # Semua file migrasi
├── resources/
│   └── views/
│       ├── auth/                      # View login, register, dll
│       ├── profile/                   # View edit profil
│       ├── admin/                     # View halaman admin
│       └── dashboard.blade.php
└── routes/
    ├── web.php
    └── auth.php
```

---

## Troubleshooting

**Error: `php artisan key:generate` gagal**
Pastikan file `.env` sudah dibuat dari langkah ke-4.

**Error: `SQLSTATE[HY000] [1049] Unknown database`**
Pastikan database `auth_demo` sudah dibuat di MySQL sebelum menjalankan migrasi.

**Halaman tampil tanpa styling (CSS tidak muncul)**
Jalankan `npm run build` atau `npm run dev` terlebih dahulu.

**Akses `/admin` muncul error 403**
Akun yang digunakan belum memiliki role `admin`. Ikuti langkah [Set Role Admin](#-set-role-admin-opsional) di atas.

---

## Lisensi

Project ini dibuat untuk keperluan tugas mata kuliah **Pemrograman Web**.

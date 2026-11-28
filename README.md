
```markdown
# Setup Laravel + Filament + Blueprint di GitHub Codespaces

Panduan ini berisi langkah-langkah konfigurasi environment, instalasi Laravel, Laravel Blueprint, dan Filament untuk pengembangan aplikasi yang efisien di GitHub Codespaces.

## 📋 Daftar Isi
1. [Konfigurasi Devcontainer](#1-konfigurasi-devcontainer)
2. [Verifikasi Environment & Git LFS](#2-verifikasi-environment--git-lfs)
3. [Instalasi Laravel](#3-instalasi-laravel)
4. [Konfigurasi Laravel Blueprint](#4-konfigurasi-laravel-blueprint)
5. [Instalasi & Konfigurasi Filament](#5-instalasi--konfigurasi-filament)
6. [Troubleshooting](#6-troubleshooting)

---

## 1. Konfigurasi Devcontainer

Buat struktur direktori dan file konfigurasi untuk Codespaces:

```bash
# Buat file .gitignore awal
touch .gitignore
echo ".devcontainer/" >> .gitignore

# Buat direktori dan file devcontainer
mkdir -p .devcontainer && touch .devcontainer/Dockerfile .devcontainer/devcontainer.json
```

### ` .devcontainer/Dockerfile `
```dockerfile
FROM mcr.microsoft.com/devcontainers/php:8.4

# Install dependensi sistem untuk kompilasi ekstensi
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
&& apt-get install -y libicu-dev libzip-dev libpng-dev libjpeg-dev libfreetype6-dev libwebp-dev \
&& apt-get clean -y && rm -rf /var/lib/apt/lists/*

# Konfigurasi dan install ekstensi PHP wajib Laravel & Filament
RUN docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
&& docker-php-ext-install -j$(nproc) intl zip gd bcmath pdo_mysql
```

### ` .devcontainer/devcontainer.json `
```json
{
  "name": "Laravel Filament PHP 8.4",
  "build": {
    "dockerfile": "Dockerfile"
  },
  "forwardPorts": [8000],
  "postCreateCommand": "composer install",
  "remoteEnv": {
    "XDEBUG_MODE": "off"
  }
}
```

> **💡 Aksi:** Lakukan **Rebuild Container** di GitHub Codespaces setelah menyimpan file di atas.

---

## 2. Verifikasi Environment & Git LFS

Pastikan ekstensi PHP telah terinstal dengan benar:
```bash
php -m | grep -E "intl|gd|pdo_mysql|zip|bcmath"
# Output yang diharapkan: bcmath, gd, intl, pdo_mysql, zip
```

Jika mengalami kesulitan saat commit pertama (misalnya batas ukuran file), inisialisasi Git LFS:
```bash
sudo apt update && sudo apt install git-lfs
git lfs install
git push origin main:main
```

---

## 3. Instalasi Laravel

Instal Laravel di root direktori repositori tanpa menimpa folder `.devcontainer`:

```bash
# 1. Install Laravel ke folder sementara
composer create-project laravel/laravel temp-laravel

# 2. Pindahkan semua file (termasuk hidden files) ke root
shopt -s dotglob
mv temp-laravel/* .
rmdir temp-laravel

# 3. Tambahkan kembali .devcontainer ke .gitignore 
# (karena proses create-project menimpa file .gitignore bawaan)
echo ".devcontainer/" >> .gitignore

# 4. Uji jalannya Laravel
php artisan serve
```

> **💡 Aksi:** Commit dan push perubahan. Pastikan di repositori GitHub, file Laravel sudah ada dan folder `.devcontainer` **tidak** terbawa (diabaikan).

---

## 4. Konfigurasi Laravel Blueprint

Instal Blueprint dan abaikan file konfigurasinya dari version control:

```bash
composer require -W --dev laravel-shift/blueprint
echo '/draft.yaml' >> .gitignore
echo '/.blueprint' >> .gitignore
```

### Modifikasi Migrasi Bawaan
1. Buka file `0001_01_01_000000_create_users_table.php`.
2. **Hapus** blok `Schema::create('users', ...)` dan `Schema::dropIfExists('users')`.
3. **Rename** file tersebut menjadi `0001_01_01_000000_create_auth_table.php`.
4. **Hapus** file `app/Models/User.php`.

### Generate & Build Blueprint
Jalankan perintah berikut dan isi file `draft.yaml` yang dihasilkan:

```bash
php artisan blueprint:new
```

Isi `draft.yaml` dengan skema berikut:
```yaml
models:
  User:
    name: string
    email: string unique
    email_verified_at: timestamp nullable
    password: string
    remember_token: rememberToken
    role: string default:user
    is_active: boolean default:true
```

Jalankan build:
```bash
php artisan blueprint:build
```

---

## 5. Instalasi & Konfigurasi Filament

Instal Filament dan panel admin:
```bash
composer require filament/filament -W
php artisan filament:install --panels
```

### Update Model `app/Models/User.php`
Ganti isi file dengan kode berikut untuk mengintegrasikan autentikasi Filament:

```php
<?php

namespace App\Models;

use Filament\Models\Contracts\FilamentUser;
use Filament\Panel;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable implements FilamentUser
{
    use HasFactory, Notifiable;

    protected $fillable = [
        'name',
        'email',
        'password',
        'role',
        'is_active',
    ];

    protected $hidden = [
        'password',
        'remember_token',
    ];

    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
            'is_active' => 'boolean',
        ];
    }

    public function canAccessPanel(Panel $panel): bool
    {
        return $this->is_active;
    }
}
```

### Update Middleware di `bootstrap/app.php`
Tambahkan konfigurasi `trustProxies` di dalam closure `withMiddleware`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: '*');
})
```

### Uji Coba
```bash
php artisan serve
```
Buat user admin (jika belum ada) via `php artisan make:filament-user`, lalu pastikan login ke panel Filament berhasil.

---

## 6. Troubleshooting

Jika terjadi kendala saat `git push` (misalnya error file besar atau LFS):
```bash
sudo apt update && sudo apt install git-lfs
git lfs install
git push origin main:main
```

---
*Dibuat untuk kebutuhan pengembangan aplikasi yang efisien, ringkas, dan terstruktur.*
```

---

<div align="center">

<img src="resources/assets/logo_rohis.png" alt="Logo ROHIS SMKN 8 Jember" width="180" />

# 🕌 ROHIS SMKN 8 JEMBER

### Portal Informasi, Media Edukasi & Manajemen Organisasi Rohis

Platform web resmi untuk memperkenalkan profil organisasi, mempublikasikan artikel dakwah/edukasi, menginformasikan jadwal kegiatan serta pengumuman, mendokumentasikan galeri, dan mengelola administrasi internal pengurus.

![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Pest](https://img.shields.io/badge/Pest-4.x-F0547A?style=for-the-badge&logo=pestphp&logoColor=white)

</div>

---

## Daftar Isi

- [Tentang Proyek](#tentang-proyek)
- [Alur Kerja Sistem](#alur-kerja-sistem)
- [Fitur Utama Berdasarkan Peran](#fitur-utama-berdasarkan-peran)
- [Fitur Unggulan Lainnya](#fitur-unggulan-lainnya)
- [Tim Pengembang](#tim-pengembang)
- [Arsitektur & Struktur Proyek](#arsitektur--struktur-proyek)
- [Tech Stack & Persyaratan Sistem](#tech-stack--persyaratan-sistem)
- [Panduan Instalasi & Setup Lokal](#panduan-instalasi--setup-lokal)
- [Akun Bawaan (Default Credentials)](#akun-bawaan-default-credentials)
- [Perintah Tambahan & Development](#perintah-tambahan--development)
- [Catatan Pengembangan](#catatan-pengembangan)
- [Lisensi](#lisensi)

---

## Tentang Proyek

**ROHIS SMKN 8 Jember** adalah platform web yang mendukung **Multi-Role** (Pengunjung/Publik, Admin, Superadmin), dilengkapi sistem moderasi artikel (`draft` → `pending` → `published` / `rejected`), *soft delete* & pemulihan data (*trash*), serta konversi gambar otomatis ke format WebP.

*Sorotan Utama:*

- Portal publik untuk profil organisasi, artikel, program kerja, kegiatan, pengumuman, dan galeri
- Alur moderasi konten berjenjang: Admin menulis → Superadmin meninjau → tayang publik
- Manajemen arsip aman dengan *soft delete*, *restore*, dan *force delete*
- Optimasi gambar otomatis (WebP) dan *caching* untuk performa halaman publik

---

## Alur Kerja Sistem

Alur utama sistem berfokus pada moderasi publikasi artikel serta distribusi informasi organisasi ke halaman publik:

```mermaid
flowchart TD
    A["Admin: Tulis Artikel<br/>(Trix Editor + Kategori + Thumbnail)"] --> B["Status: pending"]
    B --> C{"Superadmin: Tinjau & Kurasi"}
    C -->|Approve| D["Status: published<br/>(catat approved_by & approved_at)"]
    C -->|Reject| E["Status: rejected"]
    C -->|Simpan sebagai Draft| F["Status: draft"]
    D --> G["Tayang di /artikel & Beranda<br/>(filter kategori, pencarian, urutan)"]
    G --> H["Dihapus → Trash (Soft Delete)"]
    H --> I["Restore"]
    H --> J["Hapus Permanen (Force Delete)"]
```

| Tahap | Aktor | Deskripsi |
| --- | --- | --- |
| 1. Pembuatan Konten | Admin | Menulis artikel melalui rich text editor, memilih kategori, dan mengunggah thumbnail; artikel otomatis masuk antrean moderasi (`pending`). |
| 2. Moderasi & Persetujuan | Superadmin | Meninjau artikel masuk dan menentukan status (`published`, `rejected`, atau `draft`) dengan pencatatan eksekutor & waktu persetujuan. |
| 3. Publikasi Informasi | Superadmin | Mengelola program kerja, aktivitas/kegiatan, pengumuman (dengan batas `expires_at`), profil organisasi, serta struktur pengurus. |
| 4. Distribusi ke Publik | Sistem | Menampilkan konten aktif & terpublikasi di halaman publik (`/`, `/artikel`, `/program`, `/aktivitas`, `/pengumuman`, `/galeri`, `/struktur-organisasi`, `/profil/visi-misi`). |
| 5. Pengarsipan Data | Admin / Superadmin | Menghapus data secara aman (*soft delete*), memulihkan data dari *trash*, atau menghapus permanen bila diperlukan. |

---

## Fitur Utama Berdasarkan Peran

### 🌐 Pengunjung / Publik (Landing Page)

| Fitur | Deskripsi |
| --- | --- |
| **Beranda** (`/`) | Ringkasan profil, visi & misi, program unggulan, artikel terbaru, pengumuman aktif, kegiatan mendatang, dan galeri dokumentasi. |
| **Artikel & Media Edukasi** (`/artikel`) | Daftar artikel `published` dengan filter kategori, pencarian kata kunci, pengurutan (terbaru/terlama), dan pemuatan AJAX + *caching*. |
| **Detail Artikel** (`/artikel/{slug}`) | Membaca artikel lengkap beserta rekomendasi artikel lainnya. |
| **Program Kerja** (`/program`) | Daftar dan detail program kerja Rohis. |
| **Aktivitas / Kegiatan** (`/aktivitas`) | Daftar kegiatan beserta detail informasi dan dokumentasi galeri terkait. |
| **Pengumuman** (`/pengumuman`) | Informasi pengumuman aktif (otomatis menyaring yang sudah melewati `expires_at`) & halaman detail. |
| **Galeri Dokumentasi** (`/galeri`) | Koleksi foto dokumentasi kegiatan Rohis. |
| **Struktur Organisasi** (`/struktur-organisasi`) | Informasi jajaran pengurus organisasi. |
| **Profil & Visi Misi** (`/profil/visi-misi`) | Halaman pengenalan organisasi, visi, dan misi Rohis SMKN 8 Jember. |

### 🛡️ Admin (Pengurus / Kontributor)

| Fitur | Deskripsi |
| --- | --- |
| **Dashboard Admin** (`/admin/dashboard`) | Ringkasan informasi panel Admin. |
| **Manajemen Artikel Saya** | Buat, lihat, ubah, dan hapus postingan milik sendiri dengan filter status (`published`, `pending`, `rejected`, `draft`), kategori, dan pencarian. |
| **Manajemen Galeri** | Tambah, ubah, hapus (*soft delete*), *restore*, dan hapus permanen dokumentasi galeri. |
| **Manajemen Tugas & Kategori Tugas** | CRUD kategori tugas dan daftar tugas internal (To Do, In Progress, Done). |
| **Manajemen Pengguna** | Kelola data pengguna dan fitur reset password. |
| **Pengaturan Profil** | Ubah email dan ganti password akun secara mandiri. |

### 👑 Superadmin (Administrator Utama)

| Fitur | Deskripsi |
| --- | --- |
| **Dashboard Superadmin** (`/superadmin/dashboard`) | Ringkasan kontrol dan navigasi seluruh modul. |
| **Moderasi & Manajemen Artikel** | Kelola seluruh artikel lintas pengguna, filter aktif/nonaktif, *trash*, *restore*, *force delete*, serta aksi Approve, Reject, dan Draft. |
| **Kategori Artikel** | CRUD kategori (`categories`) dan relasi kategori postingan (`posts-categories`). |
| **Manajemen Pengumuman** | CRUD pengumuman lengkap dengan *soft delete*, *restore*, dan *force delete*. |
| **Manajemen Aktivitas / Kegiatan** | CRUD kegiatan (*upcoming* / *done*) dengan *soft delete*, *restore*, dan *force delete*. |
| **Manajemen Program Kerja** | CRUD program kerja dengan *soft delete*, *restore*, dan *force delete*. |
| **Manajemen Galeri** | CRUD dokumentasi galeri dengan dukungan *trash* & *restore*. |
| **Manajemen Profil Organisasi** | Kelola konten profil (`about`, `vision`, `mission`, `structure`). |
| **Manajemen Struktur Pengurus** | CRUD data pengurus (`organizer`) beserta *soft delete*, *restore*, dan *force delete*. |
| **Manajemen Pengguna** | Kelola akun Admin & Superadmin serta reset password. |

---

## Fitur Unggulan Lainnya

- 🖼️ **Konversi Gambar Otomatis ke WebP** — Trait `UploadsImage` otomatis mengonversi unggahan JPEG, PNG, dan GIF ke format `.webp` (kualitas 80%) agar hemat penyimpanan dan lebih cepat dimuat di halaman publik.
- ✍️ **Rich Text Editor (Trix)** — Terintegrasi dengan `tonysm/rich-text-laravel` dan Trix untuk penulisan konten artikel, program, dan pengumuman yang kaya format.
- 🗑️ **Soft Deletes, Trash & Restore** — Mendukung pengarsipan aman pada modul artikel, pengumuman, aktivitas, program, galeri, dan struktur pengurus.
- ⚡ **Caching & AJAX Partial Loading** — Daftar artikel publik menggunakan `Cache::remember` dan pemuatan partial grid via AJAX untuk mempercepat respons filter dan pencarian.
- 🗂️ **Storage Fallback Route** — Menyediakan route fallback `storage/{path}` untuk memastikan file di `storage/app/public` tetap dapat diakses dengan baik.
- 🧩 **UI Modern & Dark Mode** — Panel admin dibangun dengan Tailwind CSS v4 dan Preline UI yang responsif serta mendukung mode terang/gelap.

---

## Tim Pengembang

<!-- Sesuaikan nama, role, dan tautan GitHub sesuai tim kamu -->
<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/username1">
        <img src="https://github.com/username1.png?size=100" width="90" alt="Nama Developer 1" /><br />
        <sub><b>Nama Developer 1</b></sub>
      </a><br />
      <sub>Role</sub>
    </td>
    <td align="center">
      <a href="https://github.com/username2">
        <img src="https://github.com/username2.png?size=100" width="90" alt="Nama Developer 2" /><br />
        <sub><b>Nama Developer 2</b></sub>
      </a><br />
      <sub>Role</sub>
    </td>
  </tr>
</table>

---

## Arsitektur & Struktur Proyek

Menggunakan struktur Laravel 12 yang terorganisasi berdasarkan peran (Landing, Admin, Superadmin) serta dukungan *Usecase Pattern* untuk sebagian logika bisnis (Task, TaskCategory, User):

```text
rohis/
├── app/
│   ├── Constants/                # Konstanta status, role, response, dan nama tabel
│   │   ├── ActivitiesStatusConst.php
│   │   ├── DatabaseConst.php
│   │   ├── ResponseConst.php
│   │   ├── TaskStatusConst.php
│   │   └── UserConst.php
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/            # Controller panel Admin
│   │   │   ├── Landing/          # Controller halaman publik (LandingController)
│   │   │   ├── Superadmin/       # Controller panel Superadmin
│   │   │   └── AuthController.php
│   │   └── Presenter/            # Standardisasi response
│   ├── Models/                   # Model Eloquent (Posts, Activities, Programs, dll.)
│   ├── Traits/
│   │   └── UploadsImage.php      # Auto-convert gambar ke WebP
│   └── Usecase/                  # Business Logic Layer (Task, TaskCategory, User)
├── database/
│   ├── migrations/               # Skema tabel database
│   └── seeders/                  # DatabaseSeeder untuk akun awal
├── resources/
│   ├── css/                      # Styling Tailwind CSS v4
│   ├── js/                       # Script frontend, Preline UI, Trix, dll.
│   └── views/
│       ├── _landing/             # Tampilan publik (beranda, artikel, program, dll.)
│       ├── _admin/               # Tampilan panel Admin & halaman login
│       ├── _superadmin/          # Tampilan panel Superadmin
│       ├── components/           # Komponen Blade reusable
│       └── partials/             # Potongan view pendukung
└── routes/
    └── web.php                   # Rute publik, autentikasi, admin, dan superadmin
```

---

## Tech Stack & Persyaratan Sistem

### Persyaratan Lingkungan

| Komponen | Versi Minimum |
| --- | --- |
| PHP | 8.2+ (disarankan 8.3+) |
| Database | MySQL / MariaDB (atau SQLite untuk pengujian lokal) |
| Composer | 2.x |
| Node.js / NPM atau Bun | Node 18+ & NPM 9+ / Bun |

### Teknologi yang Digunakan

<div align="center">

<table>
  <tr>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/laravel/laravel-original.svg" width="60" height="60" alt="Laravel" />
      <br /><b>Laravel 12</b>
    </td>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/php/php-original.svg" width="60" height="60" alt="PHP" />
      <br /><b>PHP 8.2+</b>
    </td>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/tailwindcss/tailwindcss-original.svg" width="60" height="60" alt="Tailwind CSS" />
      <br /><b>Tailwind CSS v4</b>
    </td>
    <td align="center" width="130">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/vitejs/vitejs-original.svg" width="60" height="60" alt="Vite" />
      <br /><b>Vite 7</b>
    </td>
  </tr>
</table>

</div>

| Kategori | Teknologi |
| --- | --- |
| **Backend Framework** | Laravel 12 |
| **Frontend Engine** | Blade + Tailwind CSS v4 + Preline UI |
| **Rich Text & UI Helper** | Trix (`tonysm/rich-text-laravel`), Flatpickr, Toastify JS |
| **Livewire Helper** | `livewire/blaze` |
| **Build Tool** | Vite 7 |
| **Testing** | Pest 4 |

---

## Panduan Instalasi & Setup Lokal

**1. Clone repository**

```bash
git clone https://github.com/username/rohis.git
cd rohis
```

**2. Pasang dependensi PHP & frontend**

```bash
composer install
npm install
# atau jika menggunakan Bun:
# bun install
```

**3. Konfigurasi environment**

```bash
# Windows PowerShell
copy .env.example .env
# Linux / macOS / Bash
cp .env.example .env
```

Sesuaikan koneksi database di `.env`:

```env
APP_NAME="Rohis SMKN 8 Jember"
APP_URL=http://localhost:8000
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_rohis
DB_USERNAME=root
DB_PASSWORD=
```

**4. Generate application key**

```bash
php artisan key:generate
```

**5. Migrasi & seeder database**

```bash
php artisan migrate --seed
```

**6. Buat symlink storage** (wajib agar gambar artikel, galeri, kegiatan, dan program tampil)

```bash
php artisan storage:link
```

**7. Build aset frontend**

```bash
npm run build
# atau: bun run build
```

**8. Jalankan server**

```bash
php artisan serve
```

🌐 Aplikasi siap diakses di `http://localhost:8000`

---

## Akun Bawaan (Default Credentials)

Setelah menjalankan `DatabaseSeeder`:

| Peran | Email | Password | Akses URL |
| --- | --- | --- | --- |
| Superadmin | `asd@asd.asd` | `asdasd` | `/login` ➔ `/superadmin/dashboard` |
| Admin | Dibuat melalui menu Manajemen User | Sesuai input | `/login` ➔ `/admin/dashboard` |

> ⚠️ **Penting:** Segera ubah email dan password bawaan setelah deployment ke lingkungan produksi.

---

## Perintah Tambahan & Development

| Perintah | Fungsi |
| --- | --- |
| `composer setup` | Instalasi awal otomatis (composer, `.env`, key, migrate, bun install & build). |
| `composer dev` | Jalankan server, queue listener, Laravel Pail, dan Vite bersamaan. |
| `npm run dev` / `bun run dev` | Jalankan hot reload Vite. |
| `composer test` / `php artisan test` | Jalankan pengujian Pest. |
| `php artisan optimize:clear` | Bersihkan cache konfigurasi, route, dan view. |

---

## Catatan Pengembangan

- `php artisan storage:link` wajib dijalankan setelah instalasi awal, karena gambar artikel, galeri, kegiatan, dan program disimpan di disk `public` (`storage/app/public`).
- Status artikel mengikuti alur `pending` → `published`/`rejected`/`draft`; hanya status `published` yang tampil di halaman publik.
- Modul dengan *soft delete* (artikel, pengumuman, aktivitas, program, galeri, struktur pengurus) menyediakan *trash* sebagai lapisan aman sebelum penghapusan permanen (`forceDelete`).

---

## Lisensi

Proyek ini dikembangkan untuk keperluan internal organisasi **ROHIS SMKN 8 Jember**. Hubungi tim pengembang untuk ketentuan penggunaan atau kontribusi lebih lanjut.

<div align="center">

© 2026 ROHIS SMKN 8 Jember. All Rights Reserved.

</div>

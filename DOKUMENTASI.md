# Dokumentasi Proyek TEPO (Teman Bipolar)

## 1. Ringkasan Proyek

TEPO (Teman Bipolar) adalah aplikasi web berbasis Laravel untuk membantu penderita gangguan bipolar mencatat perubahan suasana hati harian, tingkat energi, durasi jam tidur, dan kepatuhan konsumsi obat sesuai resep masing-masing. Aplikasi ini juga menyajikan laporan evaluasi 2 minggu yang dapat dicetak menjadi PDF, rekomendasi aktivitas koping sesuai fase suasana hati, serta ruang demo konsultasi sebaya dengan perlindungan anonimitas dua arah antara pasien dan mahasiswa psikologi.

| Keterangan | Detail |
| --- | --- |
| Nama Aplikasi | TEPO (Teman Bipolar) |
| Mata Kuliah / Kelas | Integrasi Framework / IT-48-04 |
| Institusi | Program Studi S1 Informatika, Fakultas Informatika, Universitas Telkom |
| Website Produksi | https://tepo-bipolar.freedev.app |
| Repository GitHub | https://github.com/fnenaz/tepo |
| Kontributor | `fnenaz` (Muhammad Fachrial, NIM 103032400127) dan `jenniferkhuang` |

---

## 2. Spesifikasi Teknologi

| Komponen | Teknologi | Keterangan |
| --- | --- | --- |
| Backend Framework | Laravel 13 | Arsitektur MVC, Eloquent ORM, Form Requests, Middleware RBAC |
| Bahasa Pemrograman | PHP >= 8.3 | Lokal: PHP 8.3.36 (Laragon), Produksi: PHP 8.4.27 (InfinityFree) |
| Basis Data | MySQL / MariaDB | 15 tabel relasional dengan *foreign key* dan *cascade delete* |
| Frontend | Laravel Blade & Tailwind CSS | Antarmuka bersih tanpa emotikon |
| Visualisasi Grafik | Chart.js 4.4.1 | Grafik garis mood dan energi serta grafik batang durasi tidur |
| Pengujian Otomatis | PHPUnit 12 | `php artisan test` menggunakan SQLite `:memory:` |
| Pengujian API | Postman | Koleksi `TEPO_Postman_Collection.json` (7 folder, 22 endpoint) |
| Hosting Produksi | InfinityFree | Subdomain `tepo-bipolar.freedev.app` |

---

## 3. Fitur Utama dan Aturan Sistem

### 3.1 Autentikasi dan Hak Akses (RBAC)
Sistem membagi pengguna ke dalam tiga peran melalui `App\Http\Middleware\RoleMiddleware`:
- `patient`: mengakses pencatatan harian, daftar resep pribadi, laporan 2 minggu, dan konsultasi anonim.
- `counselor` (DEMO): mahasiswa psikologi yang mengakses antrean dan ruang obrolan konsultasi anonim.
- `admin`: mengelola pustaka rekomendasi koping untuk fase manik dan depresi (serta dapat mengakses rute lintas peran untuk kebutuhan operasional).

Registrasi publik hanya menerima peran `patient` atau `counselor`. Akun pasien baru yang mendaftar dimulai dari kondisi kosong tanpa data contoh, sehingga seluruh catatan diisi sendiri oleh pasien. Halaman login produksi juga tidak menampilkan daftar akun pengujian cepat.

### 3.2 Pencatatan Multi-Mood dan Energi Harian
Pasien dapat mencatat suasana hati lebih dari satu kali dalam satu hari sesuai sesi waktu (`Pagi`, `Siang`, `Sore`, `Malam`) beserta jam pencatatan (`entry_time`) dan catatan pemicu (`daily_notes`).

Skala mood klinis yang digunakan adalah `-3` sampai `+3`:

| Skor | Keterangan | Pemetaan Fase Sistem | Skor Konversi (1-10) |
| --- | --- | --- | --- |
| -3 | Sangat rendah / depresi | `depressive` | 1 |
| -2 | Rendah | `depressive` | 3 |
| -1 | Agak turun | `sad` | 4 |
| 0 | Stabil | `neutral` | 5 |
| +1 | Agak tinggi | `happy` | 7 |
| +2 | Tinggi | `manic` | 8 |
| +3 | Sangat tinggi / sulit dikendalikan | `manic` | 10 |

Skala tingkat energi (`energy_level`) menggunakan rentang `1` sampai `5`:
- `1`: Sangat lemas
- `2`: Lemas
- `3`: Cukup / normal
- `4`: Berenergi
- `5`: Sangat berenergi

Setiap entri mood dengan fase `manic` atau `depressive` secara otomatis dikaitkan dengan hingga 3 rekomendasi koping aktif dari tabel `coping_recommendations`.

### 3.3 Pencatatan Jam Tidur Harian
Setiap pasien memiliki satu catatan tidur per tanggal (`sleep_logs`). Pasien dapat mengisi langsung total jam tidur (`duration_hours`, misalnya `7.5`) atau jam mulai tidur dan jam bangun (sistem menghitung durasi otomatis termasuk tidur yang melewati tengah malam), kualitas tidur (`1` sampai `5`), serta catatan tidur. Pembaruan catatan tidur pada tanggal yang sama dilakukan dengan pencarian `whereDate(...)` lalu `update()` agar tidak memicu konflik *unique constraint*.

### 3.4 Manajemen Multi-Resep dan Log Minum Obat
Setiap jenis obat memiliki entri resep terpisah di tabel `prescriptions` (nama obat, dosis, aturan pakai/frekuensi, nama dokter, instruksi khusus, dan status aktif). Pada pencatatan harian (`medication_logs`), pasien dapat memilih obat dari daftar resep aktif atau mengisi secara manual, lalu menentukan status kepatuhan:
- `on_time`: diminum tepat waktu sesuai resep (Ya).
- `missed`: dosis terlewat atau tidak diminum (jumlah tercatat otomatis diset `0`).
- `overdose`: diminum melebihi dosis resep (memicu peringatan evaluasi klinis).

### 3.5 Laporan Klinis 2 Minggu dan Cetak PDF
Halaman `/patient/reports` mendukung filter rentang `7`, `14`, dan `30` hari (bawaan `14` hari). Ringkasan dihitung otomatis:
- Hari yang sudah diisi dan total sesi mood.
- Rata-rata mood (skala `-3` s/d `+3`).
- Mood terendah dan tertinggi.
- Rata-rata jam tidur.
- Jumlah hari minum obat dengan status `on_time`.

Laporan juga menampilkan evaluasi sistem otomatis (`weekly_evaluations`) dengan presisi `avg_mood_score` dua desimal (`decimal:2`), grafik Chart.js, tabel kronologis harian, serta fungsi cetak PDF melalui dialog print browser (`window.print()`).

### 3.6 Konsultasi Sebaya Anonim Dua Arah (DEMO)
Fitur konsultasi menerapkan anonimitas dua arah (*double-blind anonymity*) menggunakan kode hash SHA-256 deterministik pada model `User`:
- Identitas pasien yang tampil di sisi mahasiswa psikologi hanya berupa kode `Pasien Anonim #PA-XXXXX`.
- Identitas mahasiswa psikologi yang tampil di sisi pasien hanya berupa kode `Pendamping Sebaya #PS-XXXXX` beserta fokus pendampingannya.
- Nama asli, alamat email, dan nomor telepon tidak dikirim maupun ditampilkan kepada lawan bicara, baik pada halaman web maupun respons REST API.
- Saat memulai sesi baru, pasien dapat memilih pendamping secara manual berdasarkan kode atau membiarkan sistem memilih secara acak otomatis.

### 3.7 Panel Administrator
Admin dapat melihat jumlah pasien terdaftar, jumlah pendamping sebaya, serta menambah atau menghapus item rekomendasi koping (`manic`/`depressive`, kategori `activity`, `music`, atau `video`).

---

## 4. Struktur Proyek

```text
tepo/
|-- app/
|   |-- Http/
|   |   |-- Controllers/
|   |   |   |-- Api/TepoApiController.php       # 22 endpoint REST API JSON
|   |   |   |-- Auth/LoginController.php        # Login dan logout web
|   |   |   |-- Auth/RegisterController.php     # Registrasi web
|   |   |   |-- ConsultationController.php      # Konsultasi anonim web
|   |   |   |-- DashboardController.php         # Dispatcher dan dashboard 3 role
|   |   |   |-- Patient/DailyLogController.php  # CRUD mood, tidur, resep, obat
|   |   |   `-- Patient/ReportController.php    # Laporan grafik dan evaluasi
|   |   |-- Middleware/
|   |   |   |-- ApiTokenAuth.php                # Auth Bearer / X-API-Token / Session
|   |   |   `-- RoleMiddleware.php              # Pembatasan peran (HTML & JSON 401/403)
|   |   `-- Requests/Auth/                      # Validasi form login dan register
|   `-- Models/
|       |-- ChatMessage.php
|       |-- Consultation.php
|       |-- CopingRecommendation.php
|       |-- DailyEntry.php
|       |-- MedicationLog.php
|       |-- MoodRecommendation.php
|       |-- Prescription.php
|       |-- SleepLog.php
|       |-- User.php
|       `-- WeeklyEvaluation.php
|-- bootstrap/app.php                           # Routing web/api, middleware, JSON error
|-- database/
|   |-- migrations/                             # 10 file migrasi (15 tabel MySQL)
|   `-- seeders/
|       |-- CopingRecommendationSeeder.php      # Master saran koping manik & depresi
|       `-- DatabaseSeeder.php                  # Akun demo & 14 hari data contoh
|-- public/
|   |-- images/                                 # Aset logo TEPO
|   |-- index.php
|   |-- .htaccess
|   `-- robots.txt
|-- resources/views/
|   |-- layouts/auth.blade.php
|   |-- auth/                                   # login.blade.php, register.blade.php
|   |-- dashboard/                              # patient, counselor, admin
|   |-- patient/                                # reports, consultations
|   `-- consultations/chat.blade.php
|-- routes/
|   |-- web.php                                 # Rute antarmuka web
|   `-- api.php                                 # Rute REST API (/api/*)
|-- tests/Feature/
|   |-- ExampleTest.php                         # Uji redirect / dan halaman auth
|   `-- TepoClinicalFeatureTest.php             # 7 skenario pengujian fitur & regresi
|-- phpunit.xml                                 # Konfigurasi test (SQLite :memory:)
`-- TEPO_Postman_Collection.json                # Koleksi pengujian API Postman
```

---

## 5. Skema Basis Data (15 Tabel MySQL)

Basis data terdiri dari 10 tabel domain TEPO dan 5 tabel sistem bawaan Laravel.

### 5.1 Tabel Domain TEPO (10 Tabel)

| No | Tabel | Fungsi Utama | Relasi / Kendala Penting |
| --- | --- | --- | --- |
| 1 | `users` | Akun pengguna (`patient`, `counselor`, `admin`), profil, dan kredensial terenkripsi | `email` unik |
| 2 | `daily_entries` | Catatan multi-mood harian (`period`, `entry_time`, `mood_level`, `energy_level`, `mood`, `mood_score`, `daily_notes`) | `user_id` -> `users.id` (cascade), index `(user_id, entry_date)` (tidak unik per hari) |
| 3 | `sleep_logs` | Jam mulai tidur, jam bangun, durasi jam, kualitas (`1-5`), dan catatan | `user_id` -> `users.id` (cascade), unik `(user_id, log_date)` |
| 4 | `prescriptions` | Daftar resep obat aktif per pasien (`medication_name`, `dosage`, `frequency`, `prescribing_doctor`, `instructions`, `is_active`) | `user_id` -> `users.id` (cascade) |
| 5 | `medication_logs` | Log konsumsi obat harian (`prescription_rule`, `quantity_taken`, `scheduled_time`, `status`, `notes`) | `user_id` -> `users.id` (cascade), `prescription_id` -> `prescriptions.id` (set null), index `(user_id, log_date)` |
| 6 | `coping_recommendations` | Master rekomendasi koping (`phase`: `manic`/`depressive`, `type`: `activity`/`music`/`video`, `title`, `description`, `url`, `is_active`) | Tidak memiliki *foreign key* |
| 7 | `mood_recommendations` | Tabel penghubung antara entri mood harian dan rekomendasi koping yang disarankan | `daily_entry_id` -> `daily_entries.id` (cascade), `coping_recommendation_id` -> `coping_recommendations.id` (cascade) |
| 8 | `weekly_evaluations` | Ringkasan evaluasi otomatis (`avg_mood_score` `decimal(4,2)`, `avg_sleep_hours`, `medication_compliance_pct`, `manic_days`, `depressive_days`, `urgent_control`, `system_recommendation`) | `user_id` -> `users.id` (cascade), unik `(user_id, week_start)` |
| 9 | `consultations` | Sesi konsultasi anonim (`status`: `pending`/`active`/`completed`/`cancelled`, `scheduled_at`, `notes`) | `patient_id` -> `users.id` (cascade), `counselor_id` -> `users.id` (cascade) |
| 10 | `chat_messages` | Riwayat pesan dalam sesi konsultasi (`message`, `is_read`) | `consultation_id` -> `consultations.id` (cascade), `sender_id` -> `users.id` (cascade) |

### 5.2 Tabel Sistem Laravel (5 Tabel)

| No | Tabel | Fungsi |
| --- | --- | --- |
| 11 | `migrations` | Riwayat migrasi yang sudah dijalankan |
| 12 | `password_reset_tokens` | Token reset kata sandi |
| 13 | `sessions` | Penyimpanan sesi pengguna (`SESSION_DRIVER=database`) |
| 14 | `cache` | Penyimpanan cache aplikasi |
| 15 | `cache_locks` | Kunci atomik untuk cache |

---

## 6. Daftar Rute Web dan REST API

### 6.1 Ringkasan Rute Web (`routes/web.php`)

| Akses | Method & Path | Keterangan |
| --- | --- | --- |
| Publik | `GET /` | Redirect ke `/dashboard` jika sudah login, atau `/login` jika belum |
| Tamu (`guest`) | `GET/POST /login`, `GET/POST /register` | Halaman dan proses masuk serta pendaftaran |
| Login (`auth`) | `POST /logout`, `GET /dashboard` | Keluar sesi dan pengarah dashboard sesuai peran |
| Login (`auth`) | `GET /consultations/{id}`, `POST /consultations/{id}/messages`, `PATCH /consultations/{id}/status` | Ruang chat anonim (dibatasi pemilik sesi atau admin) |
| Pasien (`role:patient`) | `GET /patient/dashboard` | Dashboard pencatatan harian dan ringkasan 14 hari |
| Pasien (`role:patient`) | `POST /patient/mood`, `DELETE /patient/mood/{id}` | Tambah dan hapus sesi mood |
| Pasien (`role:patient`) | `POST /patient/sleep` | Simpan atau perbarui jam tidur harian |
| Pasien (`role:patient`) | `POST /patient/prescriptions`, `DELETE /patient/prescriptions/{id}` | Tambah dan hapus resep obat pribadi |
| Pasien (`role:patient`) | `POST /patient/medication`, `DELETE /patient/medication/{id}` | Catat dan hapus log konsumsi obat |
| Pasien (`role:patient`) | `POST /patient/seed-sample` | Memuat 14 hari sampel klinis dan 3 resep standar (opsional) |
| Pasien (`role:patient`) | `GET /patient/reports` | Laporan 7/14/30 hari, grafik Chart.js, dan cetak PDF |
| Pasien (`role:patient`) | `GET/POST /patient/consultations` | Daftar dan pembuatan sesi konsultasi anonim |
| Konselor (`role:counselor`) | `GET /counselor/dashboard` | Antrean sesi pendampingan pasien anonim |
| Admin (`role:admin`) | `GET /admin/dashboard`, `POST /admin/recommendations`, `DELETE /admin/recommendations/{id}` | Manajemen pustaka rekomendasi koping |

### 6.2 Mekanisme Autentikasi REST API (`ApiTokenAuth`)
Grup rute `/api/*` berjalan tanpa CSRF (`ValidateCsrfToken`) dengan dukungan cookie sesi terenkripsi (`EncryptCookies`, `AddQueuedCookiesToResponse`, `StartSession`). Middleware `api.auth` menerima salah satu metode berikut:
1. Header `Authorization: Bearer <token>` (token dihasilkan oleh `Crypt::encryptString` saat `POST /api/login` atau `POST /api/register`).
2. Header `X-API-Token: <token>`.
3. Session cookie aktif dari Postman Cookie Jar.

Jika kedua metode tidak valid atau tidak dikirim, endpoint mengembalikan HTTP `401` dalam format JSON.

### 6.3 Daftar Lengkap Endpoint REST API (`routes/api.php`, 22 Endpoint)

| No | Method | Endpoint | Middleware | Fungsi |
| --- | --- | --- | --- | --- |
| 1 | `POST` | `/api/register` | Publik | Registrasi akun baru (`patient` atau `counselor`), mengembalikan `201` + `token` |
| 2 | `POST` | `/api/login` | Publik | Login dengan email dan kata sandi, mengembalikan `200` + `token` |
| 3 | `GET` | `/api/me` | `api.auth` | Profil pengguna aktif beserta `anonymous_code` |
| 4 | `POST` | `/api/logout` | `api.auth` | Keluar dari sesi aktif |
| 5 | `GET` | `/api/patient/dashboard` | `api.auth`, `role:patient` | Ringkasan 14 hari, mood hari ini, tidur, resep aktif, dan log obat hari ini |
| 6 | `POST` | `/api/patient/mood` | `api.auth`, `role:patient` | Catat sesi mood baru (`-3` s/d `+3`), energi (`1-5`), dan koping otomatis |
| 7 | `DELETE` | `/api/patient/mood/{id}` | `api.auth`, `role:patient` | Hapus satu entri mood milik pasien |
| 8 | `POST` | `/api/patient/sleep` | `api.auth`, `role:patient` | Simpan (`201`) atau perbarui (`200`) catatan tidur harian |
| 9 | `GET` | `/api/patient/prescriptions` | `api.auth`, `role:patient` | Daftar resep obat aktif milik pasien |
| 10 | `POST` | `/api/patient/prescriptions` | `api.auth`, `role:patient` | Tambah resep obat baru |
| 11 | `DELETE` | `/api/patient/prescriptions/{id}` | `api.auth`, `role:patient` | Hapus resep obat milik pasien |
| 12 | `POST` | `/api/patient/medication` | `api.auth`, `role:patient` | Catat konsumsi obat (berdasarkan `prescription_id` atau input manual) |
| 13 | `DELETE` | `/api/patient/medication/{id}` | `api.auth`, `role:patient` | Hapus satu log konsumsi obat |
| 14 | `GET` | `/api/patient/reports` | `api.auth`, `role:patient` | Laporan klinis (`?days=7\|14\|30`), evaluasi mingguan, dan statistik obat |
| 15 | `GET` | `/api/consultations` | `api.auth` | Daftar sesi konsultasi dengan kode samaran dua arah |
| 16 | `POST` | `/api/consultations` | `api.auth`, `role:patient` | Mulai sesi konsultasi anonim baru |
| 17 | `GET` | `/api/consultations/{id}` | `api.auth` | Detail sesi dan daftar pesan tanpa identitas asli lawan bicara |
| 18 | `POST` | `/api/consultations/{id}/messages` | `api.auth` | Kirim pesan pada ruang konsultasi anonim |
| 19 | `PATCH` | `/api/consultations/{id}/status` | `api.auth` | Ubah status sesi (`active`, `completed`, `cancelled`) |
| 20 | `GET` | `/api/admin/recommendations` | `api.auth`, `role:admin` | Daftar semua rekomendasi koping |
| 21 | `POST` | `/api/admin/recommendations` | `api.auth`, `role:admin` | Tambah rekomendasi koping baru |
| 22 | `DELETE` | `/api/admin/recommendations/{id}` | `api.auth`, `role:admin` | Hapus rekomendasi koping |

### 6.4 Panduan Pengujian dengan Postman
1. Pastikan MySQL Laragon dan server Laravel (`php artisan serve` di `http://127.0.0.1:8000`) sedang berjalan.
2. Buka Postman, klik **Import**, lalu pilih file `TEPO_Postman_Collection.json` di root proyek.
3. Koleksi berisi 7 folder: `1. Autentikasi`, `2. Multi-Mood & Energi (-3 s/d +3)`, `3. Siklus Jam Tidur`, `4. Multi-Resep & Log Obat`, `5. Laporan Klinis 2 Minggu`, `6. Konsultasi Anonim Dua Arah (DEMO)`, dan `7. Admin Rekomendasi Koping`.
4. Jalankan **Login Pasien** (atau **Login Mahasiswa Psikologi / Admin**) terlebih dahulu. Script pengujian otomatis akan menyimpan nilai `{{token}}`, serta variabel ID (`{{mood_id}}`, `{{prescription_id}}`, `{{medication_log_id}}`, `{{consultation_id}}`, `{{recommendation_id}}`) untuk request berikutnya.

---

## 7. Panduan Instalasi dan Menjalankan Proyek di Lokal (Windows / Laragon)

### Prasyarat
- Laragon dengan PHP >= 8.3 dan MySQL 8.x aktif pada port `3306` (pastikan tidak bentrok dengan layanan Windows MySQL lain).
- Composer terpasang.

### Langkah Instalasi
```powershell
git clone https://github.com/fnenaz/tepo.git
cd tepo

composer install
Copy-Item .env.example .env
php artisan key:generate
```

Atur koneksi database pada file `.env` lokal:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=tepo
DB_USERNAME=root
DB_PASSWORD=
CACHE_STORE=file
SESSION_DRIVER=database
```

Buat database kosong bernama `tepo` di MySQL (melalui HeidiSQL atau phpMyAdmin), lalu jalankan migrasi, seeder, dan server lokal:
```powershell
php artisan migrate --seed
php artisan serve
```

Aplikasi dapat diakses di `http://127.0.0.1:8000`.

### Akun Seeder Lokal (Untuk Pengujian di Lingkungan Development)
Seluruh akun contoh dari `DatabaseSeeder.php` menggunakan kata sandi **`password123`**:

| Peran | Email | Keterangan |
| --- | --- | --- |
| Pasien | `pasien@tepo.test` | Sudah berisi 14 hari data contoh dan 3 resep obat standar |
| Konselor (DEMO) | `konselor1@tepo.test` | Pendamping sebaya anonim 1 |
| Konselor (DEMO) | `konselor2@tepo.test` | Pendamping sebaya anonim 2 |
| Admin | `admin@tepo.test` | Pengelola pustaka rekomendasi koping |

Catatan keamanan: jangan gunakan akun contoh dengan kata sandi bawaan ini untuk data pasien asli di lingkungan produksi.

---

## 8. Pengujian Otomatis (PHPUnit)

Konfigurasi pengujian di `phpunit.xml` menggunakan database `sqlite :memory:`, `CACHE_STORE=array`, `SESSION_DRIVER=array`, dan `LOG_CHANNEL=null` sehingga pengujian tidak mengubah database MySQL lokal.

Jalankan seluruh pengujian dari direktori proyek:
```powershell
php artisan test
```

Hasil pengujian terakhir: **9 tests, 85 assertions, 0 failed** (durasi 603 ms).

| No | File Test | Nama / Cakupan Pengujian |
| --- | --- | --- |
| 1 | `tests/Unit/ExampleTest.php` | Pengujian unit dasar aplikasi |
| 2 | `tests/Feature/ExampleTest.php` | Redirect `/` ke `/login` bagi tamu serta render `/login` dan `/register` (`200 OK`) |
| 3 | `tests/Feature/TepoClinicalFeatureTest.php` | `test_new_patient_account_starts_completely_empty` (akun pasien baru berawal dari 0 catatan) |
| 4 | `tests/Feature/TepoClinicalFeatureTest.php` | `test_patient_can_log_multiple_moods_in_a_single_day_with_clinical_scale` (3 sesi mood di tanggal sama dan koping otomatis) |
| 5 | `tests/Feature/TepoClinicalFeatureTest.php` | `test_patient_can_manage_multiple_prescriptions_and_log_medications` (multi-resep dan aturan pakai masing-masing) |
| 6 | `tests/Feature/TepoClinicalFeatureTest.php` | `test_two_week_clinical_report_calculates_accurate_summary_metrics` (akurasi ringkasan 14 hari) |
| 7 | `tests/Feature/TepoClinicalFeatureTest.php` | `test_double_blind_anonymity_in_counseling_hides_real_identities` (nama dan email asli tidak bocor ke lawan bicara) |
| 8 | `tests/Feature/TepoClinicalFeatureTest.php` | `test_rbac_and_idor_protection` (penolakan `401`, `403`, dan `404` lintas peran dan lintas pasien) |
| 9 | `tests/Feature/TepoClinicalFeatureTest.php` | `test_updating_sleep_and_generating_reports_multiple_times_same_day_succeeds_without_duplicate_error` (pembaruan tidur dan laporan berulang tanpa error *unique constraint*, serta presisi `decimal:2`) |

---

## 9. Ringkasan Deployment Produksi (InfinityFree)

Karena InfinityFree merupakan *shared hosting* tanpa SSH dan Composer CLI, struktur folder pada server disesuaikan sebagai berikut:

```text
htdocs/
|-- index.php           # Mengarah ke tepo_app/vendor/autoload.php & tepo_app/bootstrap/app.php
|-- .htaccess           # Rewrite Laravel + blokir akses publik ke tepo_app/ dan file sensitif
|-- favicon.ico
|-- robots.txt
|-- images/
`-- tepo_app/
    |-- app/
    |-- bootstrap/
    |-- config/
    |-- database/
    |-- resources/
    |-- routes/
    |-- storage/
    |   |-- app/private/
    |   |-- app/public/
    |   |-- framework/cache/data/
    |   |-- framework/sessions/
    |   |-- framework/views/
    |   `-- logs/
    |-- vendor/
    |-- artisan
    |-- composer.json
    `-- .env            # Diatur terpisah di server, tidak masuk Git
```

Hal penting yang perlu diperhatikan saat deployment ulang ke InfinityFree:
1. **Aturan keamanan `.htaccess`**: blokir akses langsung dari browser ke `^tepo_app(/.*)?$` dan file `^(\.env|composer\.json|composer\.lock|artisan)$`.
2. **Subfolder `storage/` wajib ada**: folder kosong seperti `storage/framework/views`, `storage/framework/sessions`, `storage/framework/cache/data`, dan `storage/logs` harus dibuat di server agar Laravel tidak memunculkan `InvalidArgumentException: Please provide a valid cache path`.
3. **Impor basis data SQL**: gunakan ekspor SQL UTF-8 tanpa BOM, tanpa `LOCK TABLES`, dengan kolasi `utf8mb4_unicode_ci`, dan urutan tabel mengikuti dependensi *foreign key* (tabel induk dibuat sebelum tabel anak) untuk menghindari error `#1005` di phpMyAdmin MariaDB.
4. **Konfigurasi `.env` produksi** (isi `APP_KEY` dan `DB_PASSWORD` langsung pada server, jangan pernah di-commit ke Git):
   ```env
   APP_NAME=TEPO
   APP_ENV=production
   APP_KEY=<diisi_kunci_aplikasi>
   APP_DEBUG=false
   APP_URL=https://tepo-bipolar.freedev.app

   DB_CONNECTION=mysql
   DB_HOST=sql202.infinityfree.com
   DB_PORT=3306
   DB_DATABASE=if0_43491146_tepo
   DB_USERNAME=if0_43491146
   DB_PASSWORD=<diisi_password_mysql_hosting>

   SESSION_DRIVER=database
   CACHE_STORE=file
   QUEUE_CONNECTION=sync
   LOG_LEVEL=error
   ```
5. **Hapus file uji sementara**: pastikan file pengecekan seperti `phpver.php` atau file placeholder `index2.html` bawaan InfinityFree sudah dihapus dari `htdocs/`.

---

## 10. Riwayat Kontribusi GitHub

Repositori `https://github.com/fnenaz/tepo` memuat 11 *commit* pada branch `main` dengan `.env`, `AGENTS.md`, `CLAUDE.md`, `vendor/`, dan `*.log` dikecualikan melalui `.gitignore`:

- `fnenaz` (8 commit): setup awal proyek dan migrasi, autentikasi dan RBAC, pencatatan multi-mood/tidur/multi-resep, laporan klinis 2 minggu, REST API dan koleksi Postman, pengujian PHPUnit, konfigurasi rute web, serta penghapusan kotak akun pengujian cepat dari halaman login produksi (`189b568`).
- `jenniferkhuang` (3 commit): tampilan autentikasi dan dashboard pasien, halaman laporan Chart.js dan panel admin, serta modul dan antarmuka konsultasi sebaya anonim dua arah.

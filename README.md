# Web HMRPL (Himpunan Mahasiswa Rekayasa Perangkat Lunak)

Repository resmi platform web **Himpunan Mahasiswa Rekayasa Perangkat Lunak (HMRPL) Telkom University**. Platform ini berfungsi sebagai pusat informasi organisasi, portal berita, dokumentasi kegiatan, serta kanal aspirasi mahasiswa.

Arsitektur menggunakan pendekatan **monorepo** yang memisahkan backend REST API (Laravel) dan frontend SPA (React).

---

## Arsitektur & Teknologi

### Backend (`/Backend-Laravel`)
- **Framework:** Laravel 10 / 11
- **Database:** MySQL
- **Autentikasi:** Laravel Sanctum (Token-based Auth)
- **Containerization & Server:** Docker, Nginx, PHP-FPM

### Frontend (`/Frontend-React`)
- **Library:** React.js
- **Routing:** React Router DOM
- **HTTP Client:** Axios
- **State Management:** React Context API
- **Styling:** Modular CSS

---

## Struktur Direktori

```text
.
├── Backend-Laravel/      # REST API & Database logic
│   ├── app/              # Models, Controllers, Services
│   ├── database/         # Migrations & Seeders
│   └── docker/           # Konfigurasi Nginx & runtime container
├── Frontend-React/       # User Interface (React)
│   ├── src/
│   │   ├── admin/        # Dashboard admin & manajemen konten
│   │   ├── components/   # Reusable UI components
│   │   ├── context/      # Auth & global state
│   │   └── pages/        # Public pages (Beranda, Berita, Galeri, Aspirasi)
│   └── public/           # Static assets
├── docker-compose.yml    # Orkestrasi local environment
└── README.md
```

---

## Fitur Utama

- **Publik:**
  - Profil Himpunan, Visi & Misi, Struktur Organisasi.
  - Berita dan pengumuman kegiatan terkini.
  - Galeri dokumentasi program kerja.
  - Form penyampaian aspirasi online.
  - Informasi Open Recruitment (Oprec) kepanitiaan/anggota.
  - Informasi apresiasi internal (Awarding).
- **Dashboard Admin:**
  - Autentikasi pengurus.
  - CMS Berita & Galeri kegiatan.
  - Manajemen konten Oprec & Awarding.
  - Inbox dan tracking aspirasi mahasiswa.

---

## Panduan Instalasi Lokal

### Prasyarat
- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/) & Docker Compose *(direkomendasikan)*
- Atau untuk instalasi native: PHP >= 8.2, Composer, Node.js (LTS), dan MySQL server.

---

### Opsi 1: Menggunakan Docker (Direkomendasikan)

1. **Clone repository:**
   ```bash
   git clone https://github.com/yudhapakel/WEB-HMRPL.git
   cd WEB-HMRPL
   ```

2. **Siapkan environment file backend:**
   ```bash
   cp Backend-Laravel/.env.example Backend-Laravel/.env
   ```
   *Catatan konfigurasi Docker:*
   - `DB_HOST=db` (sesuai nama service di `docker-compose.yml`)
   - `DB_DATABASE=hima_db`
   - `DB_USERNAME=sail`
   - `DB_PASSWORD=password`

3. **Jalankan container:**
   ```bash
   docker compose up -d --build
   ```

4. **Inisialisasi aplikasi backend:**
   ```bash
   docker compose exec app sh -c "composer install && php artisan key:generate && php artisan migrate --seed && php artisan storage:link"
   ```

5. **Akses service:**
   - **Frontend:** [http://localhost:3000](http://localhost:3000)
   - **Backend API:** [http://localhost:8080](http://localhost:8080)
   - **MySQL Host Port:** `33061`

---

### Opsi 2: Instalasi Manual (Native)

#### 1. Setup Backend
```bash
cd Backend-Laravel
cp .env.example .env
# Sesuaikan konfigurasi database di .env (DB_HOST=127.0.0.1, DB_PORT=3306, nama database lokal)

composer install
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve --port=8080
```

#### 2. Setup Frontend
Buka terminal baru:
```bash
cd Frontend-React
npm install
npm start
```
Frontend akan berjalan di [http://localhost:3000](http://localhost:3000).

---

## Alur Kontribusi

1. Fork repository ini atau buat branch baru dari `dev`:
   ```bash
   git checkout -b feat/nama-fitur
   ```
2. Lakukan perubahan dengan commit message yang deskriptif:
   ```bash
   git commit -m "feat(module): deskripsi perubahan"
   ```
3. Push ke branch Anda:
   ```bash
   git push origin feat/nama-fitur
   ```
4. Buka **Pull Request** ke branch `dev`.

---

## Lisensi

Proyek ini berada di bawah lisensi [MIT License](LICENSE).

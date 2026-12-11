![CI](https://github.com/Rafaelhtp/research-tracker-springboot/actions/workflows/ci.yml/badge.svg)

# Research Tracker 📊

**Research Tracker** adalah aplikasi web berbasis Spring Boot untuk mengelola, melacak, dan memvisualisasikan data penelitian beserta alokasi dana hibahnya. Pengguna dapat mendaftar dan login, mencatat penelitian (judul, tema, peneliti, tahun, sumber dan jumlah dana, cover gambar), lalu memantau performa penelitian lewat dashboard interaktif berisi grafik total dana per tahun dan distribusi tema, lengkap dengan filter dan pencarian.

**Tech stack:** Java 17 · Spring Boot 3.2 (Web, Data JPA, Security) · PostgreSQL · Thymeleaf · Maven · GitHub Actions · JUnit 5, Mockito, JaCoCo · H2 (test) · Tailwind CSS & Chart.js (frontend)

---

## Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Arsitektur Aplikasi](#arsitektur-aplikasi)
- [Environment Variables](#environment-variables)
- [Menjalankan Secara Lokal](#menjalankan-secara-lokal)
- [Testing & Coverage](#testing--coverage)
- [Screenshots](#screenshots)
- [Live Demo](#live-demo)

## Fitur Utama

- **Dashboard analitik**: grafik total dana per tahun, distribusi tema penelitian, dan statistik peneliti (Chart.js).
- **CRUD penelitian**: tambah, lihat detail, ubah, dan hapus data penelitian.
- **Upload cover**: unggah gambar cover atau poster untuk setiap penelitian (maksimal 5 MB).
- **Manajemen peneliti**: kelola data peneliti dan afiliasinya.
- **Autentikasi**: registrasi dan login pengguna dengan token sesi.
- **Filter & pencarian** berdasarkan judul, peneliti, atau tema.
- **i18n**: dukungan Bahasa Indonesia dan Inggris (`?lang=id` / `?lang=en`).
- **Data seeding**: data demo 2019–2025 terisi otomatis saat aplikasi pertama kali dijalankan.

## Arsitektur Aplikasi

Proyek ini memakai **Layered Architecture**. Setiap lapisan punya tanggung jawab yang jelas dan hanya bergantung pada lapisan di bawahnya.

```
HTTP Request
   │
   ▼
┌─────────────────────┐   DTO (request/response)
│  Controller Layer   │◄──────────────────────────┐
└─────────┬───────────┘                           │
          ▼                                       │
┌─────────────────────┐                           │
│   Service Layer     │───────────────────────────┘
└─────────┬───────────┘
          ▼
┌─────────────────────┐        ┌──────────────┐
│  Repository Layer   │───────►│  PostgreSQL  │
└─────────────────────┘        └──────────────┘
   (Spring Data JPA, Entity)
```

| Lapisan | Komponen | Tanggung Jawab |
|---|---|---|
| **Controller Layer** | `AuthController`, `DashboardController`, `ResearchController`, `ImageController` | Menangani HTTP request, memvalidasi input, dan me-render view Thymeleaf atau mengembalikan response (termasuk menyajikan file gambar unggahan). |
| **Service Layer** | `AuthService`, `ResearchService`, `StorageService` | Mengenkapsulasi logika bisnis: registrasi dan autentikasi berbasis token, operasi CRUD dan agregasi dana penelitian, serta manajemen penyimpanan file. |
| **Repository Layer** | `UserRepository`, `ResearchRepository`, `TokenRepository` | Abstraksi akses data ke PostgreSQL menggunakan Spring Data JPA, termasuk query turunan seperti pencarian berdasarkan email dan tema unik per pengguna. |
| **DTO Pattern** | `dto/request`: `LoginRequest`, `RegisterRequest`, `ResearchRequest`<br>`dto/response`: `ResearchResponse`, `ChartDataResponse` | Memisahkan model transfer data dari entitas database (`User`, `Research`, `AuthToken`) sehingga struktur tabel tidak bocor ke lapisan presentasi. |
| **Security & Exception Handling** | `SecurityConfig`, `WebMvcConfig`, `GlobalExceptionHandler` | `SecurityConfig` mengatur kontrol akses dan password encoder. `WebMvcConfig` mengatur resource handler `/uploads/**`, locale, dan message source. `GlobalExceptionHandler` menangani error secara terpusat, misalnya file terlalu besar dan exception umum. |

### Struktur Direktori

```
src/
├── main/
│   ├── java/com/rafaelnobel/researchtracker/
│   │   ├── config/         # SecurityConfig, WebMvcConfig, DataInitializer
│   │   ├── controller/     # Auth, Dashboard, Research, Image
│   │   ├── dto/
│   │   │   ├── request/    # LoginRequest, RegisterRequest, ResearchRequest
│   │   │   └── response/   # ResearchResponse, ChartDataResponse
│   │   ├── entity/         # User, Research, AuthToken
│   │   ├── Exception/      # GlobalExceptionHandler
│   │   ├── repository/     # UserRepository, ResearchRepository, TokenRepository
│   │   └── service/        # AuthService, ResearchService, StorageService
│   └── resources/
│       ├── application.properties       # profil default (produksi)
│       ├── application-dev.properties   # profil development
│       ├── static/                      # css, js, uploads/ (runtime, di-ignore Git)
│       └── templates/                   # view Thymeleaf
└── test/
    ├── java/...                         # 23 kelas test
    └── resources/application.properties # konfigurasi test (H2 in-memory)
```

## Environment Variables

Tidak ada kredensial yang di-hardcode di repository. Konfigurasi database dibaca dari environment variable:

| Variabel | Wajib | Default | Deskripsi | Contoh |
|---|---|---|---|---|
| `DB_PASSWORD` | ✅ Ya | *(tidak ada)* | Password user database PostgreSQL. Aplikasi gagal start jika tidak di-set. | `s3cr3t-p4ss` |
| `DB_URL` | Opsional | `jdbc:postgresql://localhost:5432/research_db` | JDBC URL database PostgreSQL. | `jdbc:postgresql://db.example.com:5432/research_db` |
| `DB_USERNAME` | Opsional | `postgres` | Username database PostgreSQL. | `research_app` |

Untuk GitHub Actions, tambahkan secret `DB_PASSWORD` di **Settings → Secrets and variables → Actions**. Workflow CI memakai secret ini untuk service PostgreSQL dan smoke test JAR.

### Profil Konfigurasi

| Profil | `ddl-auto` | Error detail | Kegunaan |
|---|---|---|---|
| *default* | `update` | stacktrace `never`, message `on_param` | Produksi/deployment: data tetap ada antar restart, tanpa kebocoran stacktrace. |
| `dev` | `create-drop` | stacktrace & message `always` | Development lokal: skema dibuat ulang tiap start dan data demo selalu fresh. |

## Menjalankan Secara Lokal

**Prasyarat:** JDK 17+, Maven 3.9+, dan PostgreSQL yang berjalan di port 5432 dengan database `research_db`.

```bash
# 1. Buat database
psql -U postgres -c "CREATE DATABASE research_db;"

# 2. Set environment variable
export DB_PASSWORD=your_password            # Linux/macOS
# $env:DB_PASSWORD="your_password"          # Windows PowerShell

# 3a. Jalankan dengan profil default (ddl-auto=update)
mvn spring-boot:run

# 3b. Atau jalankan dengan profil development (create-drop + error detail)
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

Buka aplikasi di **http://localhost:8080/login**.

## Testing & Coverage

Test suite memakai **H2 in-memory** (`src/test/resources/application.properties`), sehingga tidak membutuhkan PostgreSQL maupun environment variable.

```bash
mvn clean test          # menjalankan seluruh test + membuat laporan JaCoCo
```

Laporan coverage tersedia di `target/site/jacoco/index.html`.

**Hasil eksekusi terakhir:** ✅ **96 test, 96 lulus** (0 gagal, 0 error, 0 skipped) dari 23 kelas test pada package `config`, `controller`, `dto`, `entity`, `Exception`, `repository`, dan `service`.

| Metrik JaCoCo | Coverage |
|---|---|
| Line | **97.70%** (553/566) |
| Instruction | 84.21% (2757/3274) |
| Method | 85.58% (184/215) |
| Branch | 50.00% (100/200) |
| Class | 100% (20/20) |

> Seluruh baris yang tidak ter-cover berasal dari method `equals`/`hashCode`/`toString` yang di-generate Lombok `@Data` pada `ResearchResponse` dan `ChartDataResponse`. Semua kode yang ditulis manual sudah ter-cover penuh.

CI (`.github/workflows/ci.yml`) menjalankan `mvn clean test jacoco:report` pada setiap push. Build **gagal** jika ada satu pun test yang tidak lulus.

## Screenshots

| Login | Dashboard | Form Penelitian |
|---|---|---|
| ![Login](docs/login.png) | ![Dashboard](docs/dashboard.png) | ![Form](docs/form.png) |

> Screenshot disimpan di folder [`docs/`](docs/).

## Live Demo

🔗 **Demo:** _segera hadir_ (`https://<nama-app>.onrender.com` / `https://<nama-app>.up.railway.app`)

Akun demo yang otomatis dibuat oleh `DataInitializer`:

| Email | Password |
|---|---|
| `admin@del.ac.id` | `admin123` |

> Akun ini hanya untuk keperluan demo. Jangan memakai kredensial ini di lingkungan produksi sungguhan.

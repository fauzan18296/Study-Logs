# Panduan Lengkap Coolify: Konsep Open Source, Deployment FastAPI & Express.js, CI/CD, Domain & Backup SaaS

> **Ringkasan Dokumen:** Catatan terstruktur mengenai filosofi *open source* Coolify, cara menjalankan aplikasi **FastAPI** dan **Express.js** dengan konfigurasi produksi (`Dockerfile`, `docker-compose.yml`, `.env.example`), otomatisasi *deployment* via GitHub Actions, pengaturan **Domain Kustom & SSL**, strategi **Backup Otomatis ke Cloudflare R2**, serta kelayakannya untuk kebutuhan **portofolio** hingga **SaaS skala kecil**.

---

## Daftar Isi
1. [Mengapa Coolify Dibuat Gratis dan Open Source?](#1-mengapa-coolify-dibuat-gratis-dan-open-source)
2. [Dukungan Coolify untuk FastAPI dan Express.js](#2-dukungan-coolify-untuk-fastapi-dan-expressjs)
3. [Konfigurasi Lengkap FastAPI (Dockerfile & Docker Compose)](#3-konfigurasi-lengkap-fastapi-dockerfile--docker-compose)
4. [Konfigurasi Lengkap Express.js (Dockerfile & Docker Compose)](#4-konfigurasi-lengkap-expressjs-dockerfile--docker-compose)
5. [Template Variabel Lingkungan (.env.example)](#5-template-variabel-lingkungan-envexample)
6. [Otomatisasi Deployment (GitHub Actions & Webhook)](#6-otomatisasi-deployment-github-actions--webhook)
7. [Setup Domain Kustom & SSL Otomatis (Let's Encrypt)](#7-setup-domain-kustom--ssl-otomatis-lets-encrypt)
8. [Konfigurasi Backup Otomatis Database ke Cloudflare R2](#8-konfigurasi-backup-otomatis-database-ke-cloudflare-r2)
9. [Apakah Versi Gratis Cukup untuk Portofolio & SaaS Kecil?](#9-apakah-versi-gratis-cukup-untuk-portofolio--saas-kecil)
10. [Rekomendasi Spesifikasi VPS & Tips Produksi SaaS](#10-rekomendasi-spesifikasi-vps--tips-produksi-saas)

---

## 1. Mengapa Coolify Dibuat Gratis dan Open Source?

Coolify dikembangkan oleh **András Bácsai** dengan tujuan menghadirkan pengalaman *deployment* semudah Heroku, Vercel, atau Netlify, tetapi berjalan di atas server (VPS) milik pengguna sendiri tanpa biaya langganan tinggi maupun ketergantungan vendor (*vendor lock-in*).

### Alasan Utama di Balik Model Bisnisnya:
* **Filosofi Anti-VC (Tanpa Investor Ventura):** Pendirinya secara sadar menolak pendanaan modal ventura (*venture capital*) agar pengembangan produk tetap berfokus pada kebutuhan pengguna dan kualitas fitur, bukan tekanan valuasi atau target pertumbuhan agresif.
* **Tanpa *Paywall* & Lisensi Terbuka:** Versi *self-hosted* dirilis di bawah lisensi **Apache 2.0**. Seluruh fitur inti dapat digunakan secara gratis tanpa pembatasan jumlah aplikasi, domain, maupun anggota tim.
* **Efisiensi Biaya Infrastruktur:** Pengguna cukup membayar sewa VPS yang jauh lebih terjangkau dibandingkan biaya komputasi dan *bandwidth* pada layanan PaaS komersial.
* **Transparansi & Kendali Penuh atas Data:** Kode sumber terbuka memungkinkan audit keamanan oleh komunitas sekaligus menjaga seluruh data aplikasi dan *database* tetap berada di server milik pengguna sendiri.
* **Keberlanjutan Pendanaan:** Pengembangan proyek tetap berkelanjutan melalui sponsor komunitas/perusahaan serta layanan **Coolify Cloud** (panel kontrol terkelola berbayar bagi pengguna yang tidak ingin mengelola instans Coolify sendiri).

---

## 2. Dukungan Coolify untuk FastAPI dan Express.js

**Ya, Coolify sepenuhnya mendukung FastAPI (Python) maupun Express.js (Node.js).** Keduanya dapat dijalankan melalui mekanisme deteksi otomatis maupun konfigurasi kontainer kustom.

### Perbandingan Metode Build di Coolify

| Metode Build | FastAPI (Python) | Express.js (Node.js) | Kapan Sebaiknya Digunakan? |
| :--- | :--- | :--- | :--- |
| **Nixpacks (Otomatis)** | Mendeteksi `requirements.txt` atau `pyproject.toml` secara otomatis. | Mendeteksi `package.json` dan menjalankan script `start`. | Cocok untuk *prototype*, portofolio, atau aplikasi standar tanpa dependensi sistem khusus. |
| **Dockerfile (Kustom)** | Kontrol penuh atas versi Python, jumlah *worker* Gunicorn/Uvicorn, dan paket OS. | Mendukung *multi-stage build* (misalnya kompilasi TypeScript) dengan ukuran *image* kecil. | Sangat disarankan untuk aplikasi **SaaS produksi**. |
| **Docker Compose** | Menjalankan FastAPI bersama PostgreSQL, Redis, atau Celery dalam satu tumpukan. | Menjalankan Express.js bersama PostgreSQL, MongoDB, atau Redis dalam satu jaringan internal. | Ideal jika aplikasi dan layanan pendukungnya dikelola dalam satu repositori. |

### Checklist Wajib Agar Aplikasi Berjalan Lancar di Coolify
* **Gunakan Host `0.0.0.0`:** Pastikan aplikasi mendengarkan koneksi pada alamat `0.0.0.0` (bukan `127.0.0.1` atau `localhost`) agar dapat diteruskan oleh *reverse proxy* bawaan Coolify (Traefik/Caddy).
* **Sesuaikan Ports Exposes:** Pastikan angka port pada menu **Ports Exposes** di dashboard Coolify sama persis dengan port aplikasi Anda (contoh: `8000` untuk FastAPI atau `3000` untuk Express.js).
* **Atur Start Command Produksi (Jika Pakai Nixpacks):** Untuk FastAPI, pastikan *start command* diisi secara eksplisit, misalnya:
  ```bash
  uvicorn main:app --host 0.0.0.0 --port 8000
  ```

---

## 3. Konfigurasi Lengkap FastAPI (Dockerfile & Docker Compose)

Berikut adalah konfigurasi siap produksi (*production-ready*) untuk aplikasi **FastAPI** menggunakan `gunicorn` sebagai *process manager* dan `uvicorn` sebagai *ASGI worker*.

### A. `Dockerfile` (FastAPI)

Simpan file ini di direktori utama (*root*) proyek FastAPI Anda:

```dockerfile
# Gunakan image Python resmi yang ringan
FROM python:3.12-slim

# Mencegah Python menulis file .pyc dan memastikan log langsung tampil di terminal
ENV PYTHONDONTWRITEBYTECODE=1     PYTHONUNBUFFERED=1

WORKDIR /app

# Install dependensi sistem yang dibutuhkan (misalnya untuk psycopg2 / build tools)
RUN apt-get update && apt-get install -y --no-install-recommends     build-essential     curl     && rm -rf /var/lib/apt/lists/*

# Salin dan install dependensi Python terlebih dahulu untuk memanfaatkan cache Docker
COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip &&     pip install --no-cache-dir -r requirements.txt

# Salin seluruh kode sumber aplikasi
COPY . .

# Buat non-root user demi keamanan kontainer produksi
RUN adduser --disabled-password --gecos "" appuser && chown -R appuser:appuser /app
USER appuser

# Ekspos port aplikasi (samakan dengan "Ports Exposes" di Coolify)
EXPOSE 8000

# Jalankan aplikasi dengan Gunicorn + Uvicorn worker
# Sesuaikan "app.main:app" dengan struktur folder & nama file entry point Anda
CMD ["gunicorn", "app.main:app", "--workers", "2", "--worker-class", "uvicorn.workers.UvicornWorker", "--bind", "0.0.0.0:8000"]
```

> **Catatan `requirements.txt`:** Pastikan paket `fastapi`, `uvicorn[standard]`, dan `gunicorn` sudah tercantum di dalam `requirements.txt`.

### B. `docker-compose.yml` (FastAPI + PostgreSQL + Redis)

Gunakan konfigurasi ini jika Anda memilih **Build Pack: Docker Compose** di Coolify:

```yaml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    expose:
      - "8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
      - REDIS_URL=redis://redis:6379/0
      - SECRET_KEY=${SECRET_KEY}
      - ENVIRONMENT=production
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-saas_user}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB:-saas_db}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-saas_user} -d ${POSTGRES_DB:-saas_db}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

> **Tips Coolify:** Pada mode Docker Compose, Coolify akan membaca port dari konfigurasi *service* `api` (port `8000`) dan otomatis menyambungkan domain Anda ke layanan tersebut. Pastikan Anda memiliki *endpoint* `/health` pada FastAPI atau sesuaikan baris `healthcheck`.

---

## 4. Konfigurasi Lengkap Express.js (Dockerfile & Docker Compose)

Berikut adalah konfigurasi siap produksi untuk aplikasi **Express.js** menggunakan *multi-stage build* agar ukuran *image* Docker tetap kecil, aman, dan cepat saat proses *deploy*.

### A. `Dockerfile` (Express.js — Mendukung JavaScript maupun TypeScript)

```dockerfile
# --- Stage 1: Builder ---
FROM node:20-alpine AS builder

WORKDIR /app

# Salin package.json dan package-lock.json
COPY package*.json ./

# Install semua dependensi (termasuk devDependencies jika memakai TypeScript)
RUN npm ci

# Salin seluruh kode sumber
COPY . .

# Jalankan build (jika memakai TypeScript/bundler).
# Jika proyek murni JavaScript tanpa script build, baris ini tetap aman dijalankan.
RUN npm run build --if-present

# --- Stage 2: Production Runner ---
FROM node:20-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production

# Salin package.json dan install hanya dependensi produksi
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

# Salin hasil build (misalnya folder dist/) atau kode sumber dari stage builder
COPY --from=builder /app ./

# Gunakan user non-root bawaan image Node.js
USER node

# Ekspos port aplikasi (samakan dengan "Ports Exposes" di Coolify)
EXPOSE 3000

# Jalankan aplikasi produksi (pastikan script "start" di package.json menjalankan server di 0.0.0.0)
CMD ["npm", "start"]
```

> **Penting pada Kode Express.js:** Pastikan `app.listen` ditulis seperti berikut agar tidak hanya mendengarkan `localhost`:
> ```javascript
> const PORT = process.env.PORT || 3000;
> app.listen(PORT, '0.0.0.0', () => {
>   console.log(`Server berjalan di port ${PORT}`);
> });
> ```

### B. `docker-compose.yml` (Express.js + PostgreSQL + Redis)

```yaml
services:
  backend:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    expose:
      - "3000"
    environment:
      - NODE_ENV=production
      - PORT=3000
      - DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}?schema=public
      - REDIS_URL=redis://redis:6379
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-saas_user}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB:-saas_db}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-saas_user} -d ${POSTGRES_DB:-saas_db}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

---

## 5. Template Variabel Lingkungan (`.env.example`)

Simpan file `.env.example` di repositori Git Anda sebagai dokumentasi variabel yang wajib diisi pada tab **Environment Variables** di dashboard Coolify. **Jangan pernah mengunggah file `.env` asli ke Git.**

```env
# ==========================================
# 1. KONFIGURASI UMUM APLIKASI
# ==========================================
APP_NAME="NamaSaaSAnda"
ENVIRONMENT=production
NODE_ENV=production
PORT=8000 # Gunakan 8000 untuk FastAPI atau 3000 untuk Express.js
FRONTEND_URL=https://app.domainanda.com
BACKEND_URL=https://api.domainanda.com

# ==========================================
# 2. KEAMANAN & AUTENTIKASI
# ==========================================
# Generate string acak minimal 32 karakter (contoh: openssl rand -hex 32)
SECRET_KEY=ganti_dengan_random_secret_key_minimal_32_karakter
JWT_SECRET=ganti_dengan_random_jwt_secret_minimal_32_karakter
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

# ==========================================
# 3. DATABASE UTAMA (POSTGRESQL)
# ==========================================
POSTGRES_USER=saas_user
POSTGRES_PASSWORD=ganti_dengan_password_database_yang_kuat
POSTGRES_DB=saas_production
# Format untuk FastAPI (Async SQLAlchemy)
DATABASE_URL=postgresql+asyncpg://saas_user:ganti_dengan_password_database_yang_kuat@db:5432/saas_production
# Format untuk Express.js (Prisma / Drizzle / pg)
# DATABASE_URL=postgresql://saas_user:ganti_dengan_password_database_yang_kuat@db:5432/saas_production?schema=public

# ==========================================
# 4. CACHE & QUEUE (REDIS)
# ==========================================
REDIS_URL=redis://redis:6379/0

# ==========================================
# 5. STORAGE FILE & BACKUP (CLOUDFLARE R2 / S3)
# ==========================================
S3_ENDPOINT=https://<ACCOUNT_ID>.r2.cloudflarestorage.com
S3_BUCKET_NAME=saas-assets-production
S3_ACCESS_KEY_ID=isi_access_key_r2_anda
S3_SECRET_ACCESS_KEY=isi_secret_key_r2_anda
S3_REGION=auto

# ==========================================
# 6. EMAIL TRANSAKSIONAL (RESEND / POSTMARK / SMTP)
# ==========================================
SMTP_HOST=smtp.resend.com
SMTP_PORT=465
SMTP_USER=resend
SMTP_PASSWORD=re_xxxxxxxxxxxx
EMAIL_FROM=noreply@domainanda.com

# ==========================================
# 7. PAYMENT GATEWAY SAAS (MIDTRANS / XENDIT / STRIPE)
# ==========================================
PAYMENT_PROVIDER=xendit
PAYMENT_SECRET_KEY=xnd_production_xxxxxxxxxxxx
PAYMENT_WEBHOOK_TOKEN=isi_token_verifikasi_webhook
```

> **Tips Coolify:** Pada menu **Environment Variables** di Coolify, Anda dapat mengklik tombol **Developer View** untuk menyalin-tempel seluruh isi `.env` sekaligus tanpa harus memasukkannya satu per satu.

---

## 6. Otomatisasi Deployment (GitHub Actions & Webhook)

Coolify menyediakan dua cara utama untuk melakukan *auto-deploy* setiap kali Anda melakukan `git push` ke repositori:

### Opsi A: Integrasi GitHub App Bawaan Coolify (Paling Praktis)
1. Buka dashboard Coolify $ightarrow$ menu **Sources** $ightarrow$ klik **+ Add** dan pilih **GitHub App**.
2. Ikuti panduan untuk mendaftarkan GitHub App secara otomatis ke akun atau organisasi GitHub Anda.
3. Saat membuat aplikasi baru di Coolify, pilih repositori dan *branch* target (misalnya `main`).
4. Pastikan opsi **Auto Deploy** dalam keadaan aktif. Setiap kali ada *push* baru ke `main`, Coolify langsung menarik kode dan melakukan *build* ulang.

### Opsi B: GitHub Actions + Deploy Webhook (Disarankan untuk SaaS)
Jika Anda ingin menjalankan **automated testing** atau *linting* terlebih dahulu sebelum aplikasi di-*deploy* ke server produksi, gunakan **Deploy Webhook** Coolify bersama GitHub Actions:

1. Di dashboard Coolify, buka aplikasi Anda $ightarrow$ tab **Webhooks**.
2. Salin URL pada bagian **Deploy Webhook URL** (formatnya mirip `https://coolify.domainanda.com/api/v1/deploy?uuid=...&force=false`).
3. Simpan URL tersebut ke dalam **GitHub Repository Secrets** dengan nama `COOLIFY_WEBHOOK_URL`, lalu simpan API Token Coolify Anda sebagai `COOLIFY_TOKEN`.
4. Buat file `.github/workflows/deploy-coolify.yml` di repositori Anda:

```yaml
name: Test and Deploy to Coolify

on:
  push:
    branches:
      - main

jobs:
  test:
    name: Jalankan Unit Test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Kode
        uses: actions/checkout@v4

      # --- Contoh Setup untuk FastAPI (Python) ---
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install Dependensi & Jalankan Pytest
        run: |
          pip install -r requirements.txt
          pytest
      # --------------------------------------------

      # --- Jika Menggunakan Express.js (Node.js), Ganti Bagian di Atas Dengan: ---
      # - name: Setup Node.js
      #   uses: actions/setup-node@v4
      #   with:
      #     node-version: "20"
      #     cache: "npm"
      # - name: Install & Test
      #   run: |
      #     npm ci
      #     npm test

  deploy:
    name: Trigger Deployment di Coolify
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Panggil Coolify Deploy Webhook
        run: |
          curl -f -X GET "${{ secrets.COOLIFY_WEBHOOK_URL }}"             -H "Authorization: Bearer ${{ secrets.COOLIFY_TOKEN }}"
```

> **Keunggulan Alur Ini:** Jika kode yang di-*push* gagal melewati tahap `pytest` atau `npm test`, proses *deployment* ke server produksi akan otomatis dibatalkan sehingga aplikasi SaaS Anda tetap aman dari *bug* fatal.

---

## 7. Setup Domain Kustom & SSL Otomatis (Let's Encrypt)

Coolify menggunakan *reverse proxy* bawaan (**Traefik** atau **Caddy**) yang secara otomatis mengurus routing domain dan penerbitan sertifikat SSL gratis dari **Let's Encrypt**.

### Langkah 1: Konfigurasi DNS di Registrar / Cloudflare
Buka panel pengelolaan DNS domain Anda (misalnya Cloudflare, Namecheap, atau Niagahoster), lalu tambahkan **A Record** berikut:

| Tipe | Nama (Host) | Target (IPv4) | Proxy Status (Jika Pakai Cloudflare) | Fungsi |
| :--- | :--- | :--- | :--- | :--- |
| `A` | `@` | `IP_PUBLIC_VPS_ANDA` | **DNS Only (Awan Abu-abu)** | Mengarahkan domain utama (`domainanda.com`) |
| `A` | `api` | `IP_PUBLIC_VPS_ANDA` | **DNS Only (Awan Abu-abu)** | Mengarahkan subdomain API (`api.domainanda.com`) |
| `A` | `coolify` | `IP_PUBLIC_VPS_ANDA` | **DNS Only (Awan Abu-abu)** | Mengarahkan dashboard panel Coolify (`coolify.domainanda.com`) |

> **Penting Mengenai Cloudflare Proxy (Awan Oranye):** Saat pertama kali menerbitkan SSL Let's Encrypt di Coolify, atur status DNS ke **DNS Only (Awan Abu-abu)** agar tantangan HTTP-01 Let's Encrypt tidak terblokir. Setelah SSL aktif, Anda boleh mengaktifkan kembali proxy Cloudflare (dengan mode SSL/TLS set ke **Full (Strict)**).

### Langkah 2: Pasang Domain pada Aplikasi di Coolify
1. Buka aplikasi FastAPI atau Express.js Anda di dashboard Coolify.
2. Masuk ke tab **Configuration** $ightarrow$ bagian **General**.
3. Pada kolom **Domains**, masukkan URL lengkap dengan protokol `https://` dan nomor port internal kontainer jika diperlukan:
   ```text
   https://api.domainanda.com
   ```
   *(Jika Anda menggunakan Docker Compose dengan beberapa service, pilih service API Anda lalu isi domain yang diinginkan pada pengaturan service tersebut).*
4. Klik tombol **Save**, lalu klik **Deploy** (atau **Restart**) agar *reverse proxy* memperbarui konfigurasi routing dan mengunduh sertifikat SSL.

### Langkah 3: Amankan Dashboard Coolify dengan Domain & HTTPS
Jangan biarkan panel admin Coolify diakses menggunakan alamat IP mentah (`http://IP_VPS:8000`):
1. Buka menu **Settings** di sidebar kiri Coolify.
2. Pada kolom **Instance's Domain**, masukkan `https://coolify.domainanda.com`.
3. Klik **Save**. Coolify akan otomatis menerbitkan sertifikat SSL untuk panel adminnya sendiri.

---

## 8. Konfigurasi Backup Otomatis Database ke Cloudflare R2

Untuk aplikasi SaaS, kehilangan data pelanggan akibat kerusakan disk VPS adalah risiko fatal. **Cloudflare R2** merupakan pilihan sangat ekonomis karena menyediakan **10 GB penyimpanan gratis per bulan** tanpa biaya *egress* (bandwidth keluar).

### Langkah 1: Buat Bucket & API Token di Cloudflare R2
1. Masuk ke **Cloudflare Dashboard** $ightarrow$ menu **R2 Object Storage**.
2. Klik **Create bucket**, beri nama misalnya `coolify-saas-backups`, lalu klik **Create bucket**.
3. Kembali ke halaman utama R2, klik **Manage R2 API Tokens** $ightarrow$ **Create API token**.
4. Berikan izin **Object Read & Write** khusus untuk *bucket* `coolify-saas-backups`.
5. Catat dan simpan tiga informasi penting yang muncul:
   * **Access Key ID**
   * **Secret Access Key**
   * **Endpoint URL** (format: `https://<ACCOUNT_ID>.r2.cloudflarestorage.com`)

### Langkah 2: Daftarkan Storage S3 di Coolify
1. Buka dashboard Coolify $ightarrow$ menu **Storages** (atau **S3 Storages**) di sidebar.
2. Klik **+ Add** dan isi formulir berikut:
   * **Name:** `Cloudflare R2 Backup`
   * **Endpoint:** `https://<ACCOUNT_ID>.r2.cloudflarestorage.com`
   * **Bucket:** `coolify-saas-backups`
   * **Region:** `auto`
   * **Access Key:** *Tempel Access Key ID dari Cloudflare*
   * **Secret Key:** *Tempel Secret Access Key dari Cloudflare*
3. Klik **Validate Connection** untuk memastikan Coolify berhasil terhubung ke Cloudflare R2, lalu klik **Save**.

### Langkah 3: Aktifkan Jadwal Backup Database
> **Catatan Penting:** Fitur *scheduled backup* bawaan Coolify bekerja secara otomatis pada *database* yang dibuat langsung sebagai **Standalone Database Resource** di Coolify (misalnya menu **+ New Resource** $ightarrow$ **PostgreSQL**).

1. Buat *database* PostgreSQL sebagai *resource* terpisah di dalam *project* Coolify Anda, lalu hubungkan aplikasi FastAPI/Express.js ke *database* tersebut menggunakan **Internal URL** yang disediakan Coolify.
2. Buka halaman konfigurasi *database* tersebut $ightarrow$ masuk ke tab **Backups**.
3. Klik **+ Add Scheduled Backup** dan atur jadwalnya:
   * **Frequency:** Pilih **Daily** (harian, misalnya pukul `02:00` dini hari saat traffic rendah) atau **Every 6 Hours** untuk SaaS yang aktif bertransaksi.
   * **S3 Storage:** Pilih `Cloudflare R2 Backup`.
   * **Backup Retention:** Atur penyimpanan lokal di VPS misalnya `3` hari (agar disk VPS tidak penuh) dan retensi di S3/R2 selama `30` hari.
4. Klik **Save**, lalu klik **Backup Now** untuk menguji apakah file *dump* `.sql.gz` berhasil terkirim ke *bucket* Cloudflare R2 Anda.

---

## 9. Apakah Versi Gratis Cukup untuk Portofolio & SaaS Kecil?

**Ya, versi gratis (*self-hosted*) Coolify sudah sangat memadai** untuk kebutuhan portofolio pribadi maupun SaaS skala kecil hingga menengah (seperti aplikasi produktivitas *freelancer*, *invoicing*, CRM ringan, atau alat bantu UMKM).

### Yang Anda Dapatkan Secara Gratis di Versi Self-Hosted:
* **Tidak Ada Batasan Aplikasi & Domain:** Anda dapat menghosting banyak proyek portofolio dan beberapa layanan SaaS sekaligus dalam satu server.
* **SSL Otomatis (Let's Encrypt):** Sertifikat HTTPS diterbitkan dan diperbarui secara otomatis.
* **Auto-Deployment via Git:** Terintegrasi penuh dengan GitHub, GitLab, maupun Bitbucket.
* **Manajemen Database & Backup Otomatis:** Mendukung instalasi sekali klik untuk PostgreSQL, MySQL, MariaDB, MongoDB, dan Redis, lengkap dengan fitur *backup* terjadwal ke S3/Cloudflare R2.
* **Dukungan Multi-Server:** Anda dapat menambahkan server VPS tambahan ke satu dashboard yang sama saat bisnis SaaS Anda mulai berkembang.

> **Catatan Biaya:** Satu-satunya biaya yang perlu Anda keluarkan adalah **biaya sewa VPS** dari penyedia pilihan Anda (seperti Hetzner, DigitalOcean, Vultr, Contabo, atau penyedia VPS lokal Indonesia).

---

## 10. Rekomendasi Spesifikasi VPS & Tips Produksi SaaS

Karena seluruh proses *build* Docker dan operasional aplikasi berjalan di server Anda sendiri, pemilihan spesifikasi VPS sangat menentukan stabilitas layanan.

### Rekomendasi Spesifikasi Berdasarkan Skala Proyek

| Skala Proyek | Spesifikasi Minimal VPS | Estimasi Kapasitas |
| :--- | :--- | :--- |
| **Portofolio & Eksperimen** | **2 vCPU, 2 GB RAM**, 40 GB NVMe | Cukup untuk dashboard Coolify + 2–3 proyek portofolio ringan + 1 *database*. |
| **MVP SaaS (Tahap Awal)** | **2 vCPU, 4 GB RAM**, 60 GB NVMe | Nyaman untuk menjalankan FastAPI/Express.js, PostgreSQL, Redis, serta proses *build* aplikasi tanpa sering kehabisan RAM. |
| **SaaS Aktif (Ratusan Pengguna)** | **4 vCPU, 8 GB RAM**, 80+ GB NVMe | Memberikan ruang lega untuk lonjakan traffic, *worker* latar belakang, dan proses *deployment* tanpa mengganggu pengguna aktif. |

### Tips Praktis Agar Server SaaS Tetap Stabil:
1. **Aktifkan Swap Memory (2 GB – 4 GB):** Proses `npm run build` atau instalasi paket Python sering memicu lonjakan penggunaan RAM sesaat. Menambahkan *swap file* mencegah server mengalami *crash* (*Out of Memory*).
2. **Gunakan Database Terpisah (Standalone Resource):** Buat PostgreSQL/Redis sebagai *resource* terpisah di Coolify (bukan menempel di dalam `docker-compose.yml` aplikasi) agar Anda dapat memanfaatkan fitur **Backup Otomatis ke Cloudflare R2** secara langsung.
3. **Pisahkan Server Saat Traffic Naik:** Jika beban *database* mulai tinggi, sewa VPS kedua khusus untuk *database* dan hubungkan ke dashboard Coolify yang sama untuk membagi beban kerja.
4. **Pantau Penggunaan Disk & Docker Image:** Aktifkan fitur **Scheduled Cleanup** di pengaturan server Coolify agar sisa *image* dan *cache* Docker lama dibersihkan secara berkala dan tidak memenuhi kapasitas SSD VPS.

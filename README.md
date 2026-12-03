# Kampus Connect

Portal pembelajaran Docker berbasis Node.js, Express, MySQL, dan Cloudflare Tunnel. Aplikasi menyajikan halaman web HTML/CSS/JS, API daftar layanan dari MySQL, serta endpoint pemeriksaan kesehatan melalui satu service `web` sehingga dapat diakses secara lokal maupun dari jaringan berbeda via `trycloudflare.com`.

## Arsitektur & Alur Kerja

Seluruh layanan berjalan di dalam satu jaringan Docker internal bernama `kampus-net` dengan 3 service utama (`web`, `db`, dan `cloudflared`):

```text
Browser (Lokal / Jaringan Berbeda)
   │
   ├── Lokal  : http://localhost:8080 ──────────────────┐
   └── Publik : https://*.trycloudflare.com ──▶ [cloudflared]
                                                     │
                                                     ▼
                                           [web: Express :3000]
                                              │            │
                  GET / (HTML/CSS/JS) ────────┘            └──────── GET /api/layanan & /health
                          │                                                   │
                          ▼                                                   ▼
                 Folder ./public/                                   [db: MySQL 8.4 :3306]
              (index.html, style.css)                                  (volume: db-data)
```

### 1. Alur Startup Layanan (`docker-compose.yml`)
1. **`db` (`mysql:8.4`)** dijalankan lebih dulu dan menyimpan data di volume `db-data`. Docker menjalankan `healthcheck` (`mysqladmin ping`) sampai database siap.
2. **`web` (Node.js 18 + Express)** dijalankan setelah `db` berstatus `healthy`. Service ini memetakan port host `8080` ke port container `3000`, melayani file statis `./public/`, serta menyediakan endpoint API yang terhubung ke MySQL.
3. **`cloudflared` (`cloudflare/cloudflared:latest`)** berjalan setelah `web` dan membuat Cloudflare Quick Tunnel langsung menuju `http://web:3000`, menghasilkan URL publik `https://*.trycloudflare.com`.

### 2. Alur Permintaan (Request Flow)
- **Halaman Web (`GET /`)**: Permintaan dari browser masuk ke `web` (Express), lalu dilayani dari file statis di `./public/` (`index.html`, `style.css`).
- **API & Healthcheck (`GET /api/layanan`, `GET /health`)**: Express melakukan query ke database `db` (`mysql:8.4`) di jaringan `kampus-net` dan mengembalikan respons JSON.
- **Satu Origin (Tanpa CORS)**: Karena frontend dan API sama-sama dilayani oleh `web` di satu URL (`http://localhost:8080` atau `https://*.trycloudflare.com`), browser dapat memanggil API tanpa kendala CORS.

## Struktur Proyek

- `index.js` — server Express (port `3000`) untuk static web `./public/`, API `/api/layanan`, dan `/health`.
- `public/` — aset frontend statis (`index.html`, `style.css`).
- `Dockerfile` — image build untuk service `web` berbasis `node:18-alpine`.
- `docker-compose.yml` — orkestrasi 3 service (`web`, `db`, dan `cloudflared`).

## Persyaratan

- Node.js 18 atau lebih baru dan npm untuk menjalankan aplikasi secara lokal tanpa Docker.
- Docker dengan Docker Compose untuk menjalankan seluruh stack (`web`, `db`, `cloudflared`).

## Menjalankan secara lokal (tanpa Docker)

Dari folder proyek, jalankan:

```bash
npm install
npm start
```

Buka [http://localhost:3000](http://localhost:3000) di browser. Tekan `Ctrl+C` di terminal untuk menghentikan server.

## Menjalankan dengan Docker Compose

Docker Compose membaca konfigurasi variabel dari file `.env` di folder proyek. Jika file tersebut belum ada, buat `.env` dan isi dengan nilai lokal Anda:

```dotenv
DB_ROOT_PASSWORD=ganti_dengan_password_root
DB_NAME=kampus_connect
DB_USER=kampus_user
DB_PASSWORD=ganti_dengan_password_aplikasi
```

Jangan gunakan contoh password tersebut untuk lingkungan produksi dan jangan membagikan atau meng-commit file `.env`.

Jalankan seluruh layanan di background:

```bash
docker compose up --build -d --remove-orphans
```

Setelah container berjalan, buka [http://localhost:8080](http://localhost:8080) (dilayani langsung oleh `web` di port `3000`). MySQL dijalankan sebagai layanan `db`; data databasenya disimpan dalam volume Docker `db-data`.

### Akses Publik via Cloudflare Tunnel (`trycloudflare.com`)

Service `cloudflared` otomatis membuat Quick Tunnel ke `http://web:3000`. Untuk melihat URL publik `https://*.trycloudflare.com` yang bisa dibagikan ke dosen/penguji di jaringan berbeda, jalankan:

```bash
docker compose logs cloudflared
```

Salin URL `https://....trycloudflare.com` yang muncul di log. Satu URL tersebut melayani:
- `GET /` — halaman web HTML/CSS/JS
- `GET /api/layanan` — daftar layanan JSON dari MySQL
- `GET /health` — status kesehatan server & koneksi MySQL

> **Catatan:** URL Quick Tunnel berlaku selama container `cloudflared` tetap berjalan. Jika container di-restart, URL baru akan dibuat.

Untuk menghentikan layanan, jalankan:

```bash
docker compose down
```

Perintah tersebut mempertahankan volume database. Jangan gunakan `docker compose down -v` kecuali memang ingin menghapus volume dan seluruh data database.

## Endpoint

- `GET /` — halaman utama.
- `GET /api/layanan` — daftar layanan belajar Docker dalam format JSON (diambil dari tabel `layanan` di MySQL).
- `GET /health` — status kesehatan server dan koneksi database MySQL (`{ status: "ok", database: "connected" }`).

Saat pertama kali berjalan, aplikasi otomatis membuat tabel `layanan` di database MySQL (`db`) dan mengisi data awal jika tabel masih kosong.

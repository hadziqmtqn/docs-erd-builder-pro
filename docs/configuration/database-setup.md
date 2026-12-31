---
sidebar_position: 2
slug: /configuration/database-setup
---
# Setup Database

ERD Builder Pro mendukung dua mode database. Untuk Self-host baru, gunakan **PostgreSQL murni**.

| Aspek | PostgreSQL murni | SQLite |
|:---|:---|:---|
| **Dipakai oleh** | Self-host dan Cloud | Desktop dan CLI |
| **Autentikasi** | Akun lokal (email + password); Cloud memakai SSO | Login otomatis satu pengguna |
| **Team Workspace** | Ya (Self-host dengan lisensi Commercial) | Tidak |
| **Notifikasi** | Ya | Tidak |
| **Env tambahan** | `ERD_ENCRYPTION_KEY` | Tidak ada |
| **Membuat tabel** | `npm run db:push:pg:local` | Otomatis |
| **Generate client** | `npm run db:generate:pg:local` | `npm run db:generate:sqlite` |
| **Menjalankan dari source** | `npm run dev:pg:local` | `npm run dev:desktop` |

Mode Supabase sudah dihentikan. Bila Anda masih memakainya, lihat [cara memindahkan data](#mode-supabase).

---

## Arsitektur Prisma 7 + Driver Adapter

Semua mode menggunakan **Prisma 7** dengan *driver-adapter pattern*. Setiap koneksi dibuat dengan adapter yang sesuai:

| Mode | Adapter | Package |
|:---|:---|:---|
| PostgreSQL | `PrismaPg` | `@prisma/adapter-pg` |
| SQLite | `PrismaBetterSqlite3` | `@prisma/adapter-better-sqlite3` |

Server memilih mode saat *runtime*:

- `DATABASE_URL` kosong, diawali `file:`, atau berakhiran `.db` → **SQLite**.
- `DATABASE_URL` diawali `postgresql://` tanpa `SUPABASE_URL` dan `VITE_SUPABASE_URL` → **PostgreSQL murni**.
- URL database lain, atau `SUPABASE_URL`/`VITE_SUPABASE_URL` diisi → **Supabase** (dihentikan).

Ada tiga file skema Prisma:

| File Prisma | Mode | Jumlah tabel |
|:---|:---|:---|
| `prisma/schema.pg.prisma` | PostgreSQL murni | 46 |
| `prisma/schema.prisma` | Supabase (dihentikan) | 30 tabel aplikasi + tabel `auth` Supabase |
| `prisma/schema.sqlite.prisma` | SQLite | 49 |

Variabel `DB_VARIANT` (`pg`, `supabase`, atau `sqlite`) hanya memilih file skema dan folder migrasi untuk perintah Prisma CLI. Server tetap memilih mode dari `DATABASE_URL`. Struktur tabel lengkap ada di [Database Schema](../database-schema.mdx).

---

## Opsi A: PostgreSQL Murni (Disarankan)

### 1. Siapkan Database
```bash
createdb erd_builder_pro
```

### 2. Konfigurasi `.env`
```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/erd_builder_pro"
ERD_ENCRYPTION_KEY="hasil-dari-openssl-rand-hex-32"
```
Biarkan semua variabel `SUPABASE_*` dan `VITE_SUPABASE_*` kosong.

### 3. Buat Tabel dan Jalankan
```bash
npm run dev:pg:local
```
Perintah ini menjalankan `db:push:pg:local` (membuat atau menyelaraskan tabel), `db:generate:pg:local`, lalu server pengembangan di `http://localhost:3000`.

Provider dan model AI bawaan dibuat otomatis saat server mulai. `npm run db:seed:pg:local` tetap tersedia, tetapi tidak membuat akun apa pun.

Gunakan `npm run db:migrate:pg:local` (`prisma migrate dev`) bila Anda membutuhkan riwayat migrasi.

### 4. Buat Akun Administrator
Buka aplikasi. Pada database kosong muncul halaman **Create administrator account** untuk membuat SuperAdmin pertama.

:::caution
Jangan gunakan `admin@local.dev` / `admin123` pada Self-host. Kombinasi tersebut hanya kredensial internal Desktop/CLI dan ditolak oleh login Self-host.
:::

Di Docker, entrypoint image sudah membuat database dan tabel secara otomatis. Lihat [Deployment](../getting-started/deployment.md#yang-dilakukan-container-saat-start).

---

## Opsi B: SQLite (Desktop dan CLI)

Aplikasi Desktop dan CLI membuat serta memperbarui database SQLite secara otomatis. Anda tidak perlu menjalankan perintah apa pun. Database SQLite memiliki 49 tabel: tabel PostgreSQL tanpa tabel OAuth MCP Web, ditambah tabel DB Client (`db_accounts`, `db_catalogs`, `db_clients`, `db_client_layouts`, `db_client_queries`, `sql_queries`).

### Menjalankan Mode Desktop dari Source
```bash
# Buat ./data.db
npm run db:push:sqlite

# API di port 3100 + Vite di port 3098
npm run dev:tauri:servers

# Jendela Tauri (perlu Rust toolchain)
npm run dev:tauri
```

- `npm run dev:desktop` menjalankan API saja di port `3100` dengan `DATABASE_URL=file:./data.db`, mengabaikan nilai di `.env`.
- `npm run dev:desktop:client` menjalankan Vite di port `3098`.
- Aplikasi Desktop hasil build memakai port `3099`.

`npm run db:seed:sqlite` membuat akun internal `admin@local.dev` untuk login otomatis Desktop/CLI. Akun ini bukan kredensial untuk Self-host.

---

## Mode Supabase (Dihentikan) {/* #mode-supabase */}

:::caution[Tidak lagi dikembangkan]
Mode Supabase tidak menerima fitur atau perbaikan lagi, dan kodenya akan dihapus di rilis mendatang. Jangan memakainya untuk instalasi baru. Di versi 3.5, daftar file dan halaman file sudah tidak bisa dibuka di mode ini.
:::

Server berjalan di mode ini bila `SUPABASE_URL` atau `VITE_SUPABASE_URL` diisi. Mode PostgreSQL tidak bisa langsung memakai database lamanya karena skemanya berbeda. Pindahkan data Anda lewat file JSON sebelum memperbarui ke rilis yang menghapus mode ini.

### Memindahkan Data ke PostgreSQL

1. Buat backup database Supabase Anda.
2. Perbarui aplikasi lama ke versi 3.5.10. Ekspor dari versi sebelumnya membuang sebagian detail ERD: nilai default, unique, komentar tabel, index, check constraint, serta aturan `ON DELETE` dan `ON UPDATE`.
3. Jadikan akun Anda admin. Jalankan query ini di **SQL Editor** Supabase dengan email Anda, lalu logout dan login kembali:

   ```sql
   UPDATE auth.users
       SET raw_app_meta_data = raw_app_meta_data || '{"is_super_admin": true}'::jsonb
       WHERE email = 'admin@example.com';
   ```

4. Di browser yang sama, buka `/api/guest/export` di alamat aplikasi Anda, misalnya `https://erd.example.com/api/guest/export`, lalu simpan hasilnya sebagai file `.json`.
5. Siapkan instalasi baru versi 3.5.10 atau lebih baru dengan database PostgreSQL yang kosong. Biarkan semua variabel `SUPABASE_*` dan `VITE_SUPABASE_*` kosong.
6. Buat akun SuperAdmin, buka **Settings → Import & Export Data**, tab **Import Data**, lalu pilih file tersebut. Di versi 3.5.10 dan 3.5.11, menunya bernama **Settings → Import Data**.

Setiap akun mengekspor datanya sendiri, dan hasil impor masuk ke akun yang menjalankan impor.

- **Ikut pindah**: Project, ERD, Notes, Flowchart, Drawings, dan percakapan AI.
- **Tidak ikut**: isi Trash, riwayat versi, link publik, komentar, dan konfigurasi AI.

:::note[Aplikasi di Vercel]
Ekspor gagal di Vercel karena kolom database yang dibutuhkan hanya ditambahkan saat server biasa mulai. Jalankan aplikasi dengan konfigurasi yang sama lewat Docker atau `npm start`, lalu ekspor dari sana.
:::

---

## Referensi Cepat Script

| Command | Tujuan | Skema |
|:---|:---|:---|
| `npm run db:generate:pg:local` | Generate Prisma Client PostgreSQL | `schema.pg.prisma` |
| `npm run db:push:pg:local` | Membuat/menyelaraskan tabel PostgreSQL | `schema.pg.prisma` |
| `npm run db:migrate:pg:local` | Membuat migrasi PostgreSQL | `schema.pg.prisma` |
| `npm run db:seed:pg:local` | Seed data PostgreSQL | `schema.pg.prisma` |
| `npm run db:generate:sqlite` | Generate Prisma Client SQLite | `schema.sqlite.prisma` |
| `npm run db:push:sqlite` | Membuat `./data.db` | `schema.sqlite.prisma` |
| `npm run db:seed:sqlite` | Seed SQLite | `schema.sqlite.prisma` |
| `npm run dev:pg:local` | Push skema + jalankan PostgreSQL murni | `schema.pg.prisma` |
| `npm run dev` | Jalankan server tanpa push skema | dari `DATABASE_URL` |
| `npm run dev:desktop` | Jalankan API mode Desktop (port 3100) | `schema.sqlite.prisma` |

---

## Masalah Umum

### Menu Team tidak muncul atau `Teams are available only on a self-hosted server.`
Server tidak berjalan dalam mode PostgreSQL murni. Pastikan `DATABASE_URL` diawali `postgresql://` dan tidak ada `SUPABASE_URL` maupun `VITE_SUPABASE_URL`. Team juga memerlukan lisensi Self-host Commercial yang aktif.

### `PrismaClient needs to be constructed with a non-empty, valid PrismaClientOptions`
Prisma 7 membutuhkan opsi `adapter`; `new PrismaClient()` tanpa argumen akan gagal. Pastikan aplikasi menggunakan *driver adapter* yang sesuai.

### Seed atau push gagal karena database salah
Pastikan `DATABASE_URL` mengarah ke database yang benar:
- **SQLite**: `DATABASE_URL=file:./data.db`
- **PostgreSQL**: `DATABASE_URL` di `.env` mengarah ke database lokal

### File `prisma/data.db` stale
File `prisma/data.db` kadang terbentuk secara tidak sengaja. Untuk mode Desktop dari source, gunakan `./data.db` di root proyek dan hapus `prisma/data.db`.

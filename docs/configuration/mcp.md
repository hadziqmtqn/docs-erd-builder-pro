---
sidebar_position: 5
slug: /configuration/mcp
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Model Context Protocol (MCP)

:::warning[Experimental]
Integrasi MCP masih **Experimental**. Nama tool, format input, dan batas kemampuan dapat berubah pada rilis berikutnya. Klien AI hanya bisa **mengajukan** perubahan; ERD Builder Pro meminta persetujuan Anda di aplikasi sebelum apa pun ditulis. Tidak ada tool hapus.
:::

MCP memungkinkan aplikasi AI eksternal seperti Codex, Claude, dan VS Code mengakses konteks ERD Builder Pro melalui tool standar. Ini berbeda dari **AI Assistant** di dalam ERD Builder Pro: percakapan tetap berlangsung di klien AI eksternal, sedangkan ERD Builder Pro menyediakan data dan tindakan yang diizinkan.

## Ketersediaan

MCP tersedia melalui dua transport yang terpisah:

- **Local stdio**: CLI melalui `erdbpro mcp` dan Desktop melalui `erdbpro mcp --desktop`;
- **Web Streamable HTTP**: deployment Web App melalui URL HTTPS yang ditentukan oleh `MCP_PUBLIC_URL`, dengan OAuth provider `local` (Pure PostgreSQL) atau `supabase`.

MCP Web dinonaktifkan secara default dan tidak dapat diaktifkan pada Desktop atau CLI. Untuk Web App Pure PostgreSQL gunakan OAuth lokal; Supabase Auth tetap tersedia sebagai provider alternatif yang hanya baca. Docker dapat mengekspos MCP Web selama menjalankan Web App dengan PostgreSQL dan konfigurasi OAuth yang sesuai.

| Kemampuan | MCP lokal | MCP Web |
| --- | --- | --- |
| Transport | `stdio` | Streamable HTTP melalui HTTPS |
| Autentikasi | User instalasi lokal | OAuth 2.1 dengan PKCE (`local` atau `supabase`) |
| Baca Notes, Flowcharts, ERD reguler | Ya | Ya |
| Buat dan edit Project, Notes, Flowcharts, ERD | Ya, dengan persetujuan di aplikasi | Ya, dengan persetujuan di aplikasi dan scope `mcp:write` (OAuth lokal saja) |
| Drawings | Tidak | Ya, read-only |
| Cari file berdasarkan nama atau path (`workspace_search`) | Ya | Ya |
| Cari workspace dari folder repositori (`workspace_resolve_repository`) | Ya | Tidak |
| Riwayat dokumen | Read dan restore dengan persetujuan | Read dan restore dengan persetujuan (`mcp:write`) |
| DB Client / `production_db` | Read-only terbatas | **Tidak tersedia** |
| Hapus dokumen | **Tidak tersedia** | **Tidak tersedia** |

## MCP Web (public API) {/* #mcp-web-public-api */}

Endpoint Web mengikuti [spesifikasi otorisasi MCP 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization). Server memublikasikan OAuth Protected Resource Metadata, mengembalikan challenge Bearer untuk request tanpa token, memvalidasi issuer, audience, masa berlaku, dan `client_id`. Setiap query hanya dapat membaca dokumen pribadi user OAuth atau dokumen pada Team yang membership-nya masih aktif; MCP tidak menerima scope Team dari klien. Endpoint dibatasi 60 request per menit.

Di aplikasi Web, **Settings → MCP Integration** menampilkan bagian **Public MCP Integration** beserta **Public MCP URL (Streamable HTTP)** yang dapat disalin ke klien.

### Menentukan domain

Gunakan satu URL kanonis lengkap, termasuk path endpoint:

```dotenv
# Domain yang sama dengan Web App
MCP_PUBLIC_URL=https://app.example.com/api/mcp

# Atau subdomain khusus
# MCP_PUBLIC_URL=https://mcp.example.com/api/mcp
```

Untuk domain yang sama, tidak ada DNS tambahan. Untuk subdomain khusus, arahkan DNS dan reverse proxy subdomain ke backend ERD Builder Pro yang sama, aktifkan TLS, pertahankan header `Host`, lalu tambahkan origin Web App ke `CORS_ORIGINS`. Path request harus sama persis dengan path pada `MCP_PUBLIC_URL`.

:::caution[URL kanonis]
`MCP_PUBLIC_URL` juga menjadi OAuth resource identifier. Pada provider `supabase`, URL ini wajib sama dengan claim JWT `aud`; pada provider `local`, URL ini dipakai untuk mengikat resource dan token MCP. Jika URL, domain, atau path berubah, hubungkan ulang klien agar memperoleh token baru.
:::

### OAuth lokal untuk Pure PostgreSQL

Gunakan provider `local` untuk Web App self-hosted yang memakai Pure PostgreSQL. Provider ini menyimpan client, authorization code, access token, dan refresh token MCP secara terpisah dari session login aplikasi.

Atur variabel server berikut lalu restart atau deploy ulang:

```dotenv
DATABASE_URL=postgresql://user:password@db:5432/erd_builder_pro
MCP_PUBLIC_URL=https://app.example.com/api/mcp
MCP_AUTH_PROVIDER=local
MCP_CONSENT_URL=https://app.example.com/oauth/consent

# Jangan set SUPABASE_URL pada mode ini.
```

`MCP_CONSENT_URL` boleh dihilangkan jika memakai default origin dari `MCP_PUBLIC_URL` dengan path `/oauth/consent`. URL consent harus berada pada deployment Web App yang sama dan memakai HTTPS. User harus login ke Web App sebelum menyetujui akses.

Klien yang tidak meminta scope hanya mendapat `mcp:read` (baca saja). Untuk membuat dan mengedit, klien harus meminta `mcp:write`; halaman consent lalu menyebut bahwa klien juga bisa mengajukan perubahan. Token lama `mcp:read` tetap baca saja.

Provider lokal hanya menerima Pure PostgreSQL. Ia tidak aktif pada Desktop/CLI, tidak boleh digabung dengan `SUPABASE_URL`, dan tidak menggunakan `MCP_AUTH_ISSUER_URL`.

### OAuth Supabase (opsional)

Gunakan provider `supabase` jika Web App memakai Supabase Auth:

:::info[Supabase Auth hanya baca]
Dengan `MCP_AUTH_PROVIDER=supabase`, MCP Web hanya menyediakan tool baca. Scope `mcp:write` dan tool untuk membuat atau mengedit dokumen hanya tersedia pada provider `local`.
:::

1. Di **Supabase Dashboard > Authentication > URL Configuration**, set **Site URL** ke domain Web App yang menampilkan halaman login.
2. Di **Authentication > OAuth Server**, aktifkan OAuth 2.1 dan set **Authorization Path** ke `/oauth/consent`.
3. Aktifkan **Dynamic Client Registration** jika klien MCP akan mendaftarkan dirinya otomatis. Jika dinonaktifkan, daftarkan setiap klien secara manual.
4. Buat **Custom Access Token Hook** yang, khusus token OAuth MCP, mengatur claim `aud` persis ke nilai `MCP_PUBLIC_URL`. Pertahankan semua claim wajib Supabase dan gunakan `client_id` untuk membatasi hook ke klien yang diizinkan. Lihat [Token Security Supabase](https://supabase.com/docs/guides/auth/oauth-server/token-security).
5. Set variabel server dan deploy ulang:

```dotenv
MCP_PUBLIC_URL=https://app.example.com/api/mcp
MCP_AUTH_PROVIDER=supabase
SUPABASE_URL=https://project-ref.supabase.co
SUPABASE_ANON_KEY=your-anon-key

# Hanya jika Auth memakai custom domain/issuer
# MCP_AUTH_ISSUER_URL=https://auth.example.com/auth/v1
```

Halaman `/oauth/consent` menggunakan sesi Web App yang sudah ada. Jika user belum login, aplikasi menampilkan login tanpa membuang `authorization_id`; setelah login user kembali ke halaman consent untuk menyetujui atau menolak akses.

Untuk detail pengaturan dashboard dan registrasi klien, lihat [Supabase OAuth 2.1 Getting Started](https://supabase.com/docs/guides/auth/oauth-server/getting-started).

### Memverifikasi deployment

Untuk endpoint `/api/mcp`, metadata berada di:

```bash
curl https://app.example.com/.well-known/oauth-protected-resource/api/mcp
```

Response harus berisi `resource` yang sama persis dengan `MCP_PUBLIC_URL`. Pada provider `local`, `authorization_servers` memakai root domain Web App; pada provider `supabase`, nilainya menunjuk ke issuer Supabase. Request MCP tanpa token harus ditolak dengan `401` dan header `WWW-Authenticate`:

```bash
curl -i -X POST https://app.example.com/api/mcp \
  -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2026-07-28","capabilities":{},"clientInfo":{"name":"check","version":"1"}}}'
```

Di klien MCP yang mendukung remote OAuth, tambahkan URL `https://app.example.com/api/mcp`. Klien akan menemukan issuer, menjalankan OAuth Authorization Code + PKCE, membuka halaman consent ERD Builder Pro, lalu menyimpan access/refresh token sesuai kebijakan klien tersebut.

### Tool MCP Web

| Tool | Fungsi |
| --- | --- |
| `workspace_list_files` | Daftar project aktif, Notes, Flowcharts, Drawings, dan ERD reguler. |
| `workspace_search` | Mencari project atau file berdasarkan nama atau path. |
| `document_read` | Membaca satu dokumen Web App yang diizinkan. |
| `history_list` | Daftar revisi riwayat dokumen yang diizinkan. |
| `history_read` | Membaca satu revisi tanpa restore. |

Dengan token `mcp:write` (provider `local`), tool berikut juga tersedia:

| Tool | Fungsi |
| --- | --- |
| `workspace_list_workspaces` | Daftar workspace yang bisa dipakai: `personal` dan Team aktif beserta peran Anda. |
| `workspace_get_rules` | Membaca konvensi desain dan AI Rules Anda untuk ERD, Flowchart, dan Notes. |
| `workspace_propose_changes` | Mengajukan pembuatan atau perubahan Project, Note, Flowchart, dan ERD (maksimal 20 perubahan). |
| `history_restore_propose` | Mengajukan pemulihan versi lama sebuah dokumen. |
| `workspace_apply_proposal` | Menunggu keputusan Anda, lalu menerapkan proposal yang disetujui. |

Tool pengajuan menerima parameter `workspace` (`personal` atau ID Team dari `workspace_list_workspaces`). Setiap pengajuan dan penerapan memeriksa ulang di server: akun masih boleh login, membership Team masih aktif, peran Anda boleh mengedit (Viewer tidak), Team tidak terkunci, dan fitur termasuk dalam paket Cloud Team. File baru di Web harus berada di dalam Project. Dokumen di luar jangkauan Anda dibalas dengan "not found" yang sama.

Jika tab ERD Builder Pro tidak sedang terbuka, klien memberi Anda tautan `approval_url` ke halaman persetujuan.

MCP Web tidak mendaftarkan tool DB Client, koneksi database, query SQL, kredensial, filesystem, trash, atau hapus. Diagram dengan `source_type=production_db` disaring dari daftar dan ditolak jika diminta langsung.

## MCP lokal (CLI dan Desktop)

:::info[Database lokal yang digunakan]
`erdbpro mcp` membaca data instalasi CLI di `~/.erdbpro/data.db`. `erdbpro mcp --desktop` membaca database milik aplikasi Desktop. Keduanya merupakan instalasi terpisah dan tidak otomatis berbagi data.
:::

### Persiapan berdasarkan OS

1. Perbarui ERD Builder Pro ke versi yang sudah menyertakan MCP.
2. Buka aplikasi CLI atau Desktop setidaknya satu kali agar database dan user lokal dibuat.
3. Pilih tab OS Anda untuk melihat langkah instalasi. Setelah aplikasi berjalan, konfigurasi klien dibuat dari **Settings → MCP Integration**.

<Tabs>
  <TabItem value="macos" label="macOS" default>

#### CLI

```bash
npm install -g erdbpro@latest
erdbpro --version
```

Pasang Desktop dari rilis `.dmg`, buka aplikasi sekali, lalu gunakan **Settings → MCP Integration**. Jangan menyalin path `.app` atau argumen `--mcp` secara manual; panel tersebut menyediakan launcher yang benar untuk instalasi aktif.

  </TabItem>
  <TabItem value="windows" label="Windows">

#### CLI

```powershell
npm install -g erdbpro@latest
erdbpro --version
```

Pasang Desktop dari rilis `.msi`, buka aplikasi sekali, lalu gunakan **Settings → MCP Integration**. Jangan menyalin path `.exe` atau argumen `--mcp` secara manual; panel tersebut menyediakan launcher dan escaping Windows yang benar.

  </TabItem>
  <TabItem value="linux" label="Linux">

#### CLI

```bash
npm install -g erdbpro@latest
erdbpro --version
```

Pasang Desktop dari rilis `.deb`, buka aplikasi sekali, lalu gunakan **Settings → MCP Integration**. Jangan menyalin path executable atau argumen `--mcp` secara manual; panel tersebut menyediakan launcher dan escaping POSIX yang benar.

  </TabItem>
</Tabs>

Perintah `erdbpro mcp` menggunakan `stdio`, sehingga tidak menampilkan antarmuka web atau membuka port jaringan.

### Konfigurasi dari aplikasi Desktop atau CLI

Pada aplikasi Desktop atau CLI, buka **Settings → MCP Integration**. Bagian **Connect AI Clients** menampilkan launcher `stdio` yang sesuai dengan instalasi aktif dan menyediakan konfigurasi siap salin untuk:

- JetBrains AI;
- VS Code;
- Codex;
- Hermes Agent; dan
- klien MCP generik yang mendukung `stdio`.

Pilih klien, klik **Copy**, lalu tempel konfigurasi tersebut pada klien AI. `command` dan `args` dihasilkan dari runtime aktif, sehingga tidak boleh diganti dengan contoh tetap. Pada Windows, perintah Codex memakai escaping Windows; pada macOS/Linux, memakai quoting POSIX. Untuk satu klien AI, gunakan satu konfigurasi saja agar tidak menjalankan dua server MCP lokal yang sama.

### Konfigurasi klien

#### Codex

Pilih tab **Codex**, klik **Copy**, lalu jalankan perintah yang ditampilkan satu kali di terminal. Perintah tersebut sudah memuat command dan args runtime yang benar untuk OS serta instalasi Desktop/CLI aktif. Setelah itu, verifikasi dengan:

```bash
codex mcp list
```

Lihat juga [dokumentasi MCP Codex](https://developers.openai.com/codex/mcp/).

#### JetBrains AI

Buka **Settings → Tools → AI Assistant → Model Context Protocol (MCP)**, lalu salin output dari tab **JetBrains AI** ke konfigurasi JSON JetBrains. Jangan mengganti command atau args dengan `erdbpro mcp`.

Lihat juga [dokumentasi MCP JetBrains](https://www.jetbrains.com/help/ai-assistant/mcp.html).

#### Visual Studio Code

Buat `.vscode/mcp.json` di workspace atau buka **MCP: Open User Configuration**, lalu tempel output dari tab **VS Code**. Output tersebut sudah menggunakan format `servers` dan `type: "stdio"` yang dibutuhkan VS Code.

Setelah disimpan, jalankan **MCP: List Servers** lalu mulai atau restart server `erdbpro`. Lihat [referensi konfigurasi MCP VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration).

#### Hermes Agent

Pilih tab **Hermes Agent**, lalu isi dialog **Add MCP Server** menggunakan nilai yang ditampilkan:

- **Name**: `erdbpro`;
- **Transport**: `stdio`;
- **Command**: nilai `Command` dari panel;
- **Args**: nilai `Args` dari panel; dan
- **Environment**: kosong.

Jangan mengganti nilai tersebut dengan command lama. Jika `Args` menampilkan `(leave empty)`, biarkan field args kosong.

#### Generic MCP (STDIO)

Untuk agen lain yang menerima konfigurasi MCP standar, pilih tab **Generic MCP (STDIO)** dan tempel JSON yang dihasilkan. Gunakan command dan args apa adanya dari panel.

Setelah koneksi berhasil, uji dengan permintaan read-only seperti “daftarkan project dan dokumen Desktop saya”.

### Tool lokal yang tersedia

| Tool | Akses | Fungsi |
| --- | --- | --- |
| `workspace_list_files` | Read-only | Daftar project, Notes, Flowchart, dan ERD. |
| `workspace_search` | Read-only | Mencari project atau file berdasarkan nama atau path. |
| `workspace_resolve_repository` | Read-only | Menemukan workspace yang terhubung dengan folder repositori yang sedang dikerjakan klien AI. |
| `document_read` | Read-only | Membaca satu Note, Flowchart, atau ERD. |
| `history_list` | Read-only | Daftar snapshot pada `entity_changes`. |
| `history_read` | Read-only | Membaca satu snapshot tanpa melakukan restore. |
| `db_list_catalogs` | Read-only | Daftar katalog DB Client tanpa password atau kunci TLS. |
| `db_read_schema` | Read-only | Membaca tabel, kolom, indeks, check, dan foreign key. |
| `db_query_read_only` | Read-only | Menjalankan satu `SELECT`/CTE pada PostgreSQL atau MySQL. |
| `workspace_get_rules` | Read-only | Membaca konvensi desain dan AI Rules Anda untuk ERD, Flowchart, dan Notes. |
| `workspace_propose_changes` | Pengajuan | Mengajukan pembuatan atau perubahan Project, Note, Flowchart, dan ERD (maksimal 20 perubahan). Belum menulis apa pun. |
| `history_restore_propose` | Pengajuan | Mengajukan pemulihan snapshot. |
| `workspace_apply_proposal` | Write | Menunggu keputusan Anda di aplikasi, lalu menerapkan proposal yang disetujui. |

Drawings belum disertakan pada MCP lokal. Struktur database dan record DB Client tidak bisa diubah lewat MCP.

## Persetujuan perubahan

Semua penulisan lewat MCP, lokal maupun Web, memakai dua langkah: klien AI mengajukan perubahan, lalu Anda memutuskannya di ERD Builder Pro. Klien AI, instruksi server, atau Skill tidak bisa menyetujui perubahan.

1. Klien memanggil `workspace_propose_changes` (atau `history_restore_propose`). ERD Builder Pro menyimpan proposal dan membalas dengan preview serta peringatan best practice, misalnya tabel tanpa primary key.
2. Aplikasi menampilkan permintaan itu: Project baru lewat dialog konfirmasi yang juga mendaftar file di dalamnya, file baru atau perubahan lewat dialog dengan preview. Di Web, permintaan di Team menyebut nama Team-nya.
3. Pilih **Allow once**, **Always allow**, atau **Reject**.
4. Klien memanggil `workspace_apply_proposal`, yang menunggu keputusan Anda lalu menerapkannya.

Proposal yang tidak diputuskan dalam 10 menit kedaluwarsa. Proposal ditolak jika dokumennya berubah setelah preview dibuat, dan versi pengaman disimpan ke riwayat sebelum perubahan diterapkan.

**Always allow** disimpan per user, per klien AI, dan per kategori (`projects` atau `files`) sampai Anda mencabutnya. Di Web, klien dikenali dari OAuth `client_id`-nya. Permintaan berikut selalu hanya bisa **Allow once**:

- perubahan yang menghilangkan isi, seperti mengganti seluruh Note atau menghapus tabel, kolom, simbol, atau garis;
- pemulihan riwayat;
- di Team: mengedit file milik anggota lain dan membuat Project Team baru.

Perubahan lewat Always allow dibatasi 100 per klien per jam. Kelola izin di **Settings → MCP Integration**: tab **Agent approvals** mendaftar Always allow per klien dan kategori dengan tombol **Revoke**, dan tab **Recent agent changes** menampilkan permintaan yang sudah diputuskan.

### Mencari file dan workspace

`workspace_search` tersedia di MCP lokal dan Web. Klien AI bisa mencari dengan nama atau path, misalnya `Backend > Notes > Aturan Bisnis`, lalu membaca hasilnya dengan `document_read`.

| Parameter | Keterangan |
| --- | --- |
| `query` | Kata kunci nama atau path, 1–500 karakter. |
| `type` | Opsional: `projects`, `notes`, `flowcharts`, `drawings`, `diagrams`, atau `db_clients` (khusus lokal). |
| `limit` | Opsional, 1–50. Bawaan 20. |

Hasilnya memuat `type`, `uid`, `name`, `path`, `project_uid`, dan `updated_at`.

`workspace_resolve_repository` hanya tersedia di MCP lokal. Tool ini menerima `repository_path`, yaitu folder repositori atau subfolder yang sedang dikerjakan klien AI. Tool mencocokkannya dengan ERD yang terhubung ke repositori lewat panel [Git Repository](../core-features/git-repository.md), lalu mengembalikan informasi repositori, project, ERD yang terhubung, dan daftar file workspace tersebut.

### Perlindungan data lokal

- MCP tidak mengirim password database, private key TLS, atau kredensial koneksi ke klien.
- Query DB Client dipaksa menggunakan sesi read-only, hanya menerima satu `SELECT`/CTE, dan membatasi hasil maksimal 500 baris.
- Penulisan selalu melewati persetujuan di aplikasi; lihat [Persetujuan perubahan](#persetujuan-perubahan).
- Markdown dari klien AI tidak membawa HTML mentah ke Note, dan tautan selain web, email, atau anchor di halaman (misalnya `javascript:`) menjadi teks biasa.
- Sebelum perubahan atau restore diterapkan, versi pengaman disimpan ke `entity_changes` dengan sumber `mcp` atau `restore`.

:::caution
Periksa nama dokumen, preview, dan peringatan sebelum memilih **Allow once** atau **Always allow**. Gunakan Always allow hanya untuk klien AI yang Anda percayai.
:::

## Contoh penggunaan

- “Daftar semua ERD dalam project ini dan jelaskan tabel yang berhubungan dengan autentikasi.”
- “Baca schema katalog PostgreSQL ini dan sarankan indeks tanpa mengubah database.”
- “Baca riwayat Note ini dan bandingkan dua snapshot terakhir.”
- “Buat proposal untuk mengembalikan ERD ini ke snapshot tertentu, lalu tampilkan preview tanpa menerapkannya.”
- “Buat proposal untuk menambahkan ringkasan berikut ke Note dokumentasi.”
- “Buat Project baru berisi ERD dari DBML ini dan Flowchart alur checkout.”
- “Melalui MCP Web, baca Drawings dalam project ini tanpa mengubah workspace.”

## Pemecahan masalah

### `erdbpro: command not found`

Pastikan paket CLI terpasang secara global dan direktori binary npm tersedia pada `PATH`:

```bash
npm install -g erdbpro@latest
erdbpro --version
```

### User lokal tidak ditemukan

Buka instalasi ERD Builder Pro yang sama setidaknya satu kali, lalu jalankan ulang klien MCP.

### Terdapat beberapa user lokal

Tetapkan user secara eksplisit melalui environment variable `ERDBPRO_MCP_USER_ID` pada konfigurasi MCP klien.

### Koneksi DB Client gagal

Uji koneksi dari panel DB Client terlebih dahulu. MCP memakai account, mode TLS, safe mode, dan timeout yang tersimpan di aplikasi tanpa mengekspos kredensial tersebut.

### MCP Web selalu mengembalikan `401`

Pastikan `MCP_PUBLIC_URL` benar-benar sama dengan URL yang dimasukkan ke klien, termasuk path `/api/mcp`, lalu hubungkan ulang klien setelah mengubahnya. Untuk `MCP_AUTH_PROVIDER=local`, pastikan `DATABASE_URL` Pure PostgreSQL, `SUPABASE_URL` tidak diatur, dan consent sudah disetujui oleh user Web App yang benar. Untuk `MCP_AUTH_PROVIDER=supabase`, token harus memiliki `iss` yang sama dengan `MCP_AUTH_ISSUER_URL` (atau `${SUPABASE_URL}/auth/v1`), claim `client_id`, claim `exp`, dan claim `aud` yang sama persis dengan `MCP_PUBLIC_URL`. Token sesi Web App biasa memiliki audience berbeda dan sengaja ditolak.

### Metadata OAuth tidak ditemukan

Pastikan reverse proxy meneruskan path `/.well-known/oauth-protected-resource/...` ke backend yang sama. Untuk `MCP_PUBLIC_URL=https://mcp.example.com/api/mcp`, path metadata adalah `/.well-known/oauth-protected-resource/api/mcp` pada host `mcp.example.com`.

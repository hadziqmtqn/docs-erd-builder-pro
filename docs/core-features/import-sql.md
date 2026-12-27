---
sidebar_position: 3
slug: /core-features/import-sql
---
# Import SQL

**Import SQL** membuat tabel di ERD dari perintah `CREATE TABLE` (*reverse engineering*). Fitur ini cocok untuk memvisualkan database yang sudah ada.

## Cara Mengimpor

1. Buka diagram ERD, lalu klik **Import SQL** di toolbar canvas.
2. Di dialog **Import SQL (Reverse Engineering)**, tempel SQL di **SQL Schema Editor**, atau klik **Upload .sql File**.
3. Klik **Import SQL**. Tombol menampilkan **Parsing...** selama SQL diproses.

Sintaks yang didukung adalah **PostgreSQL** dan **MySQL**. Akhiri setiap statement dengan titik koma (`;`).

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id),
  title VARCHAR(200)
);
```

## Bagian SQL yang Dibaca

| Bagian SQL | Hasil di ERD |
| :--- | :--- |
| `PRIMARY KEY`, `NOT NULL`, `DEFAULT`, dan `UNIQUE` pada satu kolom | Properti kolom |
| `CREATE INDEX`, `CREATE UNIQUE INDEX`, `UNIQUE` pada beberapa kolom, serta `KEY` dan `UNIQUE KEY` di MySQL | Index tabel |
| `CHECK` | Constraint tabel, terlihat di DBML dan hasil export SQL |
| `COMMENT ON` di PostgreSQL dan `COMMENT` di MySQL | Komentar tabel dan kolom |
| `FOREIGN KEY` dan `REFERENCES` | Relasi beserta nama, `ON DELETE`, dan `ON UPDATE` |

`ALTER TABLE` ikut dibaca untuk tabel yang dibuat di SQL yang sama. Karena itu hasil `pg_dump`, `mysqldump`, dan phpMyAdmin bisa langsung diimpor. Baris data di dalamnya dilewati.

## Bagaimana Hasilnya Digabungkan

Import SQL **menambah dan memperbarui**, tidak pernah menghapus tabel atau kolom yang sudah ada.

- **Tabel dengan nama yang sama dan isi berbeda**: muncul langkah tinjauan yang menampilkan setiap perubahan pada kolom, default, `UNIQUE`, index, `CHECK`, komentar, dan foreign key, serta **New Tables**. Klik **Apply Changes** untuk menerapkan atau **Cancel** untuk membatalkan.
- **Kolom yang ada di SQL** mengikuti SQL, termasuk tanda `UNIQUE`. Kolom, index, dan `CHECK` yang hanya ada di ERD tetap seperti semula.
- **Tidak ada perbedaan**: tabel langsung ditambahkan. Bila nama tabel sudah dipakai, tabel baru diberi nama `<nama>_imported_N`. Mengimpor SQL yang sama dua kali akan menggandakan tabel.
- **Foreign key** berubah menjadi relasi di canvas.

Setelah selesai, muncul pesan *Success! N table(s) updated, M table(s) added.* Import dapat dibatalkan dengan **Undo**.

## Batasan dan Pesan Error

Bagian SQL berikut tidak diimpor:

- Index `FULLTEXT`, `SPATIAL`, dan index pada ekspresi seperti `lower(email)`.
- Kondisi `WHERE`, panjang prefix, dan jenis index selain `BTREE` dan `HASH`. Index-nya tetap diimpor tanpa bagian itu, dan index unik dengan `WHERE` menjadi index biasa.
- Nama foreign key yang memakai beberapa kolom. Setiap kolom menjadi satu relasi.
- Presisi waktu seperti `DATETIME(3)`, dan `ON UPDATE CURRENT_TIMESTAMP`.
- Zona waktu pada `timestamp with time zone`, yaitu cara `pg_dump` menulis `timestamptz`. Kolomnya terbaca sebagai `TIMESTAMP`.
- `DEFAULT` pada kolom array seperti `integer[]`, dan `DEFAULT nextval(…)` pada kolom `serial`. Kolomnya tetap diimpor.

`DEFAULT` dan `CHECK` disimpan seperti tertulis. Bila skema PostgreSQL diexport ke MySQL atau sebaliknya, sesuaikan dulu nilai yang hanya dikenal satu database, misalnya `gen_random_uuid()`.

| Pesan | Arti |
| :--- | :--- |
| *Invalid file format. Please upload a .sql file.* | Hanya file `.sql` yang diterima. |
| *No valid CREATE TABLE statements found.* | SQL tidak memuat `CREATE TABLE`. SQL yang hanya berisi `ALTER TABLE` tidak dapat diimpor. |
| *Failed to parse SQL. Check your syntax.* | Sintaks tidak dapat dibaca. Periksa dialek dan titik koma, atau impor per bagian. |

Tombol **Import SQL** tidak tampil bagi pengguna dengan akses baca saja.

## Alternatif

- Untuk menulis skema dengan teks, gunakan [DBML Editor](./dbml-editor.md). SQL yang ditempel ke editor DBML tidak dikonversi.
- Di Desktop dan CLI, [DB Client](./db-client.md) dapat membaca skema langsung dari database dan mengimpornya ke ERD.
- Di Desktop dan CLI, panel [Git Repository](./git-repository.md) membaca skema dari migrasi Laravel, file `.dbml`, atau file `.sql` di repositori.

# Migrasi Database SQLite ke PostgreSQL degnan Pgloader

`pgloader` adalah tools khusus migrasi database yang otomatis menangani konversi tipe data, index, dan constraint.

### Langkah 1 — Install pgloader

```bash
# Ubuntu/Debian
sudo apt-get install pgloader
```

### Langkah 2 — Buat file script migrasi

Buat file `sqlite_to_pg.load`:

```lisp
LOAD DATABASE
     FROM database.sqlite
     INTO postgresql://postgres:password_anda@10.10.10.1:5432/db_name

WITH include drop, create tables, create indexes, reset sequences

SET work_mem to '256MB', maintenance_work_mem to '512MB';
```

> Ganti path SQLite dan connection string PostgreSQL sesuai kondisi Anda.

### Langkah 3 — Jalankan migrasi

```bash
pgloader sqlite_to_pg.load
```

Tunggu proses selesai. pgloader akan otomatis membuat tabel, index, dan memindahkan seluruh data beserta reset auto-increment sequence. Done.

# AGENTS.md

> File ini dibaca otomatis oleh AI coding agent (AI AGENT, OPEN CODE, CLAUDE CODE dll) di awal sesi kerja.
> Tujuannya: kasih konteks project supaya agent tidak perlu menebak-nebak.

## Ringkasan Project

- **Nama:** SIMGOS MONITORING
- **Deskripsi singkat:** Aplikasi pendukung (opsional) untuk memantau status dan performa sistem SIMGOS, khususnya untuk kasus-kasus yang tidak dapat ditangani/terpantau secara langsung oleh sistem SIMGOS utama.
- **Target user:** Tim IT Support dan Administrasi
- **Status:** Active development in production — aplikasi sudah digunakan oleh user nyata, namun masih dalam pengembangan aktif (fitur baru & perbaikan berjalan paralel dengan penggunaan).

> **Catatan untuk agent:** karena status project ini "dikembangkan sambil dipakai", HATI-HATI terhadap breaking change. Fitur yang sudah berjalan dan dipakai user JANGAN diubah/refactor tanpa alasan jelas dari task yang diminta. Selalu asumsikan ada user aktif yang bergantung pada behavior saat ini, kecuali dinyatakan sebaliknya.

## Tech Stack

- **Bahasa:** PHP
- **Framework:** Laravel 13
- **UI:** Tailwind CSS + Alpine JS For Frontend Reactive
- **Backend:** Laravel 13
- **API:** RESTful API
- **Database:** PostgreSQL + Mysql 
- **Testing:** PHPUnit
- **Package manager:** composer 

## Perintah Penting

```bash
bun run dev                 # jalankan dev server
bun run build               # build production
php artisan cache:clear     # clear cache
php artisan route:clear     # clear route cache
php artisan config:clear    # clear config cache
php artisan optimize:clear  # clear all optimize
composer dump-autoload      # dump autoload
```

**WAJIB dijalankan sebelum menganggap task selesai:**
`artisan optimize:clear`

## Struktur Folder

```
app/
  Http/Controllers/
  Services/
  Actions/
  Models/
resources/
  views/
    components/     # Blade component reusable
  js/
    app.js          # Alpine.data()
routes/
  routeModule/
    modul1.php
    modul2.php
  web.php
```

**Aturan:** file baru untuk fitur X selalu masuk ke `features/X/`, jangan disebar ke folder global kecuali benar-benar reusable lintas fitur.

## Konvensi Kode

**Naming**
- `PascalCase` untuk Controller, Model, Livewire/Class component (`UserController`, `Order.php`)
- `camelCase` untuk method, variabel, function (`getActiveUsers()`, `$totalPrice`)
- `snake_case` untuk nama kolom database, migration file, dan config key (`created_at`, `is_active`)
- `kebab-case` untuk nama file Blade view dan route path (`resources/views/user-profile.blade.php`, `/user-profile`)
- `snake_case` untuk key route name (`route('user.show')`, bukan `route('userShow')`)

**Backend (Laravel/PHP)**
- Logic bisnis JANGAN ditaruh di Controller — taruh di Service class (`app/Services/`) atau Action class (`app/Actions/`). Controller cuma orkestrasi: validasi request → panggil service → return response/view.
- Query kompleks pakai Eloquent scope (`scopeActive()`) atau Repository jika query dipakai lintas Controller — jangan tulis raw query berulang di banyak tempat.
- Validasi request WAJIB pakai Form Request class (`php artisan make:request`), jangan validasi manual di dalam Controller.
- Return data ke frontend (kalau ada API/JSON) HARUS lewat API Resource (`php artisan make:resource`), jangan `return $model` langsung.
- Error handling: gunakan custom Exception class di `app/Exceptions/`, tangani lewat `report()`/`render()`, jangan `try/catch` yang cuma `dd()` atau silent fail.

**Frontend (Blade + Alpine.js)**
- Kalau menemukan dead code yang tidak terkait, sebutkan saja ke user — jangan langsung dihapus.
- Kalau perubahanmu membuat import/variabel/fungsi jadi tidak terpakai, itu boleh (bahkan harus) dihapus karena itu akibat langsung dari perubahanmu.
- Jangan hapus dead code yang sudah ada sebelumnya kecuali diminta.
- Tes sederhana: setiap baris yang diubah harus bisa ditelusuri langsung ke permintaan user.

### Goal-Driven Execution
- Ubah setiap task jadi kriteria sukses yang bisa diverifikasi, contoh:
  - "Tambahkan validasi" → "Tulis test untuk input tidak valid, lalu pastikan lolos"
  - "Perbaiki bug ini" → "Tulis test yang mereproduksi bug, lalu pastikan lolos"
  - "Refactor X" → "Pastikan test lolos sebelum dan sesudah refactor"
- Untuk task multi-step, tuliskan rencana singkat dulu sebelum eksekusi, contoh format:
  ```
  1. [Langkah] → verifikasi: [cara cek]
  2. [Langkah] → verifikasi: [cara cek]
  3. [Langkah] → verifikasi: [cara cek]
  ```
- Kriteria sukses yang jelas memungkinkan agent bekerja mandiri tanpa perlu klarifikasi terus-menerus. Kriteria yang samar (misal "buat sampai jalan") bikin agent harus sering nanya balik.

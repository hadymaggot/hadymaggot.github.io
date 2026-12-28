# Restore Database Laravel: Reset Cache Permission Spatie

- URL: https://hadymaggot.github.io/blog/restore-database-laravel-reset-cache-permission-spatie/
- Tanggal: 2026-12-28
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Laravel, Database, Redis, Troubleshooting

> Setelah restore database, cache permission Spatie masih menyimpan snapshot lama sehingga can() salah menolak akses. Reset cache wajib dilakukan.

Setelah database di-restore dari backup, aplikasi Laravel yang memakai spatie/laravel-permission dapat berperilaku tidak konsisten. Seorang pengguna ditolak dengan 403 pada endpoint yang seharusnya boleh diakses, padahal role-nya memiliki permission yang dibutuhkan. Restore biasanya diperlukan karena `migrate:fresh --seed` menghapus data transaksional yang tidak diisi ulang oleh seeder, sehingga database hanya berisi master data dan akun bawaan.

### Gejala

Middleware `permission:log.view`, `$user->can('log.view')`, dan `hasPermissionTo()` mengembalikan false. Sementara itu `getAllPermissions()` tetap mengembalikan daftar yang benar. Resource yang dikirim ke frontend memakai method terakhir, sehingga frontend menampilkan menu dan tombol yang tersedia, tetapi backend menolak request-nya. Keduanya tampak tidak sepakat tentang hak akses yang sama.

### Penyebab

Package menyimpan daftar permission, role, dan relasi pivot di cache dengan key `spatie.permission.cache`, umumnya di Redis. Pengecekan `can()` dan `hasPermissionTo()` membaca cache itu, sedangkan `getAllPermissions()` menjalankan query relasi langsung ke database. Restore mengganti isi tabel `permissions`, `roles`, dan pivot di level database tanpa melewati Eloquent, sehingga event yang biasanya menghapus cache tidak pernah terpicu. Cache tetap memegang snapshot sebelum restore.

### Diagnosis dan perbaikan

Bandingkan kedua jalur pada akun yang sama lewat tinker. Hasil false pada yang pertama dan true pada yang kedua menunjukkan cache yang basi.
$user = App\Models\User::find(<id>);
$user->can('log.view');
$user->getAllPermissions()->pluck('name')->contains('log.view');
Perbaikannya adalah mengosongkan cache itu pada service yang memegang tabel permission. Langkah ini sebaiknya menjadi bagian tetap dari prosedur restore, bersama snapshot pengaman sebelum data ditimpa.
pg_dump -Fc <db> -f /tmp/<db>-pre-restore.dump
pg_restore --clean --if-exists --no-owner -d <db> /tmp/<db>.dump
docker compose exec <service> php artisan permission:cache-reset
### Akibat jika dilewati

Pengguna sah tertolak tanpa error yang jelas di log, dan gejalanya sulit dikenali karena data di database sudah benar. Risiko sebaliknya lebih serius: permission yang sudah dicabut sebelum backup dibuat dapat tetap berlaku karena snapshot lama di cache masih mengizinkannya. Selama cache belum direset, hak akses yang ditegakkan aplikasi tidak sama dengan isi database.

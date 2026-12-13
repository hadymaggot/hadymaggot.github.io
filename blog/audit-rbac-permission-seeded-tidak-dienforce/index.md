# Audit RBAC: Permission yang Di-seed tapi Tidak Di-enforce

- URL: https://hadymaggot.github.io/blog/audit-rbac-permission-seeded-tidak-dienforce/
- Tanggal: 2026-12-13
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Security, Laravel, Testing

> Permission yang di-seed tetapi tidak dicek di kode menyesatkan admin. Audit dengan grep dan kunci dengan test konsistensi di CI.

Audit terhadap tabel permission pada aplikasi Laravel dengan Spatie Permission menunjukkan bahwa hampir separuh permission yang di-seed tidak pernah dipakai. Tidak ada middleware, policy, maupun pengecekan di frontend yang mereferensikannya. Permission itu hanya ada di seeder dan di daftar yang ditampilkan pada halaman manajemen role.

### Gejala dan penyebab

Aplikasi terdiri dari beberapa service. Hanya service yang mengelola role dan pengguna yang memasang middleware permission. Service lain memutuskan akses dari role yang diteruskan gateway lewat header, mengikuti pola aplikasi lama. Transisi workflow dikendalikan method model yang membaca role aktor, bukan permission. Seeder tetap membuat permission granular dengan alasan kompatibilitas di masa depan.

Akibatnya, admin melihat checkbox seperti `unit.create` di interface, mencabutnya dari sebuah role, dan tidak ada yang berubah: role itu tetap dapat membuat unit. Kontrol yang tampak aktif padahal tidak berfungsi lebih berbahaya daripada kontrol yang memang tidak ada, karena admin mengira akses sudah dibatasi.

Ada pula dua sistem yang berjalan paralel. Permission dipakai untuk pengguna berbasis sesi, sedangkan ability pada token service account dibaca dari header. Nama keduanya mirip, sehingga ability token ikut ter-seed sebagai permission dan membingungkan orang yang membaca daftar.

### Cara diagnosis

Ambil semua nama permission dari seeder, lalu hitung referensi tiap nama di seluruh kode dengan mengecualikan seeder dan catalog untuk interface. Bentuk pemanggilan yang perlu dicakup adalah string middleware, `can()`, `@can`, dan pengecekan di frontend.

while read -r p; do
  n=$(grep -rn --exclude=RolePermissionSeeder.php --exclude=PermissionController.php \
    -e "permission:$p" -e "'$p'" app routes frontend/src | wc -l)
  echo "$n $p"
done < permissions.txt | sort -n

Nama dengan hasil 0 adalah kandidat dead dan harus diverifikasi manual, karena nama permission dapat disusun secara dinamis. Permission yang hanya dipakai untuk menyembunyikan menu juga perlu dibedakan dari enforcement: menyembunyikan menu tidak membuat backend menolak request.

### Perbaikan

Ada dua pilihan. Permission yang tidak di-enforce dihapus dari seeder, atau dipertahankan dengan komentar yang menyebut statusnya sebagai rencana. Pilihan kedua hanya aman jika alasannya tertulis, sebab tanpa catatan itu tidak ada yang tahu apakah permission tersebut sengaja dibiarkan. Keputusan yang lebih besar, seperti menyatukan permission dan ability token atau memindahkan service lain ke middleware permission, sebaiknya dipisahkan dari pembersihan ini.

Apa pun pilihannya, kunci hasilnya dengan test yang gagal ketika seeder memuat permission tanpa referensi dan tanpa entri di allowlist eksplisit.

public function test_every_seeded_permission_is_enforced(): void
{
    $unused = collect(SeededPermissions::names())
        ->reject(fn ($name) => $this->isReferenced($name))
        ->diff(self::PLANNED)
        ->values()
        ->all();

    $this->assertSame([], $unused);
}

### Akibat jika dibiarkan

Permission mati terus bertambah setiap kali developer menyalin daftar dari seeder lama, dan rasio antara permission aktif dan permission kosong makin sulit dibaca. Admin akan mengonfigurasi role berdasarkan checkbox yang tidak berefek, lalu menganggap pembatasan sudah berlaku. Pada audit keamanan, kondisi ini dicatat sebagai kontrol yang tidak efektif, bukan sekadar kerapian kode.

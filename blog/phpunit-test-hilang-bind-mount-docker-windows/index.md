# PHPUnit Melewatkan Test Diam-diam di Bind Mount Windows

- URL: https://hadymaggot.github.io/blog/phpunit-test-hilang-bind-mount-docker-windows/
- Tanggal: 2026-12-01
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Docker, Testing, Windows, Troubleshooting

> PHPUnit di bind mount Docker Desktop Windows bisa melewatkan test tanpa warning. Hitung dengan --list-tests dan jalankan dari file system container.

### Gejala

Suite PHPUnit yang biasanya menjalankan 679 test tiba-tiba hanya menjalankan 92. Tidak ada warning dan tidak ada error, sehingga hasilnya tampak hijau. Opsi `--filter` dengan pola alternasi seperti `X|Y` menjawab "No tests executed" padahal kedua test itu ada di source.

### Penyebab dan diagnosis

Pada bind mount Docker Desktop di Windows, `DirectoryIterator` dan `RecursiveDirectoryIterator` hanya melihat sebagian isi direktori. Kedua class itu memakai `rewinddir`. Pada kasus ini, hanya 43 dari 82 file di direktori test Feature yang terbaca, sedangkan `glob` dan `readdir` polos menampilkan semuanya. PHPUnit menemukan file test lewat iterator tersebut, sehingga file yang tidak terlihat tidak pernah dimuat. Recreate container dan memindahkan file ke subfolder tidak mengubah apa pun.

Diagnosis paling cepat adalah menghitung test yang terdeteksi lalu membandingkannya dengan jumlah yang seharusnya ada.
docker exec <container> ./vendor/bin/phpunit --list-tests | grep -c "^ - "
Jika angkanya jauh di bawah jumlah test sebenarnya, bug ini aktif.

### Perbaikan

Salin kode ke file system container, lalu jalankan PHPUnit dari salinan itu. Direktori `vendor` cukup di-symlink untuk menjalankan kode yang sama dengan checkout utama.
rm -rf /tmp/run-tests && mkdir /tmp/run-tests
cd <app-dir> && tar cf - --exclude=./vendor --exclude=./node_modules --exclude=./storage/logs . | tar xf - -C /tmp/run-tests
ln -s <app-dir>/vendor /tmp/run-tests/vendor
mkdir -p /tmp/run-tests/storage/logs
cd /tmp/run-tests && ./vendor/bin/phpunit
Hapus `/tmp/run-tests` setelah selesai.

Cara ini keliru jika yang diuji adalah kode dari worktree atau checkout lain. Symlink membuat autoloader me-resolve namespace aplikasi ke checkout utama, sehingga test menjalankan kode lama tanpa peringatan. Untuk kasus itu, salin direktori service ke container, salin `vendor` secara penuh (sekitar 170 MB), lalu regenerasi autoloader di salinan.
docker cp <service-dir> <container>:/tmp/run-tests-x
docker exec <container> cp -a <app-dir>/vendor /tmp/run-tests-x/vendor
docker exec -w /tmp/run-tests-x <container> composer dump-autoload --no-scripts
Langkah `dump-autoload` wajib. Classmap bawaan dapat memuat class dari perubahan yang belum di-commit di checkout utama, dan hasilnya error "Failed to open stream".

### Akibat jika dilewatkan

Suite yang hijau dengan separuh test hilang tampak sama dengan suite yang lengkap. Regresi pada file yang tidak ikut terbaca lolos ke review dan deploy, dan hasil yang dilaporkan sebagai lulus tidak punya nilai bukti. Selama bug aktif, angka dari run di bind mount tidak dapat dipercaya.

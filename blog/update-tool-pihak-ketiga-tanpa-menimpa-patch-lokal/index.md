# Update Tool Pihak Ketiga Tanpa Menimpa Patch Lokal

- URL: https://hadymaggot.github.io/blog/update-tool-pihak-ketiga-tanpa-menimpa-patch-lokal/
- Tanggal: 2026-12-26
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Tooling, Workflow, DevOps

> Perintah update dari installer pihak ketiga menimpa patch lokal. Perbarui lewat clone sementara, baca diff, lalu pasang kembali penyesuaian lokal.

### Gejala dan penyebab

Sebuah paket template atau konfigurasi pihak ketiga disalin ke direktori lokal, lalu disesuaikan dengan kebutuhan setempat. Deskripsinya dipersempit, izin menjalankan perintah tertentu dicabut, dan satu modul sengaja tidak dipasang karena bertentangan dengan aturan yang sudah berlaku. Setiap file juga mendapat bagian "Catatan lokal". Paket itu menyediakan installer dengan opsi `--update`. Setelah opsi itu dijalankan, seluruh penyesuaian hilang, modul yang ditolak kembali terpasang, dan installer menambahkan baris pointer ke file konfigurasi global lain.

Installer menganggap direktori target sepenuhnya miliknya. Ia menyalin file upstream versi terbaru tanpa membandingkannya dengan isi yang sudah ada, sehingga file yang diubah secara lokal diperlakukan sama dengan file asli. Side effect pada file di luar direktori target baru terlihat ketika seseorang memeriksa diff konfigurasi global. Ini bukan bug installer, karena installer memang dirancang untuk instalasi yang tidak diubah.

### Diagnosis

Langkah pertama adalah mengetahui versi upstream yang terpasang, yaitu tag dan commit saat file disalin. Tanpa catatan itu, patch lokal tidak dapat dipisahkan dari perubahan upstream. Jika versinya diketahui, selisih antara upstream dan isi terpasang adalah daftar patch lokal yang harus dipertahankan.
git clone --depth 1 --branch <installed-tag> <repo-url> /tmp/base
diff -ru /tmp/base/<subdir> <install-dir> > local-changes.diff
### Perbaikan

Update dilakukan secara manual melalui direktori sementara. Clone versi baru, lalu baca diff antara versi lama dan versi baru agar perubahan upstream dipahami sebelum dipasang. Setelah itu salin hanya modul yang memang dipakai, pasang kembali patch lokal, dan bandingkan ulang hasilnya dengan upstream.
git clone --depth 1 --branch <new-tag> <repo-url> /tmp/new
diff -ru /tmp/base/<subdir> /tmp/new/<subdir>
cp -r /tmp/new/<subdir>/<module> <install-dir>/
# re-apply local changes recorded in local-changes.diff
diff -ru /tmp/new/<subdir> <install-dir>
Diff terakhir harus berisi tepat penyesuaian lokal yang tercatat, tidak lebih dan tidak kurang. Agar langkah ini dapat diulang, simpan catatan yang memuat versi terpasang, daftar modul yang sengaja tidak dipasang beserta alasannya, dan larangan menjalankan installer otomatis. Penyesuaian di dalam file sebaiknya dikumpulkan dalam satu bagian bertanda agar mudah dikenali saat dipasang kembali.

### Akibat jika aturan dilanggar

Menjalankan installer di atas instalasi yang sudah diubah mengembalikan semua keputusan lokal ke bawaan upstream tanpa peringatan. Izin perintah yang sengaja dicabut aktif kembali, modul yang ditolak ikut dimuat, dan file konfigurasi lain berubah tanpa review. Kerusakan seperti ini sering baru terdeteksi setelah perilaku sistem berubah, dan saat itu versi lama yang menjadi acuan sudah tertimpa.

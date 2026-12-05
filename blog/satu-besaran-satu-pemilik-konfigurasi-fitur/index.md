# Satu Besaran, Satu Pemilik: Hindari Konstanta Ganda

- URL: https://hadymaggot.github.io/blog/satu-besaran-satu-pemilik-konfigurasi-fitur/
- Tanggal: 2026-12-05
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Engineering, DevOps, Architecture

> Konfigurasi perilaku yang ditulis tetap di kode memaksa deploy untuk berubah dan mudah berbeda dari aturan serupa di tempat lain.

Sebuah fitur sering punya beberapa variasi perilaku, misalnya cara sebuah entitas menentukan jangkauan atau ambang yang dipakainya. Pola yang paling cepat ditulis adalah menaruh pemetaan itu sebagai konstanta atau mapping tetap di kode: jenis A memakai nilai sekian, jenis B memakai nilai lain. Pola ini bekerja baik pada awalnya, tetapi mulai menyulitkan begitu jumlah variasi bertambah atau nilainya perlu berubah tanpa menunggu siklus deploy.

### Gejala yang muncul

Tanda paling jelas adalah setiap perubahan kecil pada satu nilai ambang atau mode berujung pada pull request, review, build, dan deploy ulang, padahal perubahan itu semestinya setara dengan mengedit satu baris data. Tanda kedua, yang lebih berbahaya, adalah munculnya dua sumber kebenaran untuk besaran yang sama. Satu modul menyimpan angka toleransi di satu tempat, modul lain menyalin angka yang sama ke konstanta sendiri. Begitu salah satu diubah tanpa mengubah yang lain, perilaku sistem jadi tidak konsisten antar fitur yang seharusnya mengacu pada aturan yang sama.

### Penyebab

Akar masalahnya adalah pencampuran dua hal yang berbeda: entitas yang memilih mode, dan entitas yang menjadi pemilik nilai. Ketika sebuah fitur baru perlu berperilaku berbeda tergantung kategori, cara termudah adalah menyalin nilai yang sudah ada ke tempat baru. Nilai itu lalu punya dua pemilik, dan tidak ada mekanisme yang memastikan keduanya tetap sinkron saat salah satunya diubah.

### Cara diagnosis

Periksa setiap konstanta atau mapping tetap di kode yang menentukan perilaku fitur, lalu tanyakan apakah nilai itu sudah punya sumber lain di sistem. Pola pencarian yang berguna:
grep -rn "THRESHOLD\|DEFAULT_MODE\|_CONFIG =" src/
Jika ditemukan dua tempat yang menyimpan angka serupa untuk tujuan yang sama, itu tanda duplikasi pemilik. Diagnosis kedua adalah mengecek apakah menambah satu opsi baru pada fitur tersebut menuntut perubahan kode atau cukup menambah baris data.

### Perbaikan

Pindahkan pilihan perilaku menjadi field per record yang dapat diedit melalui form atau endpoint, dengan daftar pilihan dibaca dari backend saat runtime, bukan konstanta yang ditulis di frontend. Untuk besaran seperti ambang atau toleransi, pastikan hanya satu entitas yang menjadi pemiliknya; entitas lain yang membutuhkan nilai itu hanya memilih mode atau mereferensikan pemiliknya, tidak menyalin angkanya. Struktur endpoint sederhana bisa berbentuk berikut.
{
  "id": 101,
  "mode": "inherit_from_parent",
  "override_value": null
}
Untuk record lama yang sudah ada sebelum perubahan ini, nilai awal cukup diisi lewat satu migrasi data sekali jalan, bukan lewat kode yang terus membaca nilai lama secara implisit.

### Akibat jika aturan ini dilangggar

Tanpa pemisahan pemilik yang jelas, sistem rentan terhadap drift konfigurasi: dua fitur yang semestinya konsisten mulai menampilkan hasil berbeda untuk kasus yang sama, dan penyebabnya sulit dilacak karena masing-masing modul tampak benar jika dibaca sendiri-sendiri. Investigasi insiden seperti ini memakan waktu lebih lama dibanding kalau konfigurasi terpusat sejak awal, karena yang perlu diperiksa bukan satu tempat, melainkan seluruh titik yang mungkin menyimpan salinan nilai yang sama.

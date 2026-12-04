# Jadwal Pembaruan Image CI dan Kewajiban Image Prune

- URL: https://hadymaggot.github.io/blog/jadwal-pembaruan-image-ci-dan-image-prune/
- Tanggal: 2026-12-04
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: CI/CD, Docker, DevOps, Operations

> Tag :latest pada image security scanner tidak otomatis segar; tanpa jadwal pull dan image prune, runner bisa memakai versi berumur bulanan.

Banyak pipeline CI memanggil image container dengan tag `:latest` untuk tool seperti static analyzer, vulnerability scanner, atau secret scanner, dengan asumsi tag itu akan selalu membawa versi terbaru. Asumsi ini keliru begitu runner menyimpan image secara lokal: Docker hanya menarik ulang sebuah tag ketika layer digest di registry berubah dan runner diminta melakukan pull, bukan secara otomatis pada setiap job.

### Gejala yang Muncul

Tanda paling umum adalah peringatan dari tool itu sendiri, misalnya pesan bahwa versi baru sudah tersedia padahal workflow sudah berjalan rutin. Jika dicek, umur image yang dipakai runner bisa tertinggal lima sampai delapan minggu dari rilis terbaru, meski job CI tampak berjalan normal setiap hari.

### Penyebab

Ketika workflow memanggil `docker run` dengan tag `:latest` tanpa langkah `docker pull` eksplisit sebelumnya, Docker memakai image yang sudah ada di cache lokal runner selama nama dan tag itu cocok. Tanpa pemicu pull yang disengaja, image lama bisa tersimpan tanpa batas waktu, terutama pada self-hosted runner yang tidak dibersihkan ulang seperti runner ephemeral di cloud.

### Cara Diagnosis

Bandingkan digest image lokal dengan digest terbaru di registry untuk setiap tool yang dipanggil lewat `docker run` di workflow.
docker image inspect <image>:latest --format '{{.Created}}'
docker manifest inspect <image>:latest
Jika tanggal `Created` jauh lebih tua dari rilis terbaru tool, berarti runner tidak pernah menarik ulang image tersebut sejak pertama kali di-cache.

### Perbaikan

Pisahkan siklus pembaruan tool dari siklus run CI harian. Jadwalkan pull image terbaru lewat cron mingguan, bukan pada setiap eksekusi pipeline, lalu bersihkan image lama agar tidak menumpuk di disk runner.
on:
  schedule:
    - cron: '0 0 * * 0'

jobs:
  refresh-tools:
    runs-on: self-hosted
    steps:
      - run: docker pull <registry>/<tool>:latest
      - run: docker image prune --force
Setiap image baru yang dipanggil lewat `docker run` di workflow harus ditambahkan ke daftar pull pada job terjadwal ini, termasuk ketika ada tool tambahan di kemudian hari.

### Akibat Jika Diabaikan

Tanpa jadwal pull yang jelas dan langkah image prune, runner akan terus memakai versi tool yang kedaluwarsa sehingga hasil scan bisa melewatkan temuan yang baru ditambahkan di rilis terkini, sementara disk runner membengkak oleh layer image lama yang tidak pernah dihapus. Pada deployment dengan lebih dari satu runner, ketimpangan versi antar runner juga membuat hasil scan tidak konsisten tergantung runner mana yang menjalankan job.

# Deploy Produksi Self-Provisioning: Tanpa Langkah Manual

- URL: https://hadymaggot.github.io/blog/deploy-produksi-self-provisioning-tanpa-langkah-manual/
- Tanggal: 2026-12-20
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: DevOps, Operations, CI/CD

> Produksi harus bisa dipasang ulang hanya dari pipeline. Seeding data master, akun awal, dan aset peta dibuat otomatis dan idempotent, bukan disalin manual.

Deploy yang masih memerlukan langkah tangan setelah pipeline selesai, seperti menyalin file data dengan scp, menjalankan seeder, atau mengunggah aset peta, menghasilkan environment yang tidak dapat dipasang ulang. Langkah semacam itu tidak tercatat, mudah terlupa, dan baru terlihat ketika server harus dibangun dari awal.

### Gejala

Container naik dan healthcheck hijau, tetapi aplikasi kosong. Data master belum ada, akun awal belum dibuat, dan peta dasar tidak tampil. Di staging semuanya lengkap karena seseorang pernah menyiapkannya secara manual. Perbaikan tercepat adalah menyalin file ke server, dan hasilnya memang tampak selesai. Namun keadaan server kini menyimpang dari apa yang didefinisikan di repository.

### Penyebab

Pipeline hanya menjamin image dan container berjalan, bukan kelengkapan data yang dibutuhkan aplikasi. Data pendukung berada di luar image, flag seeding bergantung pada isi file environment di server, dan aset besar seperti tile peta disiapkan sekali oleh satu orang. Ketiganya adalah ketergantungan implisit yang tidak dikelola pipeline.

### Perbaikan

Setiap ketergantungan dipindahkan ke pipeline atau entrypoint. Job deploy menyalin file data pendukung dari repository ke direktori yang di-mount. Compose produksi memaksa flag seeding aktif, bukan menyerahkannya ke file environment.
services:
  app:
    environment:
      SEED_MASTER_DATA: "1"
    volumes:
      - ./supporting-data:/app/data/supporting:ro

Aset besar dihasilkan oleh job tersendiri yang memeriksa object storage lebih dulu dan hanya mengekstrak bila belum ada. Contohnya extract PMTiles dari data OpenStreetMap publik untuk basemap self-hosted.
if ! aws s3 ls "s3://<bucket>/basemap.pmtiles" > /dev/null 2>&1; then
  pmtiles extract <source-url> basemap.pmtiles --bbox=<bbox>
  aws s3 cp basemap.pmtiles "s3://<bucket>/basemap.pmtiles"
fi

Seeder dan job ekstraksi harus idempotent, karena akan berjalan pada setiap deploy. Seeder memakai upsert atas kunci yang stabil, dan akun awal dibuat hanya bila belum ada.

### Akibat jika dilanggar

Setiap langkah manual menambah selisih antara repository dan server. Selisih itu muncul saat disaster recovery, pindah host, atau saat anggota tim lain melakukan deploy pertama dan mendapati aplikasi kosong tanpa petunjuk penyebabnya. Aturan praktisnya: jika sesuatu belum tersedia di produksi, perbaiki pipeline atau entrypoint, bukan server. Pengujian paling jujur adalah memasang ulang ke environment kosong dan memastikan aplikasi langsung berfungsi penuh.

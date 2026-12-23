# Docker Compose: Variabel Literal dan Warisan env_file

- URL: https://hadymaggot.github.io/blog/docker-compose-env-file-variabel-literal/
- Tanggal: 2026-12-23
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Docker, Troubleshooting, DevOps

> Variabel yang ditulis literal di compose punya dua sumber kebenaran; service yang tidak menimpanya mewarisi nilai .env apa adanya.

### Gejala

Pada setup Compose dengan banyak microservice, file override untuk development sering memuat seluruh `.env` ke tiap service lewat `env_file`. Blok `environment:` di file compose utama menimpa nilai dari `.env`. Akibatnya variabel yang ditulis literal di compose punya dua sumber kebenaran. Service yang menuliskannya memakai nilai compose, sedangkan service yang tidak menuliskannya mewarisi `.env` apa adanya.

Gejalanya sunyi. Dua service memanggil endpoint yang sama lewat variabel URL yang sama, tetapi satu berhasil dan satu gagal. Contohnya, `.env` berisi URL ke port WebSocket sebuah service, padahal endpoint HTTP internalnya ada di port lain. Service pertama aman karena compose menulis port HTTP yang benar. Service kedua mewarisi `.env`, mengirim request ke port yang salah, lalu menerima 404. Siaran realtime dari service kedua tidak pernah sampai ke browser, dan tidak ada error yang terlihat di sisi klien.

### Diagnosis

Bandingkan nilai efektif di dalam container, bukan isi file. Nilai yang sudah di-resolve oleh Compose dan nilai yang benar-benar dipakai proses dapat diperiksa dengan dua perintah berikut.
docker compose -f docker-compose.yml -f docker-compose.dev.yml config
docker compose exec <service> printenv <KEY>
Jika key yang sama bernilai berbeda di dua service, salah satunya mewarisi `.env` sementara yang lain ditimpa oleh compose.

### Perbaikan

Tulis semua variabel URL antar-service di compose dalam bentuk interpolasi, dengan default yang sama persis dengan `.env.example`. File `.env` lokal kemudian harus identik dengan `.env.example` untuk key tersebut.
services:
  service-a:
    environment:
      PEER_SERVICE_URL: ${PEER_SERVICE_URL:-http://peer:<port-http>}
Satu script kecil di repo dapat menjaga konsistensi ini. Script membaca `.env`, membandingkannya dengan default di compose, lalu keluar dengan exit code 1 disertai pesan jika ada yang melenceng.

Tidak semua selisih antara `.env` dan compose adalah kesalahan. `APP_NAME` per service, mailer berjenis log di development, nomor database Redis per service, dan alamat bind server (bukan alamat yang dipakai klien) memang sengaja berbeda. Menyeragamkannya merusak isolasi antar-service.

### Perubahan tidak berlaku di container yang sudah jalan

Environment dibaca saat container dibuat. Mengubah `.env` atau compose tidak memengaruhi container yang sedang berjalan, sehingga service terkait harus dibuat ulang.
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --no-deps <service>
Tanpa langkah ini, file sudah benar tetapi perilaku runtime masih memakai nilai lama, dan hasil pengujian menyesatkan.

# Isolasi Database Uji: Override Env yang Diabaikan

- URL: https://hadymaggot.github.io/blog/isolasi-database-uji-override-env-diabaikan/
- Tanggal: 2026-12-10
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Docker, Database, Testing, Python

> Override DATABASE_URL tidak berlaku jika settings membaca POSTGRES_DB. Buktikan database aktif lewat current_database() sebelum migrate atau test.

### Gejala dan Penyebab

Sebuah container uji dijalankan dengan `docker compose run` dan override `-e DATABASE_URL=postgres://.../<db_uji>`. Migration dari branch fitur, script e2e, dan server uji berjalan tanpa error. Semua perubahan itu ternyata mendarat di database development yang dipakai stack lokal dengan image dari branch utama. Migration baru sudah ter-apply, data uji bercampur dengan data kerja, dan kolom NOT NULL baru dapat memutus aplikasi yang masih memakai image lama.

Penyebabnya sederhana. Settings Django tidak membaca `DATABASE_URL`, tetapi menyusun `DATABASES` dari variabel terpisah seperti `POSTGRES_DB` dan `POSTGRES_HOST`. Environment variable yang tidak dibaca kode tidak menimbulkan error. Variabel itu diabaikan begitu saja, dan container tetap memakai nilai dari file env compose, yaitu database development.

Pola yang sama berlaku untuk layanan stateful lain. Broker Celery dan cache Redis yang memakai db 0 milik development ikut menerima tulisan dari test. Fixture yang hanya mengalihkan `MEDIA_ROOT` juga tidak berpengaruh jika backend media yang aktif adalah storage S3, sehingga setiap test menulis object ke bucket development.

### Diagnosis Sebelum Menulis

Nama variabel yang benar harus diambil dari kode settings, bukan dari konvensi umum. Sebelum menjalankan migrate atau script yang menulis data, buktikan database yang benar-benar terhubung:
docker exec <container> python manage.py shell -c "from django.db import connection; c = connection.cursor(); c.execute('select current_database()'); print(c.fetchone())"
docker exec <container> python manage.py shell -c "from django.conf import settings; print(settings.DATABASES['default']['NAME'])"
Pemeriksaan ini menunjukkan nilai yang dipakai runtime, bukan nilai yang diasumsikan dari perintah `run`.

### Perbaikan

Override harus memakai variabel yang dibaca settings, dan setiap layanan stateful mendapat namespace sendiri:
docker compose run --rm \
  -e POSTGRES_DB=<db_uji> \
  -e REDIS_URL=redis://redis:6379/5 \
  -e REDIS_CACHE_URL=redis://redis:6379/6 \
  -e MEDIA_BACKEND=filesystem \
  <service> python manage.py migrate
Untuk storage, `conftest.py` sebaiknya memaksa `FileSystemStorage` sementara selama test, kecuali sebuah flag eksplisit meminta jalur S3. Jalur S3 diuji dengan container MinIO sementara yang memiliki bucket sendiri, bukan bucket development.

### Akibat Jika Dilanggar

Database development menerima schema dari branch yang belum di-merge, sehingga pemulihannya memerlukan migrate mundur atau restore dari backup. Task Celery dari test dapat dikonsumsi worker development, dan object uji menumpuk di bucket development sampai job pembersihan berjalan. Bagian paling berbahaya adalah tidak adanya sinyal: tidak ada error, tidak ada peringatan, dan kerusakan baru terlihat ketika stack development gagal naik.

# Metrik Total vs SUM Baris Menipu Validasi Migrasi

- URL: https://hadymaggot.github.io/blog/metrik-total-vs-sum-baris-menipu-validasi-migrasi/
- Tanggal: 2027-01-01
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Migrasi, Database, Data, Testing

> Mencocokkan total header dengan SUM baris hanya mengukur konsistensi internal. Validasi migrasi harus membandingkan tiap level langsung ke legacy.

Saat memindahkan data dari sistem legacy, pola header dan detail sering muncul. Satu laporan menyimpan kolom total, dan baris detailnya menyimpan nilai per item. Metrik validasi yang terasa wajar adalah membandingkan total header dengan SUM baris detail. Jika keduanya cocok, laporan dianggap sehat. Metrik ini menyesatkan, dan dapat mendorong keputusan untuk membatalkan perbaikan yang sebenarnya benar.

### Mengapa metrik ini menipu

Total vs SUM hanya mengukur konsistensi internal database tujuan. Metrik ini tidak mengukur kesetiaan pada legacy. Ia juga tidak dapat menunjukkan sisi mana yang salah. Dua kesalahan dapat saling menutupi: baris detail yang salah kebetulan berjumlah sama dengan total header yang juga salah, sehingga laporan tampak sehat.

Akibatnya terlihat saat baris detail diperbaiki agar setia pada legacy. Header yang dulu ditimpa hasil kalkulasi ulang kini tidak cocok lagi, dan laporan itu berpindah ke kategori rusak. Dalam satu kasus, sekitar 7% sampel yang semula sehat menjadi rusak setelah perbaikan diterapkan, padahal di level baris tidak ada satu kategori pun yang memburuk. Penyebabnya adalah total header yang pernah ditimpa oleh recalc massal sebelum ada guard yang membekukan total hasil migrasi. Rasio penyimpangannya konsisten dengan faktor kalkulasi tertentu, sebuah jejak yang jelas bahwa nilai itu bukan berasal dari legacy.

### Cara diagnosis yang benar

Ukur dua hal secara terpisah, dan keduanya dibandingkan langsung dengan legacy. Pertama, nilai per baris detail terhadap nilai baris legacy. Kedua, total header terhadap total header legacy. Legacy sendiri perlu diperiksa konsistensinya; jika total legacy cocok dengan SUM barisnya pada hampir semua laporan, legacy layak dijadikan acuan.
SELECT COUNT(*) AS header_mismatch
FROM <target_header> h
JOIN <legacy_total_local> l ON l.legacy_id = h.legacy_id
WHERE ABS(h.total - l.total) > 0.001;
Regresi juga wajib diuji pada sampel yang sudah sehat, bukan hanya pada populasi yang rusak. Jika yang diukur hanya data rusak, kerusakan yang ditimbulkan oleh perbaikan itu sendiri tidak akan pernah terlihat. Saat angka memburuk, periksa dulu sisi mana yang menyimpang dari legacy sebelum menyimpulkan bahwa perbaikannya salah.

### Catatan performa untuk foreign data wrapper

Jika legacy diakses lewat foreign data wrapper seperti mysql_fdw atau postgres_fdw, join langsung ke foreign table untuk UPDATE massal sangat lambat. Puluhan ribu baris dapat melewati timeout beberapa menit. Materialisasi data acuan ke tabel lokal dengan PRIMARY KEY terlebih dahulu, lalu lakukan join terhadap tabel itu.
CREATE TABLE <legacy_total_local> AS
SELECT legacy_id, total FROM <foreign_schema>.<legacy_table>;
ALTER TABLE <legacy_total_local> ADD PRIMARY KEY (legacy_id);
Jika aturan ini dilanggar, tim akan mengejar metrik yang salah. Perbaikan yang membuat data lebih setia dapat dibatalkan karena angkanya tampak memburuk, sementara data yang keliru tetap lolos karena kesalahannya saling menutupi.

# Tampilan Data Hemat Row: Angka Status di Filter

- URL: https://hadymaggot.github.io/blog/tampilan-data-hemat-row-angka-status-di-filter/
- Tanggal: 2026-12-19
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Frontend, Web Development, Engineering

> Kartu ringkasan yang mengulang angka filter status membuang ruang tabel. Letakkan hitungan di chip filter dan padatkan baris judul.

Halaman validasi atau daftar temuan sering dibuka dengan deretan kartu ringkasan: total, lolos, gagal, menunggu. Tepat di bawahnya ada filter status dengan angka yang sama. Informasi yang sama tampil dua kali, sementara tabel yang menjadi isi utama halaman terdorong ke bawah.

### Ruang layar adalah anggaran

Layar kerja dipakai untuk membaca dan membandingkan data. Setiap baris vertikal yang dipakai untuk ringkasan mengurangi jumlah row tabel yang terlihat tanpa scroll. Pada layar laptop dengan tinggi 768 px, header aplikasi, kartu ringkasan, dan toolbar filter dapat memakan lebih dari sepertiga viewport. Kartu yang hanya mengulang angka filter tidak menambah informasi, hanya menambah tinggi.

### Cara menerapkan

Angka per status ditempatkan pada kontrol filter itu sendiri, misalnya chip atau segmented control yang memuat label dan jumlah dalam satu elemen. Judul, status, dan metrik utama berada dalam satu baris.
Sebelum:
[ Judul halaman ]
[ Total 120 ] [ Lolos 80 ] [ Gagal 25 ] [ Menunggu 15 ]
[ Semua | Lolos | Gagal | Menunggu ]
[ tabel ... ]

Sesudah:
[ Judul halaman  · info kecil inline ]  [ Semua 120 | Lolos 80 | Gagal 25 | Menunggu 15 ]
[ tabel ... ]
Beberapa aturan pendukung menjaga baris tetap rapat. Informasi tambahan ditulis sebagai teks kecil inline di baris judul, bukan blok terpisah. Aksi sekunder tidak diberi tombol permanen, melainkan diletakkan di context menu klik kanan atau di ikon pada ujung baris. Penjelasan panjang diganti ikon informasi yang menampilkan tooltip saat diarahkan atau difokuskan.

Aksi yang sering dipakai tetap memerlukan ikon yang terlihat, karena menu klik kanan sulit ditemukan oleh orang yang belum pernah mencobanya. Ikon juga harus dapat dijangkau dengan keyboard dan memiliki label aksesibel.

### Akibat jika dilanggar

Tabel hanya menampilkan beberapa row sebelum layar habis, sehingga scroll menjadi kebiasaan dan perbandingan antar-row sulit dilakukan. Ada pula risiko inkonsistensi: dua tempat yang menampilkan besaran yang sama harus dihitung dari sumber yang sama. Jika kartu dan chip diambil dari query atau cache yang berbeda, angkanya dapat berselisih dan pembaca tidak tahu mana yang benar. Satu angka di satu tempat menghilangkan masalah itu sekaligus menghemat ruang.

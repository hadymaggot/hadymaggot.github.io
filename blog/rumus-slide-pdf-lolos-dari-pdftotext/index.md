# Rumus di Slide PDF Lolos dari pdftotext

- URL: https://hadymaggot.github.io/blog/rumus-slide-pdf-lolos-dari-pdftotext/
- Tanggal: 2026-12-07
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Tooling, Data, Troubleshooting

> pdftotext hanya membaca lapisan teks. Rumus berupa image di slide PDF terlewat, jadi periksa image sebelum menyimpulkan dokumen tidak membahas sesuatu.

### Gejala: dokumen tampak tidak membahas sesuatu

Dek presentasi yang diekspor ke PDF sering diperlakukan seperti dokumen teks biasa. pdftotext dijalankan, lalu kata kunci dicari dengan grep. Jika kata kunci tidak muncul, kesimpulannya terasa wajar: dokumen itu tidak membahas topik tersebut. Kesimpulan ini rapuh. Pada slide, rumus, tabel, dan diagram sering ditempel sebagai image, misalnya screenshot dari equation editor atau spreadsheet. pdftotext hanya membaca lapisan teks, sehingga isi image hilang tanpa peringatan apa pun.

Kerusakan yang ditimbulkannya tidak langsung terlihat. Teks keterangan di slide tetap terbaca, tetapi rumus yang menjadi inti slide hilang. Analisis lalu mengisi kekosongan itu dengan sumber lain, misalnya pedoman versi lama, padahal slide memuat definisi yang berbeda. Contohnya, slide menetapkan bahwa sebuah besaran dihitung dari nilai bruto, sedangkan pedoman lama memakai nilai neto.

### Diagnosis: cari halaman yang miskin teks tetapi kaya image

pdfimages dari poppler-utils dapat mendaftar image per halaman tanpa mengekstraknya. Halaman yang memuat image berukuran besar patut dicurigai menyimpan konten penting di luar lapisan teks.
pdfimages -list <deck>.pdfpage   num  type   width height color comp bpc  enc interp  object ID x-ppi y-ppi size ratio
  15     0 image    1650   420  rgb     3   8  image  no        57  0   220   220 48.2K 2.3%
Hitungan kata per halaman memberi sinyal pelengkap. Slide yang hanya berisi judul dan dua baris teks, tetapi memuat image lebar, hampir pasti menyimpan isinya di dalam image.
pages=$(pdfinfo <deck>.pdf | awk '/^Pages:/ {print $2}')
for p in $(seq 1 "$pages"); do
  words=$(pdftotext -f "$p" -l "$p" -layout <deck>.pdf - | wc -w)
  echo "page $p: $words words"
done
### Perbaikan: baca slide sebagai gambar

Untuk halaman yang dicurigai, ekstrak image aslinya atau render seluruh halaman menjadi PNG. Render halaman lebih aman karena posisi rumus terhadap teks keterangan di sekitarnya tetap terjaga, dan keterangan itu sering menentukan cara rumus dibaca.
pdftoppm -r 200 -png -f 15 -l 15 <deck>.pdf slide
pdfimages -png -f 15 -l 15 <deck>.pdf img
tesseract slide-15.png -
Tesseract berguna jika hasilnya perlu dapat dicari. Untuk rumus matematis, OCR biasa sering salah membaca pecahan, subscript, dan operator, sehingga hasil render tetap harus diperiksa secara visual sebelum rumus dipakai dalam perhitungan.

### Aturan untuk pernyataan negatif

Pernyataan seperti "dokumen ini tidak membahas X" hanya sah setelah lapisan teks dan lapisan image sama-sama diperiksa. Pencarian teks yang kosong hanya membuktikan bahwa kata kunci tidak ada di lapisan teks. Jika aturan ini dilanggar, keputusan diambil dari sumber yang salah dengan keyakinan penuh. Rumus versi lama dipakai untuk perhitungan baru, dan selisihnya baru tampak ketika angka hasil dibandingkan dengan pihak yang membaca slide secara langsung. Pada tahap itu, koreksinya sudah menjalar ke laporan dan data turunan.

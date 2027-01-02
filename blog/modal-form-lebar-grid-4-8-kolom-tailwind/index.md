# Modal Form Lebar dengan Grid 4–8 Kolom di Tailwind

- URL: https://hadymaggot.github.io/blog/modal-form-lebar-grid-4-8-kolom-tailwind/
- Tanggal: 2027-01-02
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Frontend, Vue, Web Development

> Modal form sempit yang memanjang ke bawah terlihat tidak profesional. Grid 4–8 kolom dengan lebar isian baku membuat form rapi di semua layar.

### Gejala: modal sempit yang memanjang

Modal form dengan lebar bawaan sekitar 28rem menumpuk semua isian dalam satu kolom. Form dengan sepuluh isian akhirnya harus di-scroll, padahal layar desktop masih menyisakan ruang kosong di kiri dan kanan. Label yang diletakkan di kiri isian memperburuk keadaan karena separuh lebar modal habis untuk teks label. Tampilan seperti ini terkesan seperti prototipe, bukan aplikasi produksi.

### Penyebab: tidak ada aturan lebar bersama

Masalah ini jarang hanya terjadi pada satu modal. Setiap modal ditulis dengan kelas Tailwind sendiri, sehingga lebar modal, jumlah kolom, dan posisi label berbeda antarhalaman. Diagnosisnya sederhana. Buka beberapa modal form secara bergantian, lalu bandingkan kelas pada container modal dan pembungkus isiannya. Jika setiap modal memakai kombinasi kelas yang berbeda, berarti aplikasi belum memiliki component form bersama.

### Perbaikan: satu component grid 4–8 kolom

Buat satu component pembungkus form yang menetapkan grid satu kolom di ponsel, empat kolom mulai breakpoint sm, dan delapan kolom mulai lg. Modal yang memakainya dibuka dengan lebar max-w-4xl. Setiap isian cukup memilih salah satu lebar baku, tanpa menulis kelas sendiri.
export const fieldSpan = {
  full:    'sm:col-span-4 lg:col-span-8',
  half:    'sm:col-span-2 lg:col-span-4',
  quarter: 'sm:col-span-2 lg:col-span-2',
  eighth:  'sm:col-span-1 lg:col-span-1',
};<div class="grid grid-cols-1 gap-4 sm:grid-cols-4 lg:grid-cols-8">
  <label class="flex flex-col gap-1 sm:col-span-2 lg:col-span-4">
    <span><label-text></span>
    <input type="text" />
  </label>
</div>
Label selalu diletakkan di atas isian agar lebar kolom sepenuhnya dipakai oleh input. Lebar penuh dipakai untuk teks panjang dan textarea, setengah untuk nama atau alamat email, seperempat untuk tanggal dan pilihan pendek, sedangkan seperdelapan hanya untuk angka pendek seperti jumlah atau kode.

Modal konfirmasi dan modal info yang berisi nol atau satu isian, termasuk konfirmasi hapus, tetap memakai lebar md. Pesan singkat di dalam modal 4xl justru tampak kosong, dan tombol aksinya menjadi jauh dari teks yang dikonfirmasi.

### Akibat jika aturan dilanggar

Label panjang di kolom seperdelapan akan terpotong atau terlipat menjadi beberapa baris, sehingga tinggi baris grid tidak rata. Modal form baru yang ditulis tanpa component bersama akan memunculkan kembali ketidakseragaman yang sama. Karena grid berubah di dua breakpoint, setiap modal perlu diperiksa pada lebar sekitar 400px, 1366px, dan 2560px. Di ponsel semua isian harus kembali menjadi satu kolom, dan di layar lebar modal tidak boleh melebar melewati batas max-w-4xl.

# Slot Flex shrink-0 yang Menggencet Judul Halaman

- URL: https://hadymaggot.github.io/blog/slot-flex-shrink-0-menggencet-judul-halaman/
- Tanggal: 2026-12-15
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Frontend, Vue, Testing, Troubleshooting

> Blok lebar di slot flex shrink-0 memampatkan judul halaman menjadi satu kata per baris. Pisahkan slot kontrol dan slot blok lebar, lalu uji limpahan.

Komponen halaman daftar umumnya memakai baris judul berbasis flexbox. Judul dan deskripsi berada di kiri, sedangkan kontrol seperti Select atau Button berada di kanan. Pola ini mudah rusak ketika slot kanan diisi konten yang lebih besar daripada ukuran yang dirancang untuknya.

### Gejala yang Menyesatkan

Judul halaman terpecah menjadi satu kata per baris dan seluruh halaman memiliki scrollbar horizontal. Console tidak menampilkan error, sehingga gejala ini mudah dikira masalah CSS global atau regresi pada stylesheet bersama. Akar masalahnya justru lokal. Slot kanan berisi banner keterangan atau kartu panel filtering selebar halaman, padahal slot itu hanya dirancang untuk kontrol setinggi satu baris.

### Mengapa Wadah shrink-0 Melimpah

Wadah slot kanan diberi kelas `shrink-0` agar tombol aksi tidak ikut mengecil. Blok kiri diberi `min-w-0` agar teks panjang dapat membungkus. Kombinasi ini benar untuk kontrol kecil. Ketika slot kanan berisi blok lebar, flexbox tidak dapat mengecilkan wadahnya, sehingga seluruh kekurangan ruang diambil dari blok kiri. Judul dimampatkan sampai lebarnya hanya cukup untuk satu kata. Jika blok kanan lebih lebar daripada viewport, wadahnya melimpah keluar layar.

Deskripsi yang terlalu panjang menimbulkan masalah serupa dari arah sebaliknya. Blok kiri melebar dan mendorong tombol aksi turun baris. Karena itu, deskripsi pada baris judul sebaiknya berupa satu kalimat pendek.

### Pisahkan Slot Kontrol dan Slot Blok Lebar

Perbaikannya adalah menyediakan tempat tersendiri untuk blok lebar. Slot kanan tetap khusus untuk kontrol, sedangkan slot baru dirender selebar halaman di antara baris judul dan tabel. Baris judul juga diberi `flex-wrap` sebagai jaring pengaman, sehingga kontrol yang tidak muat akan turun ke baris berikutnya alih-alih menggencet judul.
-<div class="flex items-start justify-between gap-4">
+<div class="flex items-start justify-between gap-4 sm:flex-wrap">
   <div class="min-w-0">
     <h1>{{ title }}</h1>
     <p>{{ description }}</p>
   </div>
   <div class="shrink-0">
     <slot name="filters" />
   </div>
 </div>
+<slot name="notice" />
 <DataTable :rows="rows" />
Kontrak setiap slot perlu ditulis dalam dokumentasi komponen. Template yang mengisi slot dengan konten yang salah tetap dirender tanpa peringatan apa pun.

### Test Regresi yang Mengukur Hal yang Tepat

Test end-to-end dengan Playwright dapat memeriksa semua halaman yang memakai komponen ini. Yang diperiksa adalah limpahan horizontal dan judul yang patah menjadi banyak baris, bukan lebar judul. Judul pendek memang sempit, sehingga assertion berbasis lebar hanya akan menghasilkan false positive.
test('page header has no overflow or broken title', async ({ page }) => {
  await page.setViewportSize({ width: 1366, height: 800 });
  await page.goto('/<page>');
  const overflow = await page.evaluate(() =>
    document.documentElement.scrollWidth > document.documentElement.clientWidth
  );
  expect(overflow).toBe(false);
  const lines = await page.locator('h1').evaluate((el) => {
    const lineHeight = parseFloat(getComputedStyle(el).lineHeight);
    return Math.round(el.getBoundingClientRect().height / lineHeight);
  });
  expect(lines).toBeLessThanOrEqual(2);
});
Tanpa pemisahan slot dan test ini, setiap halaman baru yang menaruh banner di tempat kontrol akan rusak tanpa terdeteksi. Kerusakan itu baru terlihat ketika halaman tersebut dibuka pada layar sempit.

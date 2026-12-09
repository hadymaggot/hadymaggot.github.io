# Laravel preventStrayRequests: Test Tanpa Panggilan Keluar

- URL: https://hadymaggot.github.io/blog/laravel-preventstrayrequests-test-tanpa-panggilan-keluar/
- Tanggal: 2026-12-09
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Laravel, Testing, Troubleshooting

> Test Laravel yang memanggil HTTP sungguhan bisa mengubah data bersama. preventStrayRequests menutup jalur itu, tetapi AWS SDK perlu Storage::fake.

Sebuah test feature di Laravel dapat lulus di satu mesin dan gagal di mesin lain tanpa satu baris kode pun berubah. Pola yang umum adalah test hijau di CI tetapi merah di lokal, dan perbedaannya hanya terletak pada apakah service lain sedang berjalan dan dapat dijangkau. Gejala ini menandakan bahwa kode yang diuji mengirim request HTTP sungguhan keluar dari proses test.

### Penyebab

Secara default Laravel tidak memblokir panggilan HTTP dari test. Selama test tidak memasang `Http::fake()`, setiap pemanggilan Http client berangkat ke endpoint asli. Jika service tujuan hidup, request diproses dan dapat mengubah data di environment bersama, misalnya sebuah flag pada service identitas yang juga dipakai sesi pengembangan lain. Jika service tujuan mati, hasil test bergantung pada cara kode menangani kegagalan.

Masalah ini menjadi tidak terlihat ketika client sengaja menelan seluruh exception demi ketahanan di produksi. Request yang gagal tidak meninggalkan jejak, request yang berhasil mengubah data tanpa ada yang memeriksa, dan status test ditentukan oleh kondisi jaringan, bukan oleh kebenaran logika.

### Diagnosis dan Perbaikan

Cara tercepat untuk menemukan semua panggilan keluar adalah memasang penjaga di base TestCase sehingga setiap request tanpa fake langsung melempar exception.
abstract class TestCase extends BaseTestCase
{
    protected function setUp(): void
    {
        parent::setUp();
        Http::preventStrayRequests();
    }
}
Test yang memang menguji integrasi dengan service lain wajib memasang fake sendiri:
Http::fake([
    '<service-host>/*' => Http::response(['ok' => true], 200),
]);
Request yang lolos tanpa fake menghasilkan error berikut, sehingga sumbernya langsung terlihat di stack trace:
Illuminate\Http\Client\StrayRequestException: Attempted request to [<url>] without a matching fake.
Hasil suite setelah penjaga dipasang sekaligus menjadi bukti. Jika seluruh test tetap lulus tanpa perbaikan apa pun, berarti tidak ada test yang benar-benar bergantung pada panggilan keluar dan request tersebut hanya efek samping. Inventarisasi titik yang mengakses jaringan juga perlu mencakup job pengiriman webhook dan command terjadwal yang melakukan download data eksternal, karena keduanya mudah terlewat.

### Jalur yang Tidak Tertangkap

Fungsi `preventStrayRequests()` hanya mengawasi Http facade milik Laravel. Disk S3 pada Storage berjalan melalui AWS SDK yang memiliki HTTP handler sendiri, sehingga upload ke S3 atau storage kompatibel seperti MinIO tetap berangkat tanpa peringatan. Untuk jalur ini, fake harus dipasang pada disk:
Storage::fake('s3');
Hal yang sama berlaku untuk client lain yang tidak memakai Http facade, seperti SDK pihak ketiga, koneksi SMTP, atau socket langsung. Masing-masing memerlukan fake atau mock tersendiri.

### Akibat Jika Dibiarkan

Suite test yang menyentuh service sungguhan menghasilkan status yang mencerminkan keadaan lingkungan, bukan kesehatan kode. Kegagalan di lokal dianggap flaky dan diabaikan, sementara test di CI lulus karena service tidak terjangkau dan exception ditelan. Data di environment bersama berubah diam-diam, dan penyebabnya sulit dilacak karena tidak ada log yang menghubungkan perubahan itu dengan eksekusi test.

# Scope Multi-Tenant: Pakai Tenant ID, Bukan Tabel Pivot

- URL: https://hadymaggot.github.io/blog/scope-multi-tenant-tenant-id-bukan-pivot/
- Tanggal: 2026-12-21
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Security, Architecture, Troubleshooting

> Scope data per role memakai tenant ID dari gateway, bukan tabel pivot. Pivot kosong membuat semua akun melihat nol data, dan tenant kosong harus fail closed.

Sebuah akun operator membuka halaman laporan dan melihat angka nol di semua tahun. Akun setara di sistem referensi menampilkan data lengkap. Tidak ada error di log, response berstatus 200, dan array data kosong.

### Penyebab: scope mengikuti pivot

Pada sistem referensi, satu akun operator terikat pada satu perusahaan, sehingga semua unit milik perusahaan itu terlihat. Implementasi baru membatasi data lewat tabel pivot assignment per unit. Aturan itu lebih ketat daripada aturan bisnis aslinya. Tabel pivot juga belum pernah diisi, sehingga join menghasilkan nol baris untuk setiap akun operator. Filtering yang terlalu ketat tidak menimbulkan error. Hasilnya hanya halaman kosong yang tampak wajar.

### Diagnosis

Bandingkan halaman yang sama pada kedua sistem dengan akun yang setara. Selisih antara nol dan nilai nyata mengarah ke filtering, bukan ke perhitungan. Setelah itu bandingkan jumlah baris pivot dengan jumlah unit milik tenant yang sama.
SELECT COUNT(*) FROM user_unit;
SELECT COUNT(*) FROM unit WHERE company_id = '<company>';
Hasil 0 pada query pertama dan angka positif pada query kedua memastikan bahwa pivot kosong yang memblokir data.

### Perbaikan: tenant ID sebagai scope utama

Scope utama memakai identitas tenant yang diteruskan gateway lewat header, bukan relasi per unit. Jika identitas itu tidak ada, query mengembalikan hasil kosong. Fallback ke semua data akan membocorkan data lintas tenant.
public function scopeForAuth($query, array $ctx)
{
    if ($ctx['role'] !== 'operator') {
        return $query;
    }
    if (empty($ctx['companyId'])) {
        return $query->whereRaw('1 = 0');
    }
    return $query->where('company_id', $ctx['companyId']);
}
Pivot per unit tetap boleh ada sebagai pembatas tambahan di atas scope tenant, misalnya untuk ACL per unit di masa depan. Ia tidak boleh menjadi syarat utama.

### Audit semua titik query

Bug seperti ini jarang hanya ada di satu tempat. Cari semua pemakaian pivot, lalu bedakan pembacaan sebagai scope dari penulisan assignment.
grep -rn "user_unit" app/
Titik yang perlu diperiksa mencakup endpoint index, show beserta otorisasinya, dashboard, serta modul transaksi yang melibatkan unit asal dan unit tujuan. Jika satu titik terlewat, daftar menampilkan data yang ditolak oleh halaman detail, atau sebaliknya. Verifikasi dengan smoke test per endpoint yang membandingkan jumlah baris dengan sistem referensi. Nilai nol pada modul tertentu hanya valid jika data memang tidak ada di sistem referensi.

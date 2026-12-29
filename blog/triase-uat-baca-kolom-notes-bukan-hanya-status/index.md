# Triase UAT: Baca Kolom Notes, Bukan Hanya Status

- URL: https://hadymaggot.github.io/blog/triase-uat-baca-kolom-notes-bukan-hanya-status/
- Tanggal: 2026-12-29
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Testing, Workflow, Engineering

> Baris UAT berstatus OK yang berisi catatan sering menyembunyikan bug nyata. Saring berdasarkan kolom Notes yang terisi, bukan hanya status NOK.

### Laporan Tuntas yang Ternyata Belum Tuntas

Dokumen UAT umumnya berbentuk spreadsheet dengan kolom skenario, Status (OK atau NOK), dan Notes. Pada putaran uji berikutnya sering ditambahkan kolom Notes kedua dan ketiga. Cara tercepat untuk menindaklanjutinya adalah memfilter baris berstatus NOK, memperbaiki semuanya, lalu melaporkan jumlah temuan. Cara ini rentan. Penguji dapat kembali membawa cacat yang belum tersentuh, padahal semua baris NOK sudah ditutup.

### Baris OK yang Membawa Catatan

Penguji menandai OK ketika alur utama berjalan, tetapi tetap menulis catatan jika ada perilaku yang janggal. Contohnya catatan seperti “jika sudah login, selesai mendaftar langsung masuk ke akun sebelumnya” atau “tidak menampilkan pesan Too Many Attempts”. Skenario pendaftaran dianggap lulus karena form tersimpan, dan skenario rate limit dianggap lulus karena request memang ditolak. Keduanya tetap cacat. Yang pertama terjadi karena session lama tidak diputus saat pendaftaran, dan yang kedua karena response error tidak diteruskan ke interface.

Catatan pada baris OK justru sering menunjuk bug yang lebih dalam daripada NOK yang kentara. Penanganan session dan middleware throttle biasanya berada di lapisan bersama, sehingga satu catatan pada satu skenario dapat mewakili cacat yang juga muncul di endpoint lain.

### Menyaring Berdasarkan Isi Notes

Aturan triasenya sederhana. Ambil setiap baris yang memiliki isi di salah satu kolom Notes, apa pun statusnya, lalu gabungkan dengan baris NOK. Filter ini dijalankan sebelum daftar pekerjaan disusun agar tidak ada baris yang lolos hanya karena statusnya OK.
import pandas as pd

df = pd.read_excel("<uat-file>.xlsx")
note_cols = [c for c in df.columns if c.lower().startswith("notes")]

has_note = df[note_cols].fillna("").apply(
    lambda col: col.astype(str).str.strip() != ""
).any(axis=1)

to_review = df[(df["Status"] == "NOK") | has_note]
print(to_review[["ID", "Status", *note_cols]])
Setiap baris hasil filter wajib mendapat tanggapan di kolom tindak lanjut tim pengembang. Jika sebuah catatan diputuskan tidak memerlukan perubahan, misalnya karena perilakunya memang sesuai spesifikasi, keputusan itu ditulis beserta alasannya. Kolom tindak lanjut yang kosong tidak dapat dibedakan dari catatan yang terlewat. Jika catatan menunjuk perilaku lapisan bersama, perbaikannya diuji di semua endpoint yang memakai komponen tersebut, bukan hanya di skenario asal.

### Akibat Jika Hanya Status yang Dibaca

Jumlah temuan yang dilaporkan menjadi lebih kecil daripada kenyataan, dan selisihnya baru terungkap ketika penguji menegur. Pada satu putaran, empat baris NOK ditambah tiga catatan di baris OK berarti hampir separuh cacat tidak tercakup oleh filter status. Kepercayaan terhadap laporan tindak lanjut menurun, jumlah putaran UAT bertambah, dan bug di lapisan bersama tetap terbawa ke produksi karena skenario yang memicunya tercatat lulus.

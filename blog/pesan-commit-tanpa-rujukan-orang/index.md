# Pesan Commit: Catat Perubahan, Bukan Siapa yang Diikuti

- URL: https://hadymaggot.github.io/blog/pesan-commit-tanpa-rujukan-orang/
- Tanggal: 2026-12-08
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Workflow, Engineering, Tooling

> Pesan commit sebaiknya mencatat apa yang berubah, bukan siapa yang diikuti. Rujukan orang cepat basi dan tersimpan permanen di riwayat git.

Pesan commit sering membawa jejak keputusan sosial, seperti "menyesuaikan dengan versi milik X", "mengikuti keputusan Y", atau "mengembalikan ke pemilik kodenya". Saat ditulis, kalimat seperti itu terasa informatif karena konteks diskusinya masih segar. Beberapa bulan kemudian konteks itu sudah hilang, sedangkan riwayat git tetap menyimpannya.

### Mengapa rujukan orang tidak layak masuk riwayat

Riwayat git adalah catatan permanen tentang perubahan kode. Orang yang membaca `git log` atau `git blame` ingin tahu apa yang berubah dan apa alasan teknisnya. Nama orang tidak menjawab keduanya. Rujukan kepemilikan juga cepat basi: anggota tim berganti, modul berpindah tangan, dan kalimat "mengikuti X" tidak lagi menjelaskan apa pun. Pada repository publik, atau repository yang kelak dibuka, nama tersebut juga membocorkan struktur organisasi dan dinamika tim yang tidak relevan bagi orang luar. Riwayat yang sudah di-push sulit diperbaiki tanpa force push, padahal force push mengganggu semua clone yang ada.

### Mendeteksi pola yang sudah terlanjur masuk

Pesan bermasalah dapat ditemukan dengan pencarian sederhana pada riwayat. Pola di bawah ini perlu disesuaikan dengan bahasa yang dipakai tim.
git log --oneline -i -E --grep='mengikuti |milik |pemilik kode|sesuai arahan'
Commit yang belum di-push dapat diperbaiki dengan `git commit --amend` atau interactive rebase. Untuk commit yang sudah berada di branch bersama, menulis ulang riwayat hanya demi pesan commit jarang sebanding dengan risikonya, jadi pencegahan pada commit berikutnya lebih tepat.

### Mencegah lewat commit-msg hook

Hook `commit-msg` berjalan sebelum commit tercipta dan dapat menolak pesan yang memuat pola tertentu.
#!/usr/bin/env bash
# commit-msg hook: reject messages that reference people or ownership
msg_file="$1"
if grep -qiE 'mengikuti (punya|milik|versi|arahan) |milik [a-z]+|pemilik kode|sesuai arahan' "$msg_file"; then
  echo "ERROR: commit message references a person or ownership; describe the change instead" >&2
  exit 1
fi
Hook di `.git/hooks` tidak ikut ter-commit. Agar berlaku bagi seluruh tim, simpan hook di direktori yang ikut di-version, lalu aktifkan dengan `git config core.hooksPath <dir>`. Pola yang terlalu longgar akan menolak pesan yang sah, jadi daftar pola sebaiknya dimulai sempit dan diperluas sesuai temuan.

### Yang ditulis sebagai gantinya

Subjek commit cukup menyebut perubahan dalam satu kalimat, misalnya `fix(export): pakai format tanggal ISO pada kolom periode`. Keputusan yang berbasis kepemilikan, misalnya memilih implementasi salah satu pihak saat konflik atau tidak menyentuh modul tim lain, dilaporkan lewat kanal diskusi tim dan tidak masuk ke pesan commit maupun komentar kode. Jika ada alasan teknis di balik keputusan itu, alasan teknis itulah yang ditulis di body, misalnya bahwa format tertentu dipertahankan karena konsumen downstream sudah bergantung padanya. Kalimat seperti itu tetap benar walaupun semua orang yang terlibat sudah pindah tim.

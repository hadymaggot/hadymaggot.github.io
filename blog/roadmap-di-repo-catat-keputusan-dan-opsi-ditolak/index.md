# Roadmap di Repo: Catat Keputusan dan Opsi yang Ditolak

- URL: https://hadymaggot.github.io/blog/roadmap-di-repo-catat-keputusan-dan-opsi-ditolak/
- Tanggal: 2026-12-25
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Engineering, Workflow

> Roadmap di repo perlu memuat keputusan arsitektur beserta opsi yang ditolak, dan diperbarui pada commit yang sama dengan perubahan kodenya.

### Gejala: status basi dan diskusi yang berulang

Dokumen roadmap di dalam repo sering hanya menjadi daftar sisa pekerjaan. Cara pakai seperti ini memunculkan dua gejala sekaligus. Yang pertama, status di roadmap tertinggal dari kode. Fitur yang sudah selesai, misalnya RBAC, masih tercatat belum ada. Yang kedua, persoalan arsitektur yang sama muncul lagi di sesi kerja yang berbeda, misalnya alasan tidak memakai headless CMS yang menghasilkan API secara otomatis. Persoalan itu sebenarnya sudah pernah diputuskan, tetapi jawabannya hanya ada di percakapan dan tidak pernah ditulis di repo.

### Penyebab: keputusan tersimpan di luar repo

Pekerjaan yang dilanjutkan di sesi lain atau oleh orang lain hanya mewarisi isi repo. Chat, catatan rapat, dan ingatan tidak ikut ter-clone. Jika roadmap hanya berisi pekerjaan, keputusan untuk menolak sebuah opsi tidak meninggalkan jejak, sehingga setiap orang yang melanjutkan harus menimbang ulang opsi yang sama dari awal. Status menjadi basi karena pembaruan dokumen diperlakukan sebagai pekerjaan terpisah. Pembaruan itu ditunda ke commit berikutnya, lalu terlupakan.

### Perbaikan: roadmap sebagai decision log

Aturannya: setiap kali pekerjaan selesai atau keputusan arsitektur diambil, roadmap diperbarui pada commit yang sama. Roadmap memuat status pekerjaan, pilihan stack yang dipakai, serta opsi yang ditolak beserta alasannya. Bagian opsi yang ditolak itulah yang mencegah diskusi berulang. Format entrinya cukup ringkas:
Keputusan   : <pilihan yang diambil>
Opsi ditolak: headless CMS auto-generate
Alasan      : <satu sampai dua kalimat>
Konsekuensi : <batasan yang diterima>
Dokumen turunan diperlakukan dengan cara yang sama. Misalnya roadmap disepakati selalu bernomor terakhir di folder docs. Jika ada dokumen baru yang disisipkan, roadmap di-rename agar tetap di urutan akhir, lalu tabel isi di README dan semua link ke nama lama ikut diperbaiki. Angka yang bergantung pada kode, seperti jumlah test per suite, diperbarui dari hasil eksekusi test yang sebenarnya, bukan dari perkiraan.

Disiplin ini dapat dibantu oleh pemeriksaan ringan di CI. Pemeriksaan tersebut memberi peringatan jika kode berubah tetapi roadmap tidak ikut berubah:
#!/usr/bin/env bash
changed=$(git diff --name-only origin/main...HEAD)
if echo "$changed" | grep -qE '^(src|app)/' \
  && ! echo "$changed" | grep -q 'roadmap'; then
  echo "WARNING: code changed without a roadmap update"
fi
### Akibat jika aturan dilanggar

Roadmap yang tidak sinkron lebih berbahaya daripada roadmap yang tidak ada, karena pembaca mempercayai isinya. Fitur yang sudah selesai bisa dikerjakan ulang. Opsi yang sudah ditolak bisa diadopsi tanpa ada yang tahu alasan penolakannya. Link di README bisa menunjuk ke file yang sudah berganti nama. Dengan begitu, setiap sesi baru dimulai dengan menimbang ulang keputusan yang sebenarnya sudah final.

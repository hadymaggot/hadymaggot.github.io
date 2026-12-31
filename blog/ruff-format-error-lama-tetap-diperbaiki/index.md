# Ruff Format di CI: Error Lama Tetap Harus Diperbaiki

- URL: https://hadymaggot.github.io/blog/ruff-format-error-lama-tetap-diperbaiki/
- Tanggal: 2026-12-31
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Python, CI/CD, Testing, Tooling

> Error lama, test flaky, dan keluhan ruff format yang tidak dicek CI tetap harus diperbaiki, lalu dikunci dengan pemeriksaan di pipeline CI.

Repository yang sudah berumur sering menyimpan error lama yang dianggap biasa. Contohnya lint yang merah sejak lama, test flaky yang lolos setelah dijalankan ulang, atau keluhan formatter yang tidak pernah diperiksa CI. Label "sudah ada sebelumnya" terdengar wajar, tetapi label itu tidak mengubah fakta bahwa codebase sedang dalam keadaan rusak.

### Mengapa error lama terus menumpuk

Penyebabnya hampir selalu sama: tidak ada pemeriksaan otomatis yang menolak pelanggaran. Ruff dipakai untuk lint di CI, sedangkan `ruff format` hanya dijalankan sesekali di mesin developer. Commit yang belum diformat lolos tanpa hambatan, sehingga dalam beberapa bulan lebih dari separuh file backend sudah menyimpang dari format yang disepakati. Test flaky menumpuk dengan pola serupa. Kegagalan intermiten dianggap gangguan, padahal akarnya sering berupa state bersama, misalnya cache yang dipakai lintas test tanpa dibersihkan.

### Mengukur besarnya penyimpangan

Langkah pertama adalah mengukur, bukan menebak. Mode check pada Ruff tidak mengubah file apa pun dan cukup untuk menghitung jumlah file yang menyimpang:
ruff format --check . | grep -c "Would reformat"
ruff check . --statistics
Test yang dicurigai flaky dijalankan berulang kali dengan urutan acak. Plugin pytest-repeat menyediakan opsi pengulangan, sedangkan pytest-randomly mengacak urutan test secara otomatis setelah dipasang. Kegagalan yang hanya muncul pada urutan tertentu menunjukkan adanya state yang bocor antar-test.
pytest tests/test_<module>.py --count=20
### Memperbaiki tanpa mengaburkan diff

Jika seluruh repository diformat di tengah pekerjaan fitur, perubahan inti akan tenggelam di antara ratusan baris yang hanya berganti spasi. Karena itu file yang memang disentuh diformat di branch kerja, sedangkan file lainnya diformat dalam commit terpisah di branch tersendiri yang hanya berisi perubahan format. Setelah itu tambahkan langkah pemeriksaan di CI agar penyimpangan tidak muncul kembali:
- name: Ruff format
  run: ruff format --check .
Hash commit format massal dapat dicatat di `.git-blame-ignore-revs` agar `git blame` tetap menunjuk ke perubahan logika yang sebenarnya.

### Akibat jika dibiarkan

Error yang dibiarkan menurunkan nilai sinyal CI. Saat status merah dianggap normal, error baru tersembunyi di antara error lama, dan reviewer berhenti membaca output lint. Test flaky yang terus dijalankan ulang membiasakan tim untuk mengabaikan kegagalan, termasuk kegagalan yang benar-benar menandakan bug. Format yang menyimpang membuat perubahan kecil menghasilkan diff besar begitu seseorang menjalankan formatter dari editornya. Error yang ditemukan saat bekerja, siapa pun pembuatnya, diperbaiki saat itu juga atau dipindahkan ke branch terpisah dengan laporan yang jelas.

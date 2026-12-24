# Uji Keamanan Destruktif: Wajib Ada Rollback

- URL: https://hadymaggot.github.io/blog/uji-keamanan-destruktif-wajib-rollback/
- Tanggal: 2026-12-24
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Security, Testing, DevSecOps, Operations

> Uji keamanan yang menulis data boleh dijalankan jika setiap aksi punya rollback; serangan tanpa reverse aman cukup dideteksi secara pasif.

Uji keamanan yang hanya membaca mudah dijalankan, tetapi banyak kelemahan baru terlihat saat uji menulis data: upload file, mass assignment, atau perubahan konfigurasi. Target uji sering berupa lingkungan dev yang dipakai bersama. Data uji yang tertinggal mengganggu tim lain dan mengotori hasil uji berikutnya.

### Setiap aksi yang mengubah state punya reverse

Check destruktif boleh dijalankan selama tiap aksi yang mengubah state menyertakan cara membalikkannya. Runner yang menulis ke target membersihkan sendiri setelahnya. Laporan dan log mencatat apa yang dibuat beserta langkah manual untuk membalikkannya, untuk kasus ketika rollback otomatis gagal.

Pada uji upload, polanya adalah blok cleanup yang menghapus file uji yang terlanjur diterima server. Pada uji mass assignment, runner membaca nilai awal field sebelum menyuntikkan nilai baru, lalu mengembalikannya setelah respons diperiksa. Alternatifnya adalah objek buangan yang dibuat khusus untuk uji dan dihapus sesudahnya, sehingga data asli tidak pernah disentuh.

### Cleanup harus berjalan walau uji gagal

Rollback yang hanya berjalan di jalur sukses tidak cukup. Uji yang berhenti di tengah akibat timeout atau error tetap meninggalkan perubahan. Catat setiap perubahan sebelum dikirim, lalu kembalikan di blok finally.

changes = []
original = read_field(obj, 'role')
try:
    changes.append(('field', obj, original))
    inject(obj, {'role': 'admin'})
    result = check_privilege(obj)
finally:
    for kind, target, value in reversed(changes):
        try:
            restore(target, value)
        except Exception as exc:
            log_manual_rollback(kind, target, value, exc)

Kegagalan restore tidak boleh ditelan diam-diam. Entri log berisi target dan nilai asli, sehingga operator dapat memulihkannya secara manual.

### Serangan yang tidak punya reverse aman

Sebagian serangan tidak dapat dibalikkan. Remote code execution, denial of service, dan memory corruption, misalnya pada kerentanan implementasi HTTP/2 di web server, dapat menjatuhkan layanan atau merusak state proses tanpa jalan kembali. Untuk kelas ini, payload eksploit tidak dikirim. Deteksi dilakukan secara pasif lewat versi software, banner, dan dukungan HTTP/2 pada target, lalu hasilnya dicocokkan dengan advisory yang berlaku.

Jika aturan ini dilanggar, akibatnya langsung terasa di lingkungan bersama: layanan mati di tengah pekerjaan tim lain, data uji atau nilai field yang berubah menetap sebagai kerusakan, dan laporan yang tidak dapat dipercaya karena kondisi awal target sudah bergeser.

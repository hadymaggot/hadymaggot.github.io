# Ekstraksi Image PDF: Teks Putih di Latar Transparan

- URL: https://hadymaggot.github.io/blog/ekstraksi-image-pdf-teks-putih-latar-transparan/
- Tanggal: 2026-12-17
- Penulis: Sapto Hadi (Ahadizapto)
- Tag: Python, Tooling, Troubleshooting, Data

> Angka di dalam diagram slide PDF adalah image yang tidak terbaca pdftotext; teks putih pada image RGBA baru terlihat di latar gelap.

Dokumen rapat atau pedoman sering beredar sebagai PDF hasil ekspor PowerPoint. Teks di kotak slide dapat diekstrak dengan pdftotext, sehingga pencarian kata kunci tampak sudah memadai. Namun, angka ambang, kondisi percabangan, dan alur keputusan sering berada di dalam diagram yang disimpan sebagai image. Ketika pencarian tidak menemukan sebuah angka, hasil itu mudah dibaca sebagai bukti bahwa angka tersebut tidak pernah ditetapkan, padahal angka itu tertulis jelas di slide.

### Mengapa pdftotext Tidak Melihatnya

pdftotext hanya membaca lapisan teks PDF. Diagram yang ditempel sebagai image, SmartArt yang dirasterisasi saat ekspor, dan halaman hasil pindai tidak memiliki lapisan teks sama sekali. Output kosong dari alat yang memang tidak mampu melihat isi image bukan bukti bahwa datanya tidak ada. Kesalahan ini paling mahal jika hasilnya dipakai untuk mencabut catatan atau aturan lama yang sebenarnya benar.

### Mengekstrak Image dengan pypdf

Langkah pertama adalah mengeluarkan semua image yang tertanam di setiap halaman. Logo dan header biasanya berulang di tiap slide, sehingga deduplikasi berdasarkan hash isi file mengurangi jumlah image yang perlu diperiksa.
import hashlib
import sys
from pathlib import Path
from pypdf import PdfReader

reader = PdfReader(sys.argv[1])
out = Path(sys.argv[2])
out.mkdir(exist_ok=True)
seen = set()

for pno, page in enumerate(reader.pages, 1):
    for idx, img in enumerate(page.images):
        digest = hashlib.sha256(img.data).hexdigest()
        if digest in seen:
            continue  # logo or header repeated on every slide
        seen.add(digest)
        suffix = Path(img.name).suffix or '.bin'
        (out / f'p{pno}_{idx}{suffix}').write_bytes(img.data)
Image berformat JPEG 2000 (.jp2) memerlukan Pillow agar dapat dikonversi ke PNG sebelum dibaca.

### Teks Putih pada Image RGBA

Banyak image dari slide berformat RGBA dengan teks putih di atas latar transparan, karena warna latar aslinya berasal dari shape PowerPoint di belakangnya. Jika dibuka di viewer berlatar putih, image tersebut tampak kosong. Karena itu, setiap image di-composite ke dua latar, yaitu putih dan biru tua, lalu jumlah warna uniknya diperiksa. Hasil composite yang hanya berisi satu warna berarti teksnya tidak terlihat pada latar itu, sehingga versi pada latar lainlah yang dipakai.
from pathlib import Path
from PIL import Image

BACKGROUNDS = {'light': (255, 255, 255, 255), 'dark': (20, 30, 80, 255)}
src_dir = Path('<image_dir>')
out_dir = Path('<flat_dir>')
out_dir.mkdir(exist_ok=True)

def flatten(path, color):
    im = Image.open(path).convert('RGBA')
    base = Image.new('RGBA', im.size, color)
    return Image.alpha_composite(base, im).convert('RGB')

for src in sorted(src_dir.iterdir()):
    for name, color in BACKGROUNDS.items():
        flat = flatten(src, color)
        colors = flat.getcolors(maxcolors=2)
        if colors and len(colors) == 1:
            continue  # blank result, text is only visible on the other background
        flat.save(out_dir / f'{src.stem}_{name}.png')
Hasil composite kemudian dibaca secara visual atau diproses dengan OCR. PDF pedoman hasil pindai mengikuti prinsip yang sama: lapisan teksnya tidak ada, sehingga isi dokumen hanya dapat dipastikan dari image halaman.

### Akibat Jika Langkah Ini Dilewati

Keputusan dibuat berdasarkan sebagian isi dokumen. Ambang yang sudah ditetapkan dianggap tidak ada, cabang alur resmi tidak pernah diimplementasikan, dan koreksi terhadap dokumentasi justru memasukkan kesalahan baru. Pola kesalahannya selalu sama, yaitu menyimpulkan ketiadaan dari alat yang memang tidak mampu melihat sumbernya.

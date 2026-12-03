# hadymaggot.github.io

![Cloudflare Workers](https://img.shields.io/badge/Hosting-Cloudflare_Workers-F38020?style=flat&logo=cloudflare&logoColor=white)
![Python](https://img.shields.io/badge/Build-Python_3.11-3776AB?style=flat&logo=python&logoColor=white)
[![sql_geojson tests](https://img.shields.io/github/actions/workflow/status/hadymaggot/hadymaggot.github.io/sql_geojson-tests.yml?branch=main&style=flat&label=sql_geojson%20tests)](https://github.com/hadymaggot/hadymaggot.github.io/actions/workflows/sql_geojson-tests.yml)
[![Sponsor di GitHub](https://img.shields.io/badge/Sponsor_di-GitHub-ea4aaa?style=flat&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/hadymaggot)
[![Dukung di Saweria](https://img.shields.io/badge/Dukung_di-Saweria-faae2b?style=flat&logo=buymeacoffee&logoColor=black)](https://saweria.co/hadymaggot)

Situs pribadi Sapto Hadi (Ahadizapto) — profil, daftar proyek publik, dan
blog teknis seputar security, operations, dan software engineering. Dibangun
sebagai situs statis murni (HTML/CSS/JavaScript), tanpa framework front-end,
agar tetap terindeks mesin pencari dan terbaca asisten AI tanpa menjalankan
JavaScript.

**GitHub Pages** (`https://hadymaggot.github.io`) adalah situs utama dan
sumber canonical. Cloudflare Workers hanya dipakai untuk dua hal:
menjalankan pengecekan (`scripts/check_site.py`) sebagai pengganti GitHub
Actions pada setiap push, dan menyajikan salinan situs ber-header keamanan
(ditandai `noindex`, tidak bersaing di hasil pencarian). Detail lengkap ada
di [docs/cloudflare.md](docs/cloudflare.md).

## Struktur proyek

```
hadymaggot.github.io/
├── index.html, blog.html, 404.html   # halaman utama situs
├── blog/                             # artikel blog (HTML + versi Markdown untuk AI)
├── assets/                           # gambar, font, aset statis lain
├── feed.xml, llms.txt, llms-full.txt # RSS dan ringkasan situs untuk asisten AI
├── sitemap.xml, robots.txt
├── meta/                             # humans.txt, security-policy, kunci PGP, manifest
├── docs/                             # dokumentasi (cloudflare.md, seo.md)
├── scripts/                          # build_dist.py, check_site.py, check_post_safety.py, build_blog.py
├── tools/sql_geojson/                # utilitas konversi SQL ↔ GeoJSON (PostGIS), lihat README-nya sendiri
├── cloudflare/_headers               # header keamanan untuk salinan situs di Cloudflare
└── wrangler.jsonc                    # konfigurasi Cloudflare Workers (static assets)
```

## Build dan pengecekan lokal

Prasyarat: Python 3.11+.

```bash
python scripts/build_blog.py     # render ulang halaman blog dari sumber artikel
python scripts/check_site.py     # pengecekan statis: JSON/XML valid, tautan internal, robots/sitemap konsisten
python scripts/check_post_safety.py [berkas.json ...]   # pindai artikel baru sebelum dipublikasikan
python scripts/build_dist.py     # kumpulkan situs ke dist/ untuk dideploy sebagai static assets di Cloudflare
```

`check_site.py` dan `build_dist.py` adalah gerbang yang juga dijalankan
Cloudflare Workers Builds pada setiap push — lihat
[docs/cloudflare.md](docs/cloudflare.md) untuk detail integrasinya.

## SEO dan keterbacaan oleh AI

Setiap halaman dibangun agar terindeks mesin pencari dan dapat dibaca
asisten AI tanpa menjalankan JavaScript (struktur halaman, JSON-LD,
`llms.txt`/`llms-full.txt`, dsb.). Aturan lengkapnya ada di
[docs/seo.md](docs/seo.md), dijaga otomatis oleh `scripts/check_site.py`.

## Tools

[`tools/sql_geojson/`](tools/sql_geojson/README.md) — skrip konversi file
SQL (PostGIS-style INSERT yang memakai `ST_GeomFromText`/`ST_GeomFromGeoJSON`)
menjadi GeoJSON, dan sebaliknya. Punya test suite sendiri yang dijalankan
lewat workflow GitHub Actions terpisah (`sql_geojson tests`, badge di atas),
dipicu hanya saat berkas di bawah folder ini berubah.

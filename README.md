# FaBa Indonesia

Portal informasi tentang Fly Ash & Bottom Ash (FABA) di Indonesia: apa itu FABA, regulasinya, cara pemanfaatannya, dan isu yang masih diperdebatkan.

Situs ini statis (HTML + CSS, tanpa proses build) dan dideploy ke GitHub Pages oleh `.github/workflows/pages.yml` setiap kali ada push ke `main`.

## Struktur

- `index.html`: seluruh halaman
- `assets/style.css`: gaya tampilan
- `assets/favicon.svg`: ikon tab browser
- `CNAME`: domain kustom (dibuat setelah domainnya ditentukan)

## Menjalankan secara lokal

Buka `index.html` di browser, atau jalankan:

```bash
python3 -m http.server 8000
```

## Mengaktifkan GitHub Pages (sekali saja)

Settings → Pages → Build and deployment → Source: **GitHub Actions**.

## Domain kustom

1. Buat file `CNAME` berisi nama domain, misalnya `faba.example.id`.
2. Atur DNS di penyedia domain:
   - Subdomain (`www` / `faba`): record `CNAME` ke `andhika3887-jpg.github.io`
   - Domain utama: record `A` ke `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Settings → Pages: isi Custom domain, lalu centang **Enforce HTTPS** setelah sertifikatnya aktif.

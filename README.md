# FaBa Indonesia

Portal informasi tentang Fly Ash & Bottom Ash (FABA) di Indonesia: apa itu FABA, regulasinya, cara pemanfaatannya, dan isu yang masih diperdebatkan.

Situs ini statis (HTML + CSS, tanpa proses build) dan dideploy ke GitHub Pages oleh `.github/workflows/pages.yml` setiap kali ada push ke `main`.

## Struktur

- `index.html`: seluruh halaman, termasuk CSS dan JavaScript (inline)
- `assets/fonts/`: font Plus Jakarta Sans dan Inter (lisensi SIL OFL), di-host sendiri
- `assets/logo.svg`: logo (vektor, merah #E31B23 dan hitam)
- `assets/og.png`: gambar pratinjau saat link dibagikan
- `assets/favicon.svg`: ikon tab browser
- `CNAME`: domain kustom

Situs ini tidak memuat skrip, font, atau gambar dari pihak ketiga. Pertahankan begitu: jangan tempel ulang ekspor dari pembuat halaman yang menyisipkan skrip pelacak.

## Menjalankan secara lokal

Buka `index.html` di browser, atau jalankan:

```bash
python3 -m http.server 8000
```

## Mengaktifkan GitHub Pages (sekali saja)

Settings → Pages → Build and deployment → Source: **GitHub Actions**.

## Domain kustom: fabaindonesia.com

File `CNAME` berisi `fabaindonesia.com` sebagai domain utama. `www.fabaindonesia.com` otomatis dialihkan ke sana oleh GitHub.

Alur domain: **Hostinger** (registrar) → **Cloudflare** (DNS) → **GitHub Pages** (hosting).

Nameserver domain di Hostinger diarahkan ke nameserver Cloudflare. Record di Cloudflare, semuanya **DNS only (awan abu-abu)**:

| Tipe  | Nama  | Nilai                       |
|-------|-------|-----------------------------|
| A     | @     | 185.199.108.153             |
| A     | @     | 185.199.109.153             |
| A     | @     | 185.199.110.153             |
| A     | @     | 185.199.111.153             |
| AAAA  | @     | 2606:50c0:8000::153         |
| AAAA  | @     | 2606:50c0:8001::153         |
| AAAA  | @     | 2606:50c0:8002::153         |
| AAAA  | @     | 2606:50c0:8003::153         |
| CNAME | www   | andhika3887-jpg.github.io   |

Jangan aktifkan proxy (awan oranye) sebelum GitHub selesai menerbitkan sertifikat HTTPS. Kalau nanti proxy dinyalakan, mode SSL Cloudflare harus **Full (strict)**, jangan **Flexible** karena menyebabkan redirect berulang.

Setelah DNS aktif: Settings → Pages → Custom domain `fabaindonesia.com`, lalu centang **Enforce HTTPS**.

Disarankan juga memverifikasi domain di Settings akun GitHub → Pages → Verified domains, supaya domain ini tidak bisa dipakai repo orang lain.

# Portal Web FaBa Indonesia — Catatan Konteks (Part 1)

Catatan ini merangkum keputusan, aturan kerja, dan status pekerjaan dari sesi
pembuatan dua situs FaBa (Fly Ash & Bottom Ash). Baca ini dulu sebelum mengubah
apa pun. File yang sama disimpan di repo `FaBa-Indonesia` dan `FaBa-Indramayu`.

## 1. Dua situs

| | Situs utama | Subdomain Indramayu |
|---|---|---|
| Alamat | https://fabaindonesia.com | https://indramayu.fabaindonesia.com |
| Repo | `andhika3887-jpg/FaBa-Indonesia` (publik) | `andhika3887-jpg/FaBa-Indramayu` (privat) |
| Hosting | GitHub Pages (DNS lewat Cloudflare, *DNS only*) | Cloudflare Pages, proyek `faba-indramayu`, output dir `public` |
| Alur kerja | Branch `claude/*` → PR draft → squash merge **hanya** setelah pemilik bilang "Merge PR N" | Push langsung ke `main`, tanpa PR (auto-deploy) |

## 2. Aturan kerja (wajib)

- Bahasa: Indonesia. Pemilik minta **diskusi, bukan afirmasi**. Beri pendapat jujur dan bantahan bila perlu.
- **Tidak ada skrip, font, gambar, atau tracker dari pihak ketiga.** Font self-hosted (Inter, Plus Jakarta Sans) di `assets/fonts`. Tidak ada Google Fonts, CDN, Unsplash, atau analytics.
- **Jangan mengarang** angka, nama desa, testimoni, atau harga. Kalkulator dibiarkan dengan input kosong sampai ada data resmi.
- Jangan unggah PDF SNI (hak cipta BSN). Cukup sebutkan nomornya sebagai rujukan.
- Pengusul disebut **FaBa Indonesia**, bukan "PT Bangun Karya Energi / BKE".
- Jangan minta token Cloudflare lagi. Pemilik sudah menolak. Secret lama "Cloudflare API token (BKE website)" tidak valid.

## 3. Situs utama (FaBa-Indonesia)

- Statis: `index.html`, `assets/`, `pp22tahun2021/index.html`, `uu30tahun2009/index.html`, `lhk19tahun2021/index.html`,
  `assets/vendor/chart-4.5.1.umd.min.js` (Chart.js self-host, MIT), `CNAME`.
- **Penting:** `.github/workflows/pages.yml` hanya menyalin path yang didaftar
  (`cp -r index.html assets pp22tahun2021 uu30tahun2009 lhk19tahun2021 _site/`). Folder baru **wajib** ditambahkan
  di sana, kalau tidak hasilnya 404 (pernah terjadi: PR #8 → diperbaiki PR #9).
- `/pp22tahun2021/` berisi rangkuman PP 22/2021 (isi sudah dicek terhadap teks PP:
  Pasal 453, 466, 469, 515–517).
- Semua sebutan "PP No. 22 Tahun 2021", "PP 22/2021", dan "PP No. 22/2021" di `index.html`
  ditautkan ke `pp22tahun2021/` dengan class `pp22-link` (7 tautan). Kartu `#pp22tahun2021` sudah dihapus (PR #10).
- `/uu30tahun2009/` berisi dossier "Posisi FABA dalam Arsitektur Hukum UU No. 30 Tahun 2009"
  (dari file pemilik; Google Fonts dan Lucide dihapus, ikon jadi SVG inline). Sebutan "UU No. 30 Tahun 2009"
  (timeline) dan "UU No. 30/2009" (catatan kaki) di `index.html` menaut ke sana (PR #12).
  - UU 30/2009 **sudah diubah** oleh klaster ketenagalistrikan UU Cipta Kerja (UU 11/2020 → Perppu 2/2022 →
    UU 6/2023). Isi dossier memakai naskah asli 2009, jadi di halaman ditambahkan "Catatan Perubahan".
    Rumusan baru per pasal (terutama Pasal 5 kewenangan dan perizinan/IUPTL) **belum dicek**.
  - Kutipan pasal **belum dicocokkan** dengan naskah resmi (JDIH ESDM diblokir dari sesi cloud).
    Perlu PDF UU 30/2009 dari pemilik.
- `/lhk19tahun2021/` berisi ringkasan Permen LHK 19/2021 (dari file pemilik; Google Fonts dihapus,
  Chart.js dipindah dari CDN ke `assets/vendor/`). Kartu timeline "Permen LHK No. 19 Tahun 2021" di `#regulasi`
  (di bawah PP 22/2021) menaut ke sana. Angka-angka sudah dicocokkan dengan PDF Permen (Pasal 10, 13, 14, 28,
  37, 38, 44, 45, 47, Lampiran I). Dua koreksi: larangan Pasal 45 huruf d ditulis sesuai naskah ("di fasilitas
  tempat pemrosesan akhir") dan ditambah catatan bahwa Pasal 4 ayat (6) dan Lampiran I hanya untuk
  pengurangan limbah non-B3 secara termal, bukan emisi PLTU.
- File catatan ini: `PortalWebFBIpart1.MD` + `CLAUDE.md` (satu baris `@PortalWebFBIpart1.MD`) di kedua repo (PR #11).
- PR terakhir yang di-merge: #8, #9, #10, #11, #12.

## 4. Subdomain Indramayu (FaBa-Indramayu)

**Tujuan:** presentasi ke Dinas PU / Pemkab Indramayu agar mereka yakin FABA dapat
menjadi efisiensi belanja dan bermanfaat bagi desa.
**Tema:** "Bersama Gotong Royong Membangun Desa". *Gotong royong* di sini berarti kerja sama
**PLTU Indramayu dan Pemerintah Indramayu**, bukan gotong royong warga.
Pemilik menyatakan PLTU Indramayu sudah setuju terlibat.

- `public/index.html` adalah **deck slide** (12 slide, hijau-emas). Navigasinya: panah, spasi, dan tombol layar penuh
  (tombol layar penuh disembunyikan di layar ≤520px). Ukuran slide sudah dicek pas di 1920×1080, 1440×900,
  1366×768, dan 1280×720.
  - Slide 1 memakai latar `/assets/slide-1.avif` (sawah). Slide 3 memakai latar `/assets/slide-3.webp` (foto PLTU Indramayu).
  - Kartu di slide berfoto memakai latar gelap transparan agar teks putih terbaca.
  - Tombol "Rincian" di navigasi sudah dihapus atas permintaan pemilik. Dua tautan ke `/rincian/` masih ada
    (tombol di slide 9 dan daftar sumber di slide referensi).
- `public/rincian/index.html` adalah halaman rincian (desain merah-hitam lama) yang berisi:
  - dasar hukum (PP 22/2021, Permen LHK 19/2021);
  - dasar teknis (SNI 9092:2022, SKh-1.5.15, uji lapangan Tapanuli Tengah, Pedoman PUPR Pd 14-2018-B
    yang membatasi fly ash kelas F maksimal 40% pengganti semen tipe I);
  - dua kalkulator (FABA pengganti pasir/agregat, dan fly ash pengganti semen dengan batas >40% ditolak);
  - pembagian peran gotong royong, kepatuhan (uji SNI 2460:2014, aturan penyimpanan), usulan, dan 11 referensi.
- Catatan analisis:
  - Untuk volume beton kecil, biaya uji dan angkut bisa membuat FABA lebih mahal. Sarankan pengadaan gabungan beberapa desa.
  - Semen PCC sudah mengandung pozolan, jadi kalkulator 2 hanya relevan untuk OPC.
  - Kelas fly ash PLTU Indramayu belum diketahui.

## 5. Pekerjaan tertunda

1. **Slide 8** masih memuat klaim tetrapod yang belum terverifikasi dan menyebut "pelaksanaan konstruksi"
   sebagai peran FaBa Indonesia. Usulan: ganti menjadi "pendampingan teknis dan pengawasan mutu", lalu hapus
   atau verifikasi klaim tetrapod. Menunggu keputusan pemilik.
2. Tentukan apakah dua tautan sisa ke `/rincian/` di deck dipertahankan. Rekomendasi: pertahankan.
3. Menunggu data dari PLTU Indramayu (sedang dimintakan pemilik): tonase harian fly ash dan bottom ash,
   kimia dan kelas fly ash, TCLP/LD50, cakupan Persetujuan Lingkungan (Pasal 460), tipe boiler, harga FABA,
   biaya angkut, dan surat dukungan. Setelah data masuk, isi angka di deck dan kalkulator **dengan menyebut sumbernya**.
4. Verifikasi halaman `/uu30tahun2009/` terhadap naskah resmi UU 30/2009 dan perubahan UU Cipta Kerja
   (lihat bagian 3). Setelah itu sesuaikan isi atau "Catatan Perubahan" bila ada pasal yang sudah berubah.
5. Opsional: ubah tampilan `/rincian/` dan `og.png` ke palet hijau-emas.
6. Branch `draft-paparan` di FaBa-Indramayu belum terhapus (proxy menolak). Pemilik dapat menghapusnya di GitHub.

## 6. Catatan teknis sesi cloud

- Push dengan perintah `git -c push.negotiate=true push`, ulangi bila gagal jaringan.
- Di FaBa-Indonesia, buat PR lewat `gh api repos/.../pulls` (GraphQL diblokir).
  Merge: `gh api -X PUT .../pulls/N/merge -f merge_method=squash`.
- Menghapus branch lewat git atau API diblokir proxy.
- Status Cloudflare Pages dapat dicek lewat konektor Cloudflare (proyek `faba-indramayu`).

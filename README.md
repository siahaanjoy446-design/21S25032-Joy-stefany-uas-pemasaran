# UAS Pengantar Pemasaran: Peluang Pasar dan Strategi Pemasaran Layanan Streaming Video Berlangganan Lokal untuk Gen Z di Indonesia

Mata kuliah 21S2103 Pengantar Pemasaran, S-1 Manajemen Rekayasa. Pekerjaan individual. Jalur A: jasa/layanan digital.

> **Penting.** Layanan X adalah konsep **hipotetis**. Semua angka ekonomi dan operasional adalah **simulasi dan asumsi**. Tidak ada data primer (survei, wawancara, atau observasi) dan tidak ada data pribadi nyata. Platform nyata disamarkan sebagai "Platform N".

## Isi repository

| Berkas | Keterangan |
|---|---|
| `UAS_Laporan.pdf` | Laporan empat tahap, daftar pustaka APA 7, keterbatasan, dan lampiran |
| `UAS_Workbook_Simulasi_LayananX.xlsx` | Workbook simulasi dengan rumus aktif |
| `draft_linkedin.md` | Draf unggahan LinkedIn (belum dipublikasikan) |
| `communication/` | Tiga aset komunikasi: `artikel_edukatif.md`, `naskah_video_60detik.md`, `email_pembuka.md` |
| `data/` | Ekspor OpenAlex (enam query) sebagai bukti penelusuran literatur |

## Workbook

| Lembar | Fungsi |
|---|---|
| `Dashboard` | Ringkasan CLV, BEP, hasil A/B, status skenario, dan pemicu pengendalian |
| `Asumsi` | Seluruh input (sel biru). Ubah di sini, lembar lain ikut berubah |
| `CLV_BEP` | Ekonomi pelanggan Premium: kontribusi, CLV, CAC, payback, titik impas |
| `AB_Test` | Uji dua proporsi (z dan p) untuk diskon bulan pertama |
| `Skenario` | Tiga skenario permintaan, beban CDN, tiket, dan agen dukungan |
| `Sensitivitas` | Sensitivitas harga Premium dan churn |
| `Paket_Campuran` | Eksplorasi paket Hemat + Premium (asumsi tambahan, tidak dipakai di laporan utama) |
| `Kamus_KPI` | Definisi, satuan, frekuensi, dan keputusan tiap KPI |

Hasil kunci pada asumsi dasar: CLV Rp206.250, CLV/CAC sekitar 3,44, payback sekitar 3,64 bulan, BEP 24.243 pelanggan aktif, A/B z sekitar 2,31 dan p sekitar 0,02, utilisasi CDN skenario tinggi 90% (pemicu 85%).

Cara memakai: buka berkas di Excel atau LibreOffice, ubah nilai pada lembar `Asumsi`, lalu lihat dampaknya di `Dashboard`.

## Metode literatur

- Database: OpenAlex (satu-satunya sumber jurnal), diakses 20 Desember 2026.
- Filter: tahun 2020–2026, tipe artikel atau ulasan, bahasa Inggris atau Indonesia, sumber bertipe jurnal.
- Enam query tematik (retensi, harga dan iklan, berbagi akun, konten lokal, konsumen muda, Asia Tenggara), masing-masing 15 rekaman. String lengkap ada di Lampiran A laporan.
- Alur seleksi (PRISMA): 90 rekaman, 5 duplikat, 85 setelah deduplikasi, 71 disaring abstrak, 62 memenuhi kriteria, 15 artikel masuk sintesis (seleksi purposif).
- Telaah berbasis abstrak; teks lengkap tidak diunduh.
- Angka pasar berasal dari tiga artikel berita (CNBC Indonesia, Bloomberg Technoz, Bisnis.com) dan belum diverifikasi ke laporan aslinya.

## Keterbatasan

Angka pasar antarsumber tidak seragam; seluruh angka ekonomi dan operasional adalah simulasi; paket Hemat belum dimodelkan pada ekonomi pelanggan di laporan utama; telaah hanya dari abstrak. Rinciannya ada di bagian Keterbatasan laporan.

## Integritas akademik

- Sumber ditulis dengan APA 7; tidak ada sumber, angka, atau DOI yang dikarang.
- Alat bantu yang digunakan: _[isi sesuai kenyataan]_.
- Nama, NIM, dan kelas: _[isi]_.

## Tautan

- Video demonstrasi (40–50 menit): _[isi tautan]_

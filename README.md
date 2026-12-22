# UAS Pengantar Pemasaran Berbasis Proyek: Layanan X (SVOD Lokal untuk Gen Z)

Mata kuliah 21S2103 Pengantar Pemasaran, S-1 Manajemen Rekayasa, TA 2026/2027.
Penyusun: [NAMA] / [NIM] / [KELAS]

> **Catatan integritas.** Layanan X adalah konsep hipotetis. Seluruh angka ekonomi dan operasional adalah **simulasi/asumsi**, bukan data pasar atau data perusahaan nyata. Platform nyata disamarkan sebagai "Platform N". Literatur jurnal (15 artikel terpilih) berasal dari OpenAlex (ekspor 20 Desember 2026).

## Ringkasan proyek

Proyek ini menganalisis peluang industri streaming video berlangganan (SVOD) di Indonesia pada 2020-2026 dan merancang strategi pemasaran untuk Layanan X: streaming konten lokal dengan paket **Hemat** (beriklan) dan **Premium** (tanpa iklan) bagi mahasiswa dan pekerja muda (Gen Z). Jalur proyek: **B (layanan digital intangible)**.

Alur proyek mengikuti empat tahap:

1. **Market intelligence:** batas pasar, indikator, PESTLE, Five Forces, matriks lima sinyal.
2. **Wawasan konsumen dan STP:** desain riset sekunder, decision journey, segmentasi, target, positioning.
3. **Strategi dan bauran 7P:** proposisi nilai, blueprint layanan, ekonomi pelanggan, IMC (SOSTAC), tiga aset komunikasi.
4. **Analitik dan keselarasan operasi:** KPI/dashboard, eksperimen A/B, skenario permintaan dan kapasitas, memo kendali, risiko, etika.

## Struktur repository

```
.
├── README.md                      # dokumen ini
├── report/
│   └── UAS_Laporan.pdf            # laporan proyek (PDF)
├── workbook/
│   └── UAS_Workbook_Simulasi_LayananX.xlsx
├── data/
│   └── openalex/                  # 6 berkas ekspor query OpenAlex (90 rekaman, 20 Des 2026)
├── communication/
│   ├── artikel_edukatif.md        # aset 1
│   ├── naskah_video_60detik.md    # aset 2
│   └── email_pembuka.md           # aset 3
├── video/
│   └── LINK.md                    # tautan video demonstrasi 40-50 menit
└── linkedin/
    └── draft_linkedin.md
```

## Isi workbook

| Lembar | Isi |
|---|---|
| Petunjuk | Tujuan, legenda warna, cara pakai |
| Dashboard | Ringkasan KPI, skenario, pemicu pengendalian, dua grafik |
| Asumsi | Semua parameter input (satu sel per asumsi, dengan sumber) |
| CLV_BEP | Kontribusi, CLV, CAC, CLV/CAC, payback, BEP paket Premium |
| AB_Test | Uji dua proporsi: konversi 20% vs 23%, z, nilai p |
| Skenario | Permintaan rendah/dasar/tinggi: laba, beban CDN, utilisasi, agen dukungan |
| Sensitivitas | Churn terhadap CLV; harga dan biaya tetap terhadap BEP |
| Paket_Campuran | Bauran Hemat + Premium (asumsi baru, diberi label) |
| Kamus_KPI | Definisi, rumus, sumber data, frekuensi, pemicu 12 KPI |

**Konvensi warna:** biru = input, hitam = rumus, hijau = tautan antar lembar, latar kuning = asumsi kunci.

### Hasil utama (simulasi)

| Metrik | Nilai |
|---|---|
| Kontribusi per pelanggan Premium | Rp16.500/bulan |
| CLV (churn 8%) | Rp206.250 |
| CLV/CAC (CAC Rp60.000) | sekitar 3,4x |
| Payback CAC | sekitar 3,6 bulan |
| BEP (Premium saja, biaya tetap Rp400 juta) | 24.243 pelanggan |
| Uji A/B (n = 2.000 per varian) | z sekitar 2,31; p sekitar 0,02 |
| Utilisasi CDN skenario tinggi (45.000 pelanggan) | 90% (di atas pemicu 85%) |

## Cara mereplikasi

1. Buka `workbook/UAS_Workbook_Simulasi_LayananX.xlsx` di Excel atau LibreOffice.
2. Ubah hanya sel biru (terutama berlatar kuning) di lembar **Asumsi**; lembar lain menghitung ulang otomatis.
3. Untuk mengulang pencarian literatur, jalankan query pada `data/openalex/` (daftar query di Lampiran A laporan) pada OpenAlex dengan filter tahun 2020-2026.

## Keterbatasan

- Satu database literatur (OpenAlex), penelaahan berbasis abstrak, dan seleksi purposif 15 artikel dari 90 rekaman hasil enam query.
- Angka pasar (CNBC Indonesia, Omdia/Bloomberg Technoz, Statista) berasal dari sumber non-jurnal dan belum diverifikasi ulang ke sumber asal.
- Tidak ada data primer; seluruh parameter ekonomi adalah asumsi.
- Laporan menghitung BEP hanya untuk paket Premium; lembar `Paket_Campuran` menambah paket Hemat dengan asumsi baru.

## Lisensi dan penggunaan

Karya akademik untuk keperluan Ujian Akhir Semester. Tidak mewakili posisi resmi institusi mana pun. Tidak memuat data pribadi, kata sandi, atau materi tanpa izin.

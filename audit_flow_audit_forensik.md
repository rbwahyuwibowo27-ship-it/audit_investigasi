# Alur Kerja Audit Forensik Keuangan (*End-to-End Audit Flow*)

Dokumen ini menjelaskan alur kerja standar pelaksanaan **Audit Investigasi / Forensik Keuangan** dari tahap penelaahan awal hingga penerbitan laporan akhir, mengacu pada **Standar Jasa Investigasi (SJI 5100–5500 IAPI)** dan dokumen pedoman internal PT Anugerah Prima Indojaya Investigasi.

---

## Diagram Alur Sederhana (Untuk Semua Kalangan)

```mermaid
flowchart TD
    A["1. Persiapan & Kesepakatan<br/>Memahami masalah awal, membuat surat tugas & rencana kerja"] --> B["2. Kumpulkan & Amankan Bukti<br/>Minta data rekening, faktur, stok gudang & konfirmasi ke pelanggan/vendor"]
    B --> C["3. Cek & Cocokkan Data<br/>Bandingkan catatan pembukuan vs rekening bank & fisik barang di gudang"]
    C --> D["4. Hitung Nilai Kerugian<br/>Pastikan berapa kerugian nyata yang didukung bukti sah"]
    D --> E{"Semua Bukti Dokumen<br/>Sudah Lengkap?"}
    E -- Belum, lengkapi dulu --> B
    E -- Sudah Lengkap --> F["5. Wawancara Pihak Terkait<br/>Klarifikasi temuan secara bertahap & buat Berita Acara resmi"]
    F --> G["6. Laporan Akhir ke Manajemen<br/>Serahkan hasil temuan, nilai kerugian & saran perbaikan sistem"]
    G --> H["7. Pendampingan Hukum (Jika Diperlukan)<br/>Memberikan keterangan ahli bila kasus dibawa ke jalur hukum"]
```

---

## Prinsip Pengaman di Setiap Tahap (SJI 5100)

1. **Independensi, Objektivitas & Kerahasiaan**: Seluruh data kasus bersifat *Strictly Confidential*; dilarang mengirimkan data klien, nama terperiksa, nomor rekening, atau nominal kasus ke pencarian internet.
2. **Praduga Tak Bersalah & Larangan Opini Hukum**: Auditor hanya menyajikan fakta keuangan dan bukti. Dilarang menyimpulkan status bersalah secara hukum pidana; gunakan diksi objektif (*indikasi penyimpangan*, *selisih yang belum dapat dijelaskan*, *potensi kerugian keuangan*).
3. **Label Status Bukti Wajib**:
   - `[TERVERIFIKASI]` — didukung bukti primer & telah direkonsiliasi.
   - `[INDIKASI/HIPOTESIS]` — anomali/pola yang memerlukan pembuktian lanjutan.
   - `[PERLU KONFIRMASI]` — dokumen belum lengkap atau menunggu jawaban konfirmasi/wawancara.
4. **Sitasi Sumber (*Audit Trail*)**: Setiap nominal wajib merujuk sumber spesifik `(Sumber: Nama File, Bagian/Halaman/Baris, Tanggal/No. Bukti)`.

---

## Rincian Tahapan Audit

### Tahap 1: Penelaahan Awal, Manajemen Risiko & Perikatan (SJI 5200)
- **Tujuan**: Memahami indikasi awal kasus (5W+2H), mengevaluasi risiko penugasan, menetapkan ruang lingkup (*cut-off* periode & siklus bisnis berisiko), serta mengikat dasar hukum penugasan.
- **Aktivitas Utama**:
  1. Ekspose kasus awal dan pemetaan titik rawan *fraud* (misal pada bisnis trading: *lapping/skimming* piutang, *mark-up/kickback* vendor, *inventory shrinkage*, *reimbursement* fiktif, diskon/retur fiktif).
  2. Penyusunan Proposal Penawaran Jasa dan Perjanjian Kerja Sama (PKS) / Surat Tugas.
  3. Penyusunan **Audit Program** dan strategi pemeriksaan.
- **Acuan Dokumen Lokal**:
  - `Dokumen Pendukung/Standar Jasa Investigasi IAPI.docx`
  - `Dokumen Pendukung/Audit Investigasi PT Aprindo Pedoman Asisten.docx`
  - `Dokumen Pendukung/PROPOSAL PENAWARAN JASA PROFESIONAL PT Anugerah Prima Indojaya.docx`
  - `Dokumen Pendukung/PERJANJIAN KERJA SAMA JASA AUDIT INVESTIGASI PT ANUGERAH-SUNUSI.docx`
  - `Dokumen Pendukung/AUDIT PROGRAM PT ANUGERAH PRIMA INDOJAYA.docx`
  - `Dokumen Pendukung/PROGRAM AUDIT YANG AKAN KAMI LAKSANAKAN PT ANUGRAH PRIMA INDOJAYA.docx`
- **Output**: Surat Perikatan/PKS & Audit Program yang disetujui.

---

### Tahap 2: Pengumpulan Data, Pengamanan Bukti & Konfirmasi Pihak Ketiga (SJI 5300)
- **Tujuan**: Memperoleh bukti primer dan sekunder yang utuh, sah, dan terjaga rantai pengamanannya (*Chain of Custody*).
- **Aktivitas Utama**:
  1. Pengiriman surat **Permintaan Data Awal** dan pengisian **Matriks Permintaan Data** (memisahkan bukti primer: rekening koran, *general ledger*, invoice, surat jalan, kartu stok; dan bukti sekunder: SOP, struktur organisasi, korespondensi).
  2. Pengamanan bukti fisik & digital (*forensic imaging* / salinan terkunci).
  3. Pelaksanaan *surprise cash count* dan *physical stock opname* pada tanggal *cut-off*.
  4. Pengiriman **Surat Konfirmasi Positif** langsung kepada pihak ketiga (pelanggan, vendor, ekspedisi, bank).
- **Acuan Dokumen Lokal**:
  - `Dokumen Pendukung/Permintaan Data Awal Audit Investigasi PT APRINDO.docx`
  - `Dokumen Pendukung/MATRIKS PERMINTAAN DATA AUDIT INVESTIGATIF  A.docx`
  - `Dokumen Pendukung/MATRIKS PERMINTAAN DATA AUDIT INVESTIGATIF  B.docx`
  - `Dokumen Pendukung/KOP SURAT PT ANUGERAH PRIMA INDOJAYA KONFIRMASI.docx`
  - `Dokumen Pendukung/DRAFT KONFIRMASI PELANGGAN.docx`
- **Output**: Bundel bukti terindeks, Berita Acara *Stock Opname* / *Cash Count*, dan balasan konfirmasi pihak ketiga.

---

### Tahap 3: Analisis Data, Rekonsiliasi & Kertas Kerja Pemeriksaan (SJI 5300)
- **Tujuan**: Menguji keabsahan transaksi, melacak aliran dana (*follow the money*), dan mendokumentasikan setiap selisih secara objektif.
- **Aktivitas Utama**:
  1. **Rekonsiliasi**: *Bank-to-Book Reconciliation* (rekening koran vs buku besar/piutang) dan rekonsiliasi kartu stok vs fisik gudang serta Surat Jalan vs Faktur Penjualan.
  2. **Skrining Anomali (*Red Flags*)**: Deteksi duplikasi pembayaran/invoice, angka bulat (*round numbers*), transaksi di luar jam/hari kerja, pemecahan nilai (*split order*), serta analisis digit pertama (*Benford's Law*).
  3. **Dokumentasi KKP**: Mencatat setiap prosedur dengan struktur: *Tujuan Pengujian → Sumber Data → Prosedur → Hasil/Selisih → Status Bukti → Simpulan Sementara*.
- **Acuan Dokumen Lokal & Tool**:
  - `Dokumen Pendukung/KERTAS KERJA PEMERIKSAAN PT ANUGERAH PRIMA INDOJAYA.docx`
  - `Dokumen Pendukung/Simulasi Matriks Rekonsiliasi.docx`
  - Script skrining CSV: `~/.gemini/config/skills/forensic-financial-audit/scripts/analyze_csv.ps1`
- **Output**: Kertas Kerja Pemeriksaan (KKP) & Matriks Rekonsiliasi lengkap beserta label status bukti.

---

### Tahap 4: Penghitungan Kerugian Keuangan (SJI 5400)
- **Tujuan**: Mengkuantifikasi nilai kerugian keuangan secara presisi, terukur, dan dapat diuji ulang (*re-performable*) untuk kebutuhan penyelesaian internal maupun litigasi.
- **Aktivitas Utama**:
  1. Memisahkan secara tegas antara **Kerugian Nyata Terverifikasi (*Actual Loss*)**, **Potensi Kerugian (*Potential Loss*)**, dan **Pemulihan/Pengembalian Sah (*Recovery / Valid Offset*)**.
  2. Menyusun rekapitulasi kerugian bruto dan neto per skema kecurangan beserta rincian transaksi pendukungnya.
- **Acuan Dokumen Lokal**:
  - `Dokumen Pendukung/KERTAS KERJA PENGHITUNGAN KERUGIAN KEUANGAN.docx`
- **Output**: Kertas Kerja Penghitungan Kerugian Keuangan yang siap dirujuk dalam laporan.
- **Gate Kontrol**: Pastikan seluruh bukti dokumen (Invoice, Surat Jalan, rekening koran, hasil *stock opname*, dan balasan konfirmasi) telah terkunci sebelum masuk ke Tahap 5.

---

### Tahap 5: Wawancara Investigatif & Penyusunan Berita Acara (SJI 5300)
- **Tujuan**: Memperoleh klarifikasi/pengakuan berbasis bukti dari saksi maupun pihak terperiksa pada tahap akhir setelah seluruh bukti dokumen terkunci.
- **Aktivitas Utama**:
  1. Penyusunan daftar pertanyaan bertahap untuk masing-masing fungsi (Gudang, Admin Penjualan/AR, Keuangan, Pengadaan):
     - **Fase 1 (Pembuka & Penguncian SOP)**: Mengunci pengakuan prosedur standar (*baseline*).
     - **Fase 2 (Eksplorasi Anomali & Celah Kontrol)**: Menggali alasan penyimpangan prosedur.
     - **Fase 3 (Konfrontasi Bukti Spesifik)**: Menunjukkan bukti dokumen/selisih secara bertahap.
  2. Pelaksanaan wawancara dan penuangan hasil ke dalam **Berita Acara Wawancara (BAW)** serta **Berita Acara Audit Investigasi (BAAI)** yang ditandatangani para pihak.
- **Acuan Dokumen Lokal**:
  - `Dokumen Pendukung/Wawancara investigatif dilakukan pada tahap akhir setelah seluruh bukti dokumen.docx`
  - `Dokumen Pendukung/BERITA ACARA WAWANCARA KE MASING MASING PERSONAL.docx`
  - `Dokumen Pendukung/BERITA ACARA AUDIT INVESTIGASI PT ANUGERAH PRIMA INDOJAYA.docx`
- **Output**: BAW masing-masing personal dan BAAI yang sah.

---

### Tahap 6: Pelaporan Hasil Audit Investigasi (LHAI / LPKK)
- **Tujuan**: Menyampaikan hasil pemeriksaan investigatif secara sistematis, objektif, dan rahasia kepada Direksi / Pemegang Saham / Pemberi Tugas.
- **Struktur Laporan Standar**:
  1. **BAB I — Ringkasan Eksekutif**: Latar belakang & dasar penugasan, tujuan & ruang lingkup, ikhtisar temuan (5W+2H), rekapitulasi nilai kerugian keuangan, serta ringkasan rekomendasi tindakan.
  2. **BAB II — Profil Entitas & Metodologi Pemeriksaan**: Gambaran umum perusahaan, struktur & matriks wewenang, serta prosedur audit yang dilaksanakan.
  3. **BAB III — Uraian Temuan Hasil Audit Investigasi**: Disusun per skema (misal Siklus Penjualan & Piutang, Persediaan & Gudang, Pengadaan/Biaya) dengan unsur *Kondisi & Modus Operandi, Kriteria (SOP/ketentuan), Sebab, Akibat/Nilai Kerugian*, dilengkapi sitasi dokumen & label status bukti.
  4. **BAB IV — Penghitungan Kerugian Keuangan**: Rincian perhitungan bruto, pemulihan, dan kerugian neto (merujuk KKP Kerugian).
  5. **BAB V — Simpulan & Rekomendasi**: Rekomendasi perbaikan pengendalian internal (*internal control*) dan opsi tindak lanjut (kepegawaian, perdata, atau pidana sesuai keputusan manajemen).
- **Acuan Dokumen Lokal**:
  - `Hasil/LAPORAN HASIL AUDIT INVESTIGASI PT ANUGERAH PRIMA INDOJAYA.docx`
- **Output**: **Laporan Hasil Audit Investigasi (LHAI)** dan/atau **Laporan Penghitungan Kerugian Keuangan (LPKK)** final.

---

### Tahap 7 (Opsional — Jika Berlanjut ke Litigasi): Pemberian Keterangan Ahli (SJI 5500)
- **Tujuan**: Mendukung proses hukum apabila pemberi tugas meneruskan hasil audit ke aparat penegak hukum atau pengadilan.
- **Output**: Berita Acara Pemeriksaan (BAP) Ahli dan pemberian keterangan ahli di persidangan berdasarkan fakta keuangan pada LHAI/LPKK dan KKP yang telah terverifikasi.

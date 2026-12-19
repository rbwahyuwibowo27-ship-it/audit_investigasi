# Alur Kerja Audit Investigasi (*Investigative Audit Workflow*)

Dokumen ini menjelaskan alur kerja pelaksanaan **Audit Investigasi** (non-forensik/litigasi) untuk penugasan PT Anugerah Prima Indojaya Investigasi, mulai dari penelaahan awal hingga penyampaian **Laporan Hasil Audit Investigasi (LHAI)** dan rekomendasi perbaikan internal kepada manajemen.

---

## Diagram Alur Kerja

```mermaid
flowchart TB
    A["1. Penelaahan Awal & Perencanaan<br/>Pahami pokok masalah, ruang lingkup, PKS & susun Audit Program"]
    B["2. Pengumpulan Data & Konfirmasi<br/>Permintaan data awal, matriks data, opname & konfirmasi pihak ketiga"]
    C["3. Pengujian, Rekonsiliasi & KKP<br/>Cocokkan pembukuan, rekening bank, dokumen transaksi & fisik barang"]
    D["4. Rekapitulasi Selisih & Kerugian<br/>Hitung selisih transaksi & nilai kerugian perusahaan yang didukung bukti"]
    E["Gate Kontrol: Cek Kelengkapan & Kunci Bukti<br/>Pastikan seluruh dokumen lengkap & terkunci (jika belum, lengkapi dulu di Tahap 2)"]
    F["5. Wawancara Klarifikasi & Berita Acara<br/>Konfirmasi ke pihak terkait secara bertahap & buat BAW/BAAI"]
    G["6. Laporan Hasil Audit Investigasi (LHAI)<br/>Sajikan temuan, nilai selisih/kerugian & rekomendasi perbaikan sistem"]

    A --> B --> C --> D --> E --> F --> G
```

---

## Prinsip Kerja di Setiap Tahap

1. **Kerahasiaan Data (*Strict Data Privacy*)**: Seluruh data klien, pihak terkait, nomor rekening, dokumen transaksi, dan nominal bersifat rahasia dan tidak boleh dikirim ke internet.
2. **Objektivitas & Praduga Tak Bersalah**: Auditor menyajikan fakta penyimpangan prosedur, selisih data, dan nilai kerugian berdasarkan bukti tanpa membuat kesimpulan/vonis hukum pidana.
3. **Label Status Bukti Wajib**:
   - `[TERVERIFIKASI]` — didukung bukti primer & telah direkonsiliasi.
   - `[INDIKASI/HIPOTESIS]` — anomali/ketidaksesuaian yang memerlukan verifikasi lanjutan.
   - `[PERLU KONFIRMASI]` — dokumen belum lengkap atau menunggu klarifikasi/konfirmasi pihak terkait.
4. **Sitasi Sumber (*Audit Trail*)**: Setiap angka dan temuan wajib merujuk sumber dokumen `(Sumber: Nama File, Bagian/Halaman/Baris, Tanggal/No. Bukti)`.

---

## Rincian Tahapan Audit Investigasi

### Tahap 1: Penelaahan Awal, Perikatan & Perencanaan Audit
- **Tujuan**: Memahami latar belakang permasalahan (5W+2H), menetapkan periode *cut-off* dan area pemeriksaan, serta menyusun rencana kerja pemeriksaan.
- **Aktivitas Utama**:
  1. Penelaahan informasi awal dan identifikasi titik rawan penyimpangan (misalnya selisih piutang/penjualan, persediaan/gudang, kas/bank, biaya/pengadaan, atau kepatuhan SOP).
  2. Penyusunan Proposal Penawaran Jasa dan Perjanjian Kerja Sama (PKS) / Surat Tugas.
  3. Penyusunan **Audit Program** sebagai panduan langkah kerja tim auditor.
- **Acuan Dokumen Lokal**:
  - `Dokumen Pendukung/Audit Investigasi PT Aprindo Pedoman Asisten.docx`
  - `Dokumen Pendukung/PROPOSAL PENAWARAN JASA PROFESIONAL PT Anugerah Prima Indojaya.docx`
  - `Dokumen Pendukung/PERJANJIAN KERJA SAMA JASA AUDIT INVESTIGASI PT ANUGERAH-SUNUSI.docx`
  - `Dokumen Pendukung/AUDIT PROGRAM PT ANUGERAH PRIMA INDOJAYA.docx`
  - `Dokumen Pendukung/PROGRAM AUDIT YANG AKAN KAMI LAKSANAKAN PT ANUGRAH PRIMA INDOJAYA.docx`
- **Output**: PKS/Surat Tugas & Audit Program yang disetujui.

---

### Tahap 2: Permintaan Data, Pengumpulan Bukti & Konfirmasi Pihak Ketiga
- **Tujuan**: Mengumpulkan seluruh dokumen transaksi, pembukuan, operasional, dan konfirmasi eksternal yang dibutuhkan untuk pengujian.
- **Aktivitas Utama**:
  1. Pengiriman surat **Permintaan Data Awal** dan pemantauan kelengkapan melalui **Matriks Permintaan Data** (rekening koran, buku besar/sub-ledger piutang & utang, faktur/invoice, surat jalan, kartu stok, voucher kas/bank, serta SOP terkait).
  2. Pelaksanaan *cash count* dan/atau *stock opname* fisik apabila diperlukan sesuai ruang lingkup.
  3. Pengiriman **Surat Konfirmasi** kepada pihak eksternal (pelanggan, vendor, ekspedisi, atau pihak terkait lainnya) untuk memvalidasi saldo dan transaksi.
- **Acuan Dokumen Lokal**:
  - `Dokumen Pendukung/Permintaan Data Awal Audit Investigasi PT APRINDO.docx`
  - `Dokumen Pendukung/MATRIKS PERMINTAAN DATA AUDIT INVESTIGATIF  A.docx`
  - `Dokumen Pendukung/MATRIKS PERMINTAAN DATA AUDIT INVESTIGATIF  B.docx`
  - `Dokumen Pendukung/KOP SURAT PT ANUGERAH PRIMA INDOJAYA KONFIRMASI.docx`
  - `Dokumen Pendukung/DRAFT KONFIRMASI PELANGGAN.docx`
- **Output**: Kelengkapan berkas data terindeks, hasil *opname* (jika ada), dan jawaban konfirmasi pihak ketiga.

---

### Tahap 3: Pengujian, Rekonsiliasi & Penyusunan Kertas Kerja Pemeriksaan (KKP)
- **Tujuan**: Menguji keabsahan dan kewajaran transaksi, menemukan selisih atau penyimpangan SOP, serta mendokumentasikan hasil pengujian secara sistematis.
- **Aktivitas Utama**:
  1. **Rekonsiliasi Data**: Membandingkan catatan pembukuan/piutang vs rekening koran bank, faktur penjualan vs surat jalan/penerimaan barang, serta kartu stok vs fisik gudang.
  2. **Identifikasi Penyimpangan**: Menelusuri transaksi tidak wajar, duplikasi pencatatan, selisih setor/pembayaran, atau pelanggaran otorisasi SOP.
  3. **Penyusunan KKP**: Mendokumentasikan setiap pengujian dengan format *Tujuan → Sumber Data → Prosedur → Hasil/Selisih → Status Bukti → Simpulan Sementara*.
- **Acuan Dokumen Lokal**:
  - `Dokumen Pendukung/KERTAS KERJA PEMERIKSAAN PT ANUGERAH PRIMA INDOJAYA.docx`
  - `Dokumen Pendukung/Simulasi Matriks Rekonsiliasi.docx`
- **Output**: Kertas Kerja Pemeriksaan (KKP) dan Matriks Rekonsiliasi lengkap beserta label status bukti.

---

### Tahap 4: Rekapitulasi Selisih & Penghitungan Kerugian Perusahaan
- **Tujuan**: Mengkuantifikasi nilai selisih atau kerugian keuangan perusahaan secara terukur dan dapat ditelusuri kembali (*re-performable*).
- **Aktivitas Utama**:
  1. Memisahkan secara jelas antara **Nilai Kerugian/Selisih Terverifikasi**, **Potensi Kerugian / Selisih yang Belum Terkonfirmasi**, dan **Pengembalian/Penyelesaian yang Sah (*Offset/Recovery*)**.
  2. Menyusun rekapitulasi nilai per kategori temuan beserta daftar rincian transaksi pendukungnya.
- **Acuan Dokumen Lokal**:
  - `Dokumen Pendukung/KERTAS KERJA PENGHITUNGAN KERUGIAN KEUANGAN.docx`
- **Output**: Kertas Kerja Penghitungan Kerugian Keuangan yang siap dirujuk dalam laporan.
- **Gate Kontrol**: Pastikan seluruh bukti dokumen dan hasil rekonsiliasi utama telah terkumpul sebelum masuk ke Tahap 5 (Wawancara Klarifikasi).

---

### Tahap 5: Wawancara Klarifikasi & Penyusunan Berita Acara
- **Tujuan**: Memperoleh penjelasan, konfirmasi, dan klarifikasi dari personel terkait pada tahap akhir setelah seluruh bukti dokumen terkumpul.
- **Aktivitas Utama**:
  1. Menyusun daftar pertanyaan klarifikasi per bagian/jabatan (misalnya Gudang, Admin Penjualan/AR, Keuangan, Pengadaan) secara bertahap:
     - **Tahap Pembuka**: Konfirmasi tugas, wewenang, dan pemahaman SOP.
     - **Tahap Klarifikasi Proses**: Menggali penyebab terjadinya selisih atau penyimpangan prosedur.
     - **Tahap Konfirmasi Bukti**: Menunjukkan dokumen/selisih spesifik untuk dimintai penjelasan.
  2. Menuangkan hasil klarifikasi ke dalam **Berita Acara Wawancara (BAW)** per personal dan **Berita Acara Audit Investigasi (BAAI)** yang ditandatangani para pihak.
- **Acuan Dokumen Lokal**:
  - `Dokumen Pendukung/Wawancara investigatif dilakukan pada tahap akhir setelah seluruh bukti dokumen.docx`
  - `Dokumen Pendukung/BERITA ACARA WAWANCARA KE MASING MASING PERSONAL.docx`
  - `Dokumen Pendukung/BERITA ACARA AUDIT INVESTIGASI PT ANUGERAH PRIMA INDOJAYA.docx`
- **Output**: BAW masing-masing personal dan BAAI yang telah ditandatangani.

---

### Tahap 6: Penyusunan & Penyampaian Laporan Hasil Audit Investigasi (LHAI)
- **Tujuan**: Menyampaikan hasil pemeriksaan investigatif secara objektif, jelas, dan rahasia kepada Manajemen / Pemberi Tugas sebagai dasar pengambilan keputusan internal.
- **Struktur Laporan Standar**:
  1. **BAB I — Ringkasan Eksekutif**: Latar belakang & tujuan penugasan, ruang lingkup, ikhtisar temuan (5W+2H), rekapitulasi selisih/kerugian, dan ringkasan rekomendasi.
  2. **BAB II — Gambaran Umum & Metodologi Pemeriksaan**: Profil singkat objek pemeriksaan, struktur/SOP terkait, dan langkah kerja audit yang dilakukan.
  3. **BAB III — Uraian Temuan Hasil Audit Investigasi**: Penyajian temuan per area/siklus dengan unsur *Kondisi, Kriteria (SOP/ketentuan), Sebab, dan Akibat/Nilai Selisih*, dilengkapi sitasi sumber & status bukti.
  4. **BAB IV — Rekapitulasi Penghitungan Selisih / Kerugian**: Rincian perhitungan bruto, penyelesaian/offset, dan nilai neto.
  5. **BAB V — Simpulan & Rekomendasi Tindak Lanjut**: Rekomendasi perbaikan sistem pengendalian internal (*internal control*), pembenahan SOP, serta opsi tindak lanjut manajemen (penyelesaian administrasi/kepegawaian atau penagihan/ganti rugi).
- **Acuan Dokumen Lokal**:
  - Folder `Hasil/` (untuk penempatan LHAI final; draf sebelumnya diarsipkan di `Hasil/archive/` dan belum dijadikan acuan baku).
- **Output**: **Laporan Hasil Audit Investigasi (LHAI)** final untuk Manajemen / Pemberi Tugas.

---

> **Catatan**: Versi alur kerja Audit Forensik sebelumnya tersimpan di `audit_flow_audit_forensik.md` sebagai arsip referensi.

# Kertas Kerja Penelaahan Awal — Laporan Laba/Rugi Multi-Periode (2020–2026)

- **Kode KKP:** KKP-TAHAP1-01
- **Objek Pemeriksaan:** PT Anugerah Prima Indojaya
- **Sumber Data:** 6 file export Accurate di folder `laba rugi accurate/`
- **Status Dokumen:** `[TERVERIFIKASI]` (untuk angka saldo laporan Accurate) | `[INDIKASI/HIPOTESIS]` (untuk anomali yang memerlukan pengujian transaksi primer)

---

## 1. Rekapitulasi Laba/Rugi Per Periode (`[TERVERIFIKASI]`)

| Periode | Jumlah Pendapatan (Neto) | Laba Kotor | GPM (%) | Beban Operasional | Pendapatan Operasional | Laba Bersih | Sumber File |
| :--- | ---: | ---: | :---: | ---: | ---: | ---: | :--- |
| **2020** *(Jan–Des)* | Rp 832.224.012 | Rp 149.977.792 | 18,02% | Rp 98.755.238 | Rp 51.222.554 | Rp 51.272.581 | `laba_atau_rugi_multi_periode_ptanugerahprima_261217151117.xlsx` |
| **2022** *(Okt–Des)* | Rp 7.602.706.216 | Rp 768.202.905 | 10,10% | Rp 394.239.694 | Rp 373.963.211 | Rp 375.343.619 | `laba_atau_rugi_multi_periode_ptanugerahprima_261217151007.xlsx` |
| **2023** *(Okt–Des)* | Rp 7.896.815.973 | Rp 755.823.670 | 9,57% | Rp 614.382.865 | Rp 141.440.805 | Rp 141.368.705 | `laba_atau_rugi_multi_periode_ptanugerahprima_261217150940.xlsx` |
| **2024** *(Jan–Des)* | Rp 33.274.460.403 | Rp 3.005.904.284 | 9,03% | Rp 2.445.936.459 | Rp 559.967.825 | Rp 601.964.207 | `laba_atau_rugi_multi_periode_ptanugerahprima_261217150918.xlsx` |
| **2025** *(Jan–Des)* | Rp 24.580.917.872 | Rp 2.076.059.459 | 8,45% | Rp 2.241.781.777 | **Rp -165.722.318** | Rp 17.148.031 | `laba_atau_rugi_multi_periode_ptanugerahprima_261217150810.xlsx` |
| **2026** *(Jan–Nov)* | Rp 28.339.143.064 | Rp 1.389.053.681 | 4,90% | Rp 1.218.609.765 | Rp 170.443.916 | Rp 170.896.782 | `laba_atau_rugi_multi_periode_ptanugerahprima_261217150852.xlsx` |

*(Catatan cakupan data: tidak tersedia export laporan Laba/Rugi untuk tahun 2021, Jan–Sep 2022, Jan–Sep 2023, dan Des 2026.)*

---

## 2. Rincian Akun Pengurang Pendapatan (2024–2026) (`[TERVERIFIKASI]`)

| Komponen Akun | 2024 *(Jan–Des)* | 2025 *(Jan–Des)* | 2026 *(Jan–Nov)* |
| :--- | ---: | ---: | ---: |
| Penjualan - KIP (Bruto) | Rp 31.932.146.632 | Rp 35.119.470.743 | Rp 41.668.471.795 |
| Penjualan (Umum / Non-KIP) | Rp 11.186.177.570 | Rp 0 | Rp 273.088.289 |
| Retur - Penjualan KIP | Rp -374.545.176 | Rp -238.151.764 | Rp -112.583.858 |
| Sales Diskon - KIP | Rp -9.157.881.699 | Rp -10.007.647.098 | Rp -12.272.179.984 |
| Sales Diskon (Pembayaran) | Rp -429.432.060 | Rp -455.348.227 | Rp -328.544.309 |
| Pendapatan Lain-Lain (Non-Op) | Rp 42.650.000 | Rp 184.348.246 | Rp 1.991.892 |

---

## 3. Indikasi Anomali Awal & Fokus Pengujian Tahap 2 (`[INDIKASI/HIPOTESIS]` `[PERLU KONFIRMASI]`)

1. **Rugi Operasional Tahun 2025 (`Rp -165.722.318`)**:
   - Akun `Penjualan` (non-KIP) yang pada 2024 tercatat Rp 11,19 Miliar turun menjadi Rp 0 pada 2025.
   - Laba Bersih 2025 tertolong oleh lonjakan `Pendapatan Lain-Lain` sebesar Rp 184.348.246 sehingga masih tercatat laba tipis Rp 17.148.031.
   - **Tindak lanjut:** Perlu klarifikasi apakah ada perubahan klasifikasi akun penjualan di Accurate pada 2025 serta rincian transaksi pembentuk `Pendapatan Lain-Lain` Rp 184,35 juta.
2. **Penurunan Tajam Margin Laba Kotor di 2026 (`4,90%`)**:
   - Pendapatan neto 2026 (Jan–Nov) naik menjadi Rp 28,34 Miliar, namun Laba Kotor turun ke Rp 1,39 Miliar (dari Rp 2,08 Miliar di 2025 dan Rp 3,01 Miliar di 2024).
   - **Tindak lanjut:** Perlu pengujian HPP, harga jual neto setelah diskon, dan mutasi stok/pembelian.
3. **Nilai Signifikan `Sales Diskon (Pembayaran)` & `Retur - Penjualan KIP`**:
   - `Sales Diskon (Pembayaran)` mencapai Rp 429,43 juta (2024), Rp 455,35 juta (2025), dan Rp 328,54 juta (Jan–Nov 2026).
   - `Retur - Penjualan KIP` mencapai Rp 374,55 juta (2024), Rp 238,15 juta (2025), dan Rp 112,58 juta (Jan–Nov 2026).
   - **Tindak lanjut:** Perlu diuji silang dengan *invoice* asli, bukti terima barang retur di gudang, dan rekening koran untuk menguji hipotesis selisih tagihan vs dana masuk bank (± Rp400 juta versi perhitungan internal user).

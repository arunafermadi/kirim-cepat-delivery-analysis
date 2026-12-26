# Decision Brief: Evaluasi Penurunan On-Time Delivery Rate Kirim Cepat

**Tanggal:** 26 Desember 2026  
**Periode Data:** 1 Juni – 30 Agustus 2026 (13 minggu, WIB)  
**Decision Owner:** Head of Last-Mile Operations / VP of Operations  
**Target Metric:** *On-Time Delivery Rate* (%) di kota operasional terdampak (Surabaya)

---

## 1. Definisi Utama (Konsisten dengan Notebook)
1. **Tepat waktu (*on time*):** `actual_time <= promised_time` (selisih ≤ 0 menit).
2. **Data tanpa *scan* pengiriman (`actual_time` kosong):** Terdapat 367 baris (1,34%). Diperlakukan sebagai **terlambat (*late*)** dalam perhitungan *on-time rate* (pendekatan konservatif), dan dikecualikan dari rata-rata/median menit keterlambatan.
3. **Penentuan minggu (*order week*):** Berdasarkan `promised_time` (Senin–Minggu, Minggu 1 dimulai 1 Juni 2026).

## 2. Biaya Kesalahan (*Cost of Error*)
* **False Positive (bertindak padahal hanya *noise*):** Mengurangi alokasi atau memutus kontrak mitra kurir tanpa dasar kuat, memicu biaya transisi operasional dan potensi kekurangan kapasitas.
* **False Negative (diam padahal pergeseran nyata):** Membiarkan *on-time rate* Surabaya tertahan di kisaran ~55–59%, meningkatkan keluhan pelanggan, biaya *refund*/penalti SLA, dan risiko *churn*.

## 3. Validasi & Pembersihan Data
* **Baris awal:** 27.387 baris (7 kolom)
* **Setelah standarisasi `city` & hapus duplikat persis:** 27.337 baris (-50)
* **Setelah resolusi konflik `order_id`:** 27.327 baris (-10; diambil `actual_time` paling akhir)
* **Setelah hapus anomali `distance_km` (`<= 0` atau `999.0` km):** **27.307 baris** (-20)
* **Integritas *grain*:** 27.307 `order_id` unik (1 baris = 1 pesanan).

## 4. Temuan Utama & Bukti Statistik
* **Pergeseran Nyata di Surabaya (bukan *noise*):** Berdasarkan *p-chart* dengan *baseline* Minggu 1–7 (**74,16%**), seluruh 6 minggu terakhir (**Minggu 8–13**) jatuh jauh di bawah *Lower Control Limit* (LCL **68,45%–68,80%**), tertahan di **54,78%–58,68%** (*out of control*).
* **Akar Masalah Terisolasi pada `Antar Jaya`:** Perbandingan Minggu 1–7 vs Minggu 8–13 di Surabaya menunjukkan hanya **Antar Jaya** yang anjlok drastis dari **75,77% ke 34,97% (-40,80 poin persentase)**. Sebaliknya, **Kilat Express** stabil (**75,70% → 73,44%**, -2,26 pp) dan **Mitra Kirim** sedikit meningkat (**69,40% → 70,54%**, +1,14 pp).
* **Catatan Pembanding (Bandung Minggu 5):** Penurunan tajam di Bandung pada Minggu 5 (**33,57%**) mengenai seluruh kurir secara bersamaan (Antar Jaya 29,75%, Kilat Express 39,18%, Mitra Kirim 29,51%) dan langsung pulih di Minggu 6 (**75,13%**), sehingga dikategorikan sebagai gangguan sesaat tingkat kota/sistem.

## 5. Rekomendasi & Jadwal Evaluasi
1. **Tindakan terarah:** Lakukan audit SLA dan operasional darurat khusus bersama **Antar Jaya cabang Surabaya** (atau realokasi sementara sebagian volume Surabaya ke Kilat Express dan Mitra Kirim). **Jangan** menambah armada umum untuk seluruh kota atau mengganti seluruh mitra kurir.
2. **Tanggal evaluasi ulang (*re-check date*):** **2 minggu** setelah intervensi dimulai.
3. **Pemicu tindakan lanjutan (*trigger*):** Jika *on-time rate* Antar Jaya Surabaya tetap **< 65%** selama **2 minggu berturut-turut**, alihkan minimal 50% volume pengirimannya ke Kilat Express dan Mitra Kirim secara permanen hingga perbaikan terbukti.

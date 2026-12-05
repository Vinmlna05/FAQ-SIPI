# Normalisasi Kueri BM25 untuk Pencarian FAQ Praktik Industri

Repositori ini berisi dataset dan notebook penelitian **“Analisis Pengaruh Normalisasi Kueri terhadap Kinerja BM25 pada Pencarian FAQ Praktik Industri”**. Penelitian mengevaluasi apakah normalisasi kata tidak baku dan koreksi salah ketik dapat meningkatkan peringkat FAQ yang relevan pada pencarian berbasis BM25.

## Dataset

Data terdiri atas **40 dokumen FAQ** layanan Praktik Industri dan **665 variasi kueri** dengan lima gaya penulisan: formal, informal, singkatan, salah ketik (typo), dan parafrasa. Kueri dibagi berdasarkan kelompok FAQ menjadi **166 kueri pengembangan** dan **499 kueri pengujian**.

| Berkas | Isi |
|---|---|
| `corpus_faq.csv` | 40 dokumen FAQ: pertanyaan baku, jawaban, dan kategori |
| `queries.csv` | 665 variasi kueri beserta label FAQ relevan |
| `queries_dev.csv` | 166 kueri untuk pemilihan parameter |
| `queries_test.csv` | 499 kueri untuk evaluasi akhir |
| `kamus_normalisasi.csv` | 73 padanan istilah tidak baku dan singkatan |

`queries_grouped.csv` merupakan versi antara seluruh kueri yang sudah dilengkapi `group_id` dan fitur token; file ini tidak diperlukan untuk menjalankan notebook.

Dataset disusun secara sintetis dengan bantuan AI generatif berdasarkan konteks percakapan dan panduan Praktik Industri, kemudian diperiksa secara internal. Data kueri **bukan** log pencarian pengguna yang sebenarnya.

## Konfigurasi Eksperimen

- **E0 — Baseline:** BM25 tanpa normalisasi tambahan.
- **E1 — Kamus:** BM25 dengan normalisasi berdasarkan kamus.
- **E2 — OSA:** BM25 dengan koreksi Optimal String Alignment (ambang `d = 2`).
- **E3 — Kamus + OSA:** normalisasi kamus dilanjutkan koreksi OSA (ambang `d = 1`).

Seluruh konfigurasi menggunakan indeks BM25 yang sama, dibangun dari gabungan pertanyaan baku dan jawaban setiap FAQ.

## Cara Menjalankan

1. Unduh repositori dan pastikan seluruh file CSV berada pada direktori utama.
2. Instal Python dan pustaka yang digunakan:

   ```bash
   pip install -r result/baseline/requirements.txt
   pip install notebook
   ```

3. Buka Jupyter Notebook dari direktori utama:

   ```bash
   jupyter notebook
   ```

4. Jalankan notebook secara berurutan: `Baseline/` → `Eksperiment1/` → `Eksperiment2/` → `Eksperiment3/`.

Notebook baseline perlu dijalankan terlebih dahulu karena menghasilkan parameter ambang skor yang digunakan pada evaluasi selanjutnya. Hasil eksperimen disimpan di direktori `result/`.

## Ringkasan Hasil

Hasil pengujian pada 499 kueri menunjukkan:

| Konfigurasi | Hit@1 | MRR |
|---|---:|---:|
| E0 | 93,79% | 0,9621 |
| E1 | 82,16% | 0,8932 |
| E2 | 96,59% | 0,9786 |
| E3 | 83,57% | 0,9036 |

**E2 (BM25 + OSA)** menghasilkan kinerja tertinggi pada dataset pengujian ini. Hasil tersebut belum menunjukkan kinerja sistem terhadap pertanyaan mahasiswa secara langsung karena kueri evaluasi bersifat sintetis.

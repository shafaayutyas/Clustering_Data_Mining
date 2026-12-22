# Clustering K-Means dan Hierarchical Clustering

## Identitas

- **Nama:** Shafa Ayutyas Dewi
- **NIM:** 124140168
- **Studi Kasus:** Pengelompokan Nilai Mahasiswa (UTS dan UAS)
- **Algoritma:** K-Means dan Agglomerative Hierarchical Clustering

## Deskripsi Proyek

Proyek ini merupakan implementasi metode *unsupervised learning* untuk mengelompokkan mahasiswa berdasarkan kemiripan nilai Ujian Tengah Semester (UTS) dan Ujian Akhir Semester (UAS).

Dua algoritma clustering diterapkan pada dataset yang sama:

1. **K-Means Clustering**, yaitu algoritma yang mengelompokkan data berdasarkan jarak terhadap centroid.
2. **Hierarchical Clustering (Agglomerative)**, yaitu algoritma yang menggabungkan data atau cluster terdekat secara bertahap.

Hasil pengelompokan dibagi menjadi dua kategori, yaitu **Baik** dan **Kurang**, berdasarkan karakteristik nilai pada masing-masing kelompok.

## Dataset

Dataset yang digunakan adalah `nilaimahasiswa.csv`, berisi 50 mahasiswa dengan tiga kolom:

| Kolom | Tipe | Keterangan |
|---|---|---|
| `Mahasiswa` | Teks | Nama mahasiswa |
| `uts` | Numerik (integer) | Nilai UTS |
| `uas` | Numerik (integer) | Nilai UAS |

Karakteristik dataset:

- Jumlah data: 50 mahasiswa.
- Tidak terdapat nilai kosong.
- Tidak terdapat data duplikat.
- Korelasi antara UTS dan UAS sebesar 0,54 (korelasi positif sedang).

## Struktur File

```text
.
├── Clustering_Kmeans.ipynb
├── Clustering_Hierarchical.ipynb
├── nilaimahasiswa.csv
├── nilaimahasiswa_clustered.csv
└── README.md
```

Keterangan:

- `Clustering_Kmeans.ipynb`: Notebook implementasi algoritma K-Means.
- `Clustering_Hierarchical.ipynb`: Notebook implementasi Agglomerative Hierarchical Clustering.
- `nilaimahasiswa.csv`: Dataset nilai mahasiswa sebelum clustering.
- `nilaimahasiswa_clustered.csv`: Dataset hasil pengelompokan menggunakan K-Means.

## Metodologi

Kedua algoritma menggunakan fitur yang sama, yaitu nilai UTS dan UAS, tetapi menerapkan metode scaling yang berbeda.

| Aspek | K-Means | Hierarchical (Agglomerative) |
|---|---|---|
| Fitur | `uts`, `uas` | `uts`, `uas` |
| Scaling | MinMaxScaler (0 sampai 1) | StandardScaler (rata-rata 0, standar deviasi 1) |
| Jumlah cluster akhir | 2 | 2 |
| Penentuan jumlah cluster | Elbow Method (inertia) | Dendrogram (Ward) dan Silhouette Score |
| Model | `KMeans(n_clusters=2)` | `AgglomerativeClustering(n_clusters=2)` |

Scaling digunakan karena kedua algoritma berbasis jarak. Meskipun UTS dan UAS sama-sama memiliki rentang nilai 0 sampai 100, scaling tetap diterapkan sebagai praktik pengolahan data.

### 1. K-Means Clustering

Tahapan implementasi:

1. Membaca dataset nilai mahasiswa.
2. Memilih fitur UTS dan UAS.
3. Melakukan scaling menggunakan `MinMaxScaler`.
4. Menentukan jumlah cluster menggunakan Elbow Method.
5. Melatih model K-Means dengan 2 cluster.
6. Menganalisis centroid dan anggota masing-masing cluster.
7. Memberikan label Baik dan Kurang berdasarkan karakteristik nilai setiap cluster.

### 2. Hierarchical Clustering

Tahapan implementasi:

1. Membaca dataset nilai mahasiswa.
2. Memilih fitur UTS dan UAS.
3. Melakukan standardisasi menggunakan `StandardScaler`.
4. Membuat dendrogram menggunakan metode linkage Ward.
5. Mengevaluasi jumlah cluster menggunakan Silhouette Score.
6. Melatih model Agglomerative Clustering dengan 2 cluster.
7. Menganalisis hasil pengelompokan dan memberikan label Baik dan Kurang.

## Hasil Clustering

### 1. Hasil K-Means

Berdasarkan Elbow Method, jumlah cluster yang dipilih adalah 2. Titik siku terlihat pada K = 2 karena penurunan inertia paling tajam terjadi dari K = 1 ke K = 2.

| Cluster | Label | Centroid UTS | Centroid UAS | Jumlah Mahasiswa |
|---|---|---:|---:|---:|
| 0 | Baik | 78,24 | 78,36 | 25 |
| 1 | Kurang | 34,20 | 43,56 | 25 |

Kelompok Baik memiliki nilai UTS dan UAS yang relatif lebih tinggi, sedangkan kelompok Kurang memiliki nilai yang relatif lebih rendah.

### 2. Hasil Hierarchical Clustering

Dendrogram dibuat menggunakan metode linkage Ward pada data yang telah distandardisasi. Jumlah cluster yang dipilih adalah 2 agar hasil mudah diinterpretasikan dan dapat dibandingkan dengan K-Means.

| Cluster | Label | Rata-rata UTS | Rata-rata UAS | Jumlah Mahasiswa |
|---|---|---:|---:|---:|
| 1 | Baik | 77,38 | 77,50 | 26 |
| 0 | Kurang | 33,29 | 43,04 | 24 |

Nilai Silhouette Score untuk beberapa jumlah cluster:

| Jumlah Cluster | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Silhouette Score | 0,468 | 0,389 | 0,362 | 0,402 | 0,439 | 0,457 | 0,484 | 0,495 |

Walaupun nilai tertinggi secara numerik terdapat pada 9 cluster, dipilih 2 cluster karena lebih mudah ditafsirkan dan sejalan dengan hasil K-Means.

## Perbandingan Algoritma

| Aspek | K-Means | Hierarchical |
|---|---:|---:|
| Jumlah mahasiswa Baik | 25 | 26 |
| Jumlah mahasiswa Kurang | 25 | 24 |
| Rata-rata UTS kelompok Baik | 78,24 | 77,38 |
| Rata-rata UAS kelompok Baik | 78,36 | 77,50 |
| Rata-rata UTS kelompok Kurang | 34,20 | 33,29 |
| Rata-rata UAS kelompok Kurang | 43,56 | 43,04 |
| Silhouette Score (2 cluster) | 0,485 | 0,468 (StandardScaler); 0,482 (MinMaxScaler) |

Kedua algoritma menghasilkan pengelompokan yang hampir identik. Sebanyak 49 dari 50 mahasiswa (98%) mendapatkan kelompok yang sama.

Perbedaan hanya terdapat pada mahasiswa **ANDY** (UTS 56, UAS 56). K-Means memasukkannya ke kelompok Kurang, sedangkan Hierarchical Clustering memasukkannya ke kelompok Baik. Nilainya berada di daerah perbatasan antara kedua kelompok.

Untuk perbandingan Silhouette Score yang lebih adil, kedua algoritma perlu dievaluasi pada skala data yang sama. Pada skala MinMax, Silhouette Score Hierarchical adalah 0,482, hampir sama dengan K-Means sebesar 0,485.

### Karakteristik Algoritma

| Karakteristik | K-Means | Hierarchical (Agglomerative) |
|---|---|---|
| Prinsip kerja | Mengelompokkan data ke K centroid terdekat dan memperbarui centroid secara berulang | Menggabungkan data atau cluster terdekat secara bertahap dari bawah ke atas |
| Jumlah cluster | Ditentukan di awal, dapat dibantu dengan Elbow Method | Dapat dipilih setelah melihat dendrogram |
| Output tambahan | Centroid tiap cluster | Dendrogram |
| Hasil | Dapat berbeda antar-run karena inisialisasi acak | Deterministik untuk data dan pengaturan yang sama |
| Kecepatan pada data besar | Relatif cepat dan efisien | Relatif lebih berat |
| Bentuk cluster | Cenderung bulat dengan ukuran serupa | Bergantung pada metode linkage |
| Cocok untuk | Data besar dan jumlah cluster yang diperkirakan | Data kecil sampai menengah dan kebutuhan melihat struktur hierarki |

## Kesimpulan

1. Dataset 50 mahasiswa berhasil dikelompokkan menjadi dua kategori, yaitu Baik dan Kurang.
2. K-Means menghasilkan 25 mahasiswa Baik dan 25 mahasiswa Kurang.
3. Hierarchical Clustering menghasilkan 26 mahasiswa Baik dan 24 mahasiswa Kurang.
4. Kedua algoritma memberikan hasil yang sama pada 49 dari 50 mahasiswa atau sebesar 98%.
5. Perbedaan pengelompokan hanya terjadi pada ANDY, yang nilainya berada di daerah perbatasan kedua kelompok.
6. Kualitas pengelompokan kedua algoritma relatif setara, dengan Silhouette Score sekitar 0,48 ketika dibandingkan pada skala yang sama.

K-Means lebih praktis untuk memperoleh centroid sebagai ringkasan kelompok, sedangkan Hierarchical Clustering lebih informatif untuk melihat struktur hubungan antar-data melalui dendrogram.

## Teknologi dan Library

Implementasi menggunakan Python dan Jupyter Notebook dengan library:

- **Pandas**: membaca dan mengolah dataset.
- **NumPy**: mendukung operasi numerik.
- **Matplotlib**: visualisasi data.
- **Seaborn**: visualisasi distribusi dan hasil clustering.
- **Scikit-learn**: implementasi K-Means, Agglomerative Clustering, scaling, dan evaluasi Silhouette Score.
- **SciPy**: membuat dendrogram dan hierarchical linkage.

## Cara Menjalankan

1. Clone repository:

   ```bash
   git clone URL_REPOSITORY
   ```

2. Masuk ke direktori proyek:

   ```bash
   cd nama-folder-proyek
   ```

3. Install library yang dibutuhkan:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
   ```

4. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Buka dan jalankan notebook secara berurutan sesuai kebutuhan:
   - `Clustering_Kmeans.ipynb`
   - `Clustering_Hierarchical.ipynb`

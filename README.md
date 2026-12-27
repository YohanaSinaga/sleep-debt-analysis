# Analisis Sleep Debt dan Screen Time Menggunakan Genetic Algorithm dan Decision Tree

## Deskripsi Proyek

Proyek ini merupakan implementasi penelitian untuk menganalisis hubungan antara kebiasaan penggunaan smartphone sebelum tidur dengan kualitas tidur serta melakukan klasifikasi kategori *sleep debt* menggunakan algoritma **Genetic Algorithm (GA)** dan **Decision Tree**.

Penelitian ini menggunakan dataset *Sleep Debt & Screen Time: Late Night Phone Habits* dari Kaggle. Genetic Algorithm digunakan untuk melakukan seleksi fitur, sedangkan Decision Tree digunakan sebagai algoritma klasifikasi untuk memprediksi kategori *sleep debt*.

Selain itu, dilakukan tuning parameter dan Ablation Study untuk mengetahui pengaruh setiap komponen terhadap performa model.

## Tujuan Penelitian

1. Menganalisis hubungan antara penggunaan smartphone sebelum tidur dengan indikator kualitas tidur.
2. Menerapkan Genetic Algorithm untuk memilih fitur yang relevan.
3. Mengimplementasikan Decision Tree untuk mengklasifikasikan kategori sleep debt.
4. Melakukan tuning parameter untuk memperoleh konfigurasi model terbaik.
5. Membandingkan performa model dengan dan tanpa Genetic Algorithm.
6. Melakukan Ablation Study untuk mengetahui kontribusi setiap fitur terhadap hasil klasifikasi.

## Dataset

Dataset yang digunakan:

**Sleep Debt & Screen Time: Late Night Phone Habits**

Sumber: Kaggle

Link dataset:
https://www.kaggle.com/datasets/samartalwar/sleep-debt-and-screen-time-late-night-phone-habits

Informasi dataset:

| Keterangan             | Jumlah |
| ---------------------- | -----: |
| Jumlah data            |  8.500 |
| Jumlah kolom           |     18 |
| Jumlah fitur awal      |     10 |
| Jumlah kategori target |      4 |
| Missing values         |      0 |
| Data duplikat          |      0 |

Target klasifikasi yang digunakan adalah `sleep_debt_category`, dengan empat kategori:

- Mild Deficit
- Moderate Debt
- Optimal Recovery
- Severe Sleep Debt

## Teknologi dan Library

Proyek ini dikembangkan menggunakan Python dan Jupyter Notebook.

Library yang digunakan:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Struktur Proyek

```text
sleep-debt-analysis/
│
├── notebooks/
│   └── analisis_sleep_debt_revisi.ipynb
│
├── README.md
│
└── requirements.txt
```

Keterangan:

- `notebooks/`: Berisi notebook utama yang memuat proses analisis data, preprocessing, seleksi fitur, pemodelan, evaluasi, dan Ablation Study.
- `README.md`: Dokumentasi proyek.
- `requirements.txt`: Daftar library Python yang dibutuhkan.

## Tahapan Penelitian

### 1. Data Understanding

Melakukan pemeriksaan awal terhadap dataset, meliputi:

- Melihat struktur dan ukuran dataset.
- Memeriksa tipe data.
- Memeriksa missing values.
- Memeriksa data duplikat.
- Memahami distribusi variabel.

### 2. Exploratory Data Analysis (EDA)

Melakukan eksplorasi data untuk mengetahui pola dan hubungan antarvariabel melalui:

- Statistik deskriptif.
- Visualisasi distribusi data.
- Analisis korelasi Pearson.
- Scatter plot hubungan penggunaan smartphone dengan indikator tidur.

Beberapa hasil korelasi Pearson:

| Hubungan Variabel                                | Korelasi |
| ------------------------------------------------ | -------: |
| Bedtime Phone Minutes dan Total Sleep Hours      |  -0,5544 |
| Bedtime Phone Minutes dan Sleep Latency          |     0,86 |
| Bedtime Phone Minutes dan Next Day Fatigue Score |     0,71 |
| Bedtime Phone Minutes dan Morning Alarm Snoozes  |     0,65 |

### 3. Preprocessing

Tahapan preprocessing meliputi:

- Pemilihan 10 fitur awal.
- Pemisahan fitur dan target.
- One-Hot Encoding pada fitur kategorikal.
- Pembagian data training dan testing menggunakan rasio 80:20.
- Stratified splitting untuk mempertahankan proporsi kelas.

Hasil preprocessing:

| Data                          | Jumlah |
| ----------------------------- | -----: |
| Data Training                 |  6.800 |
| Data Testing                  |  1.700 |
| Jumlah Fitur setelah Encoding |     23 |

### 4. Seleksi Fitur Menggunakan Genetic Algorithm

Genetic Algorithm digunakan untuk mencari kombinasi fitur terbaik berdasarkan nilai Macro F1 dari Decision Tree dengan 3-fold Stratified Cross-Validation pada data training.

Konfigurasi Genetic Algorithm:

| Parameter       |               Nilai |
| --------------- | ------------------: |
| Population Size |                  20 |
| Generations     |                  10 |
| Mutation Rate   |                0,05 |
| Tournament Size |                   3 |
| Crossover       | One-Point Crossover |
| Elitism         |           Digunakan |

Hasil seleksi fitur:

- Fitur awal: 23
- Fitur terpilih: 14
- Best Fitness: 0,6278

### 5. Tuning Parameter Decision Tree

Setelah seleksi fitur, dilakukan pencarian parameter `max_depth` menggunakan 5-fold Stratified Cross-Validation.

Nilai yang diuji:

`max_depth = [3, 5, 7, 10, 15]`

Hasil tuning menunjukkan bahwa `max_depth=5` memperoleh rata-rata Macro F1 terbaik sebesar 0,6378.

### 6. Pemodelan dan Evaluasi

Model final menggunakan:

- Algoritma: Decision Tree
- Seleksi fitur: Genetic Algorithm
- Jumlah fitur: 14
- Max Depth: 5

Hasil evaluasi pada data testing:

| Metrik                   |  Hasil |
| ------------------------ | -----: |
| Accuracy                 | 0,7153 |
| Precision Macro          | 0,7064 |
| Recall Macro             | 0,6486 |
| Macro F1                 | 0,6680 |
| Recall Severe Sleep Debt | 0,5271 |

Evaluasi juga dilakukan menggunakan classification report dan confusion matrix untuk mengetahui kemampuan model dalam memprediksi setiap kategori sleep debt.

### 7. Ablation Study

Ablation Study dilakukan untuk mengetahui kontribusi komponen dan fitur terhadap performa klasifikasi.

Skenario pengujian:

| Skenario | Pengujian                   |
| -------- | --------------------------- |
| Baseline | GA + Decision Tree          |
| S1       | Tanpa Genetic Algorithm     |
| S2       | Tanpa bedtime_phone_minutes |
| S3       | Tanpa chronotype            |
| S4       | Tanpa occupation_type       |
| S5       | Tanpa fitur kategorikal     |

Ringkasan hasil Ablation Study:

| Skenario                         | Accuracy | Macro F1 |
| -------------------------------- | -------: | -------: |
| Baseline GA + Decision Tree      |   0,6800 |   0,6233 |
| S1 - Tanpa GA                    |   0,6882 |   0,6322 |
| S2 - Tanpa bedtime_phone_minutes |   0,5618 |   0,3808 |
| S3 - Tanpa chronotype            |   0,5100 |   0,4188 |
| S4 - Tanpa occupation_type       |   0,6394 |   0,5820 |
| S5 - Tanpa fitur kategorikal     |   0,5118 |   0,3971 |

Hasil menunjukkan bahwa penghilangan fitur `bedtime_phone_minutes` menghasilkan penurunan performa paling besar. Hal ini menunjukkan pentingnya fitur tersebut dalam proses klasifikasi pada eksperimen ini.

**Catatan:** Ablation Study menggunakan konfigurasi baseline `max_depth=10` agar perbandingan skenario menggunakan parameter yang sama. Hasil tersebut berbeda dari model final yang telah melalui tuning parameter `max_depth=5`.

## Kesimpulan

Berdasarkan eksperimen yang dilakukan, Genetic Algorithm berhasil mengurangi jumlah fitur dari 23 menjadi 14 fitur. Namun, pada konfigurasi baseline, pengurangan fitur tersebut belum meningkatkan performa dibandingkan Decision Tree yang menggunakan seluruh fitur.

Setelah dilakukan tuning parameter, model final Decision Tree dengan 14 fitur hasil Genetic Algorithm dan `max_depth=5` memperoleh Accuracy sebesar 71,53% dan Macro F1 sebesar 66,80%.

Hasil penelitian juga menunjukkan bahwa `bedtime_phone_minutes` memiliki kontribusi penting dalam klasifikasi kategori sleep debt berdasarkan hasil feature importance dan Ablation Study.

## Keterbatasan Penelitian

Beberapa keterbatasan yang perlu diperhatikan:

1. Definisi pembentukan target `sleep_debt_category` belum diverifikasi sepenuhnya dari dokumentasi resmi dataset.
2. One-Hot Encoding pada eksperimen dilakukan sebelum pembagian data training dan testing, sehingga terdapat potensi kebocoran informasi pada preprocessing.
3. Evaluasi dilakukan menggunakan satu pembagian data dengan `random_state=42`.
4. Proses seleksi fitur dan tuning parameter belum menggunakan nested cross-validation.
5. Genetic Algorithm belum memberikan penalti eksplisit terhadap jumlah fitur.
6. Korelasi antarvariabel tidak membuktikan hubungan sebab-akibat.

## Cara Menjalankan Proyek

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/NAMA-REPOSITORY.git
```

### 2. Masuk ke Folder Proyek

```bash
cd NAMA-REPOSITORY
```

### 3. Buat Virtual Environment

```bash
python -m venv .venv
```

### 4. Aktifkan Virtual Environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install Library

```bash
pip install -r requirements.txt
```

### 6. Jalankan Jupyter Notebook

```bash
jupyter notebook
```

Buka file:

`notebooks/analisis_sleep_debt_revisi.ipynb`

Pastikan dataset sudah tersedia dan path dataset pada notebook sudah disesuaikan dengan lokasi penyimpanan dataset.

## Lisensi

Proyek ini dibuat untuk keperluan akademik dan pembelajaran dalam penerapan Artificial Intelligence, khususnya seleksi fitur menggunakan Genetic Algorithm dan klasifikasi menggunakan Decision Tree.


# Analisis Sleep Debt dan Screen Time

Proyek ini merupakan tugas mata kuliah **Kecerdasan Artifisial** yang menganalisis hubungan kebiasaan penggunaan smartphone sebelum tidur dengan karakteristik tidur, serta menerapkan **Genetic Algorithm (GA)** untuk seleksi fitur dan **Decision Tree** untuk klasifikasi kategori *sleep debt*.

## Dataset

Dataset yang digunakan:

**Sleep Debt & Screen Time: Late Night Phone Habits**

Sumber: [Kaggle – Sleep Debt &amp; Screen Time: Late Night Phone Habits](https://www.kaggle.com/datasets/samartalwar/sleep-debt-and-screen-time-late-night-phone-habits)

Karakteristik dataset:

- Jumlah observasi: 8.500 baris
- Jumlah variabel: 18 kolom
- Target klasifikasi: `sleep_debt_category`
- Kategori target: `Mild Deficit`, `Moderate Debt`, `Optimal Recovery`, dan `Severe Sleep Debt`
- Pemeriksaan awal pada notebook: tidak ditemukan missing values maupun baris duplikat.

## Tujuan

1. Memahami karakteristik dataset dan pola penggunaan smartphone sebelum tidur.
2. Mengeksplorasi distribusi variabel dan hubungan antarindikator tidur.
3. Mengukur korelasi antara durasi penggunaan smartphone dengan indikator tidur.
4. Memilih subset fitur menggunakan Genetic Algorithm.
5. Membangun model klasifikasi Decision Tree.
6. Mengevaluasi model dan menguji kontribusi fitur melalui *Ablation Study*.

## Alur Analisis

1. **Data Understanding** – memeriksa ukuran, tipe data, nilai kosong, dan duplikasi.
2. **Exploratory Data Analysis (EDA)** – statistik deskriptif, distribusi variabel, visualisasi, dan korelasi.
3. **Penentuan fitur dan target** – menggunakan 10 fitur awal dan `sleep_debt_category` sebagai target.
4. **Pembagian data** – data dibagi menjadi 80% training dan 20% testing dengan `stratify=y` dan `random_state=42`.
5. **Preprocessing** – One-Hot Encoding dilakukan setelah pembagian data. Kolom hasil encoding pada data testing diselaraskan dengan data training.
6. **Seleksi fitur dengan Genetic Algorithm** – mencari kombinasi fitur dengan fitness Macro F1 dari Decision Tree menggunakan 3-fold Stratified Cross-Validation pada data training.
7. **Tuning Decision Tree** – menguji 100 kombinasi parameter menggunakan GridSearchCV dan 5-fold Stratified Cross-Validation pada data training.
8. **Evaluasi model final** – melatih model dengan parameter terbaik dan mengevaluasi pada data testing.
9. **Ablation Study** – membandingkan sistem baseline dengan skenario penghilangan fitur/komponen menggunakan pembagian data dan parameter model yang sama.

## Konfigurasi Genetic Algorithm

| Parameter        | Nilai                                    |
| ---------------- | ---------------------------------------- |
| Ukuran populasi  | 20                                       |
| Jumlah generasi  | 10                                       |
| Mutation rate    | 0,05                                     |
| Metode seleksi   | Tournament selection (ukuran turnamen 3) |
| Crossover        | One-point crossover                      |
| Elitism          | 1 individu terbaik dipertahankan         |
| Evaluator        | Decision Tree (`max_depth=10`)         |
| Validasi fitness | 3-fold Stratified Cross-Validation       |
| Fitness          | Macro F1-score                           |
| Random seed      | 42                                       |

GA memilih **14 fitur dari 23 fitur hasil encoding**, dengan fitness terbaik **0,6278**.

## Tuning Decision Tree

GridSearchCV menguji 100 kombinasi dari parameter berikut:

- `criterion`: `gini`, `entropy`
- `max_depth`: 3, 5, 7, 10, 15
- `min_samples_leaf`: 1, 5, 10, 20, 50
- `class_weight`: `None`, `balanced`

Validasi menggunakan 5-fold Stratified Cross-Validation dengan Macro F1 sebagai metrik penilaian. Data testing tidak digunakan untuk memilih parameter.

Parameter terbaik yang diperoleh:

| Parameter            | Nilai terbaik |
| -------------------- | ------------- |
| `criterion`        | `gini`      |
| `max_depth`        | `5`         |
| `min_samples_leaf` | `20`        |
| `class_weight`     | `None`      |
| Mean Macro F1 CV     | `0,6459`    |

## Hasil Model Final

Model final menggunakan 14 fitur hasil GA dan parameter Decision Tree terbaik dari GridSearchCV.

| Metrik                   |  Hasil |
| ------------------------ | -----: |
| Accuracy                 | 0,7135 |
| Precision Macro          | 0,6982 |
| Recall Macro             | 0,6511 |
| Macro F1                 | 0,6670 |
| Recall Severe Sleep Debt | 0,5426 |

Macro F1 digunakan sebagai metrik utama karena distribusi kelas target tidak seimbang. Recall untuk kelas `Severe Sleep Debt` juga diperhatikan karena kelas tersebut memiliki jumlah data paling sedikit.

## Ablation Study

Semua skenario menggunakan data training/testing yang sama dan parameter Decision Tree terbaik hasil GridSearchCV.

| Skenario                              | Jumlah fitur | Accuracy | Macro F1 | Recall Severe |
| ------------------------------------- | -----------: | -------: | -------: | ------------: |
| Baseline GA + Decision Tree           |           14 |   0,7135 |   0,6670 |        0,5426 |
| S1 – Tanpa GA                        |           23 |   0,7135 |   0,6670 |        0,5426 |
| S2 – Tanpa `bedtime_phone_minutes` |           13 |   0,5835 |   0,3680 |        0,0853 |
| S3 – Tanpa Chronotype                |           12 |   0,5624 |   0,3974 |        0,3876 |
| S4 – Tanpa Occupation Type           |           11 |   0,6859 |   0,6377 |        0,5194 |
| S5 – Tanpa fitur kategorikal         |            4 |   0,5359 |   0,3709 |        0,3798 |

Hasil menunjukkan bahwa penghilangan `bedtime_phone_minutes` menghasilkan penurunan Macro F1 paling besar. Penghilangan seluruh fitur kategorikal dan chronotype juga menurunkan performa model.

S1 memperoleh skor yang sama dengan baseline, tetapi menggunakan 23 fitur, sedangkan baseline menggunakan 14 fitur. Dengan demikian, pada pengujian ini GA mengurangi jumlah fitur tanpa menurunkan performa model.

## Struktur Folder

Susunan folder yang disarankan agar path dataset pada notebook dapat digunakan:

```text
project/
├── data/
│   └── bedtime_screentime_sleep_debt.csv
├── notebook/
│   └── analisis_sleep_debt_revisi_v2.ipynb
└── README.md
```

Notebook membaca dataset dengan path relatif:

```python
pd.read_csv("../data/bedtime_screentime_sleep_debt.csv")
```

Jika susunan folder berbeda, sesuaikan path pada cell pembacaan dataset.

## Instalasi dan Cara Menjalankan

### 1. Persiapan lingkungan

Disarankan menggunakan Python 3.10 atau lebih baru.

Buat virtual environment (opsional):

```bash
python -m venv .venv
```

Aktifkan pada Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Aktifkan pada Linux/macOS:

```bash
source .venv/bin/activate
```

### 2. Instal dependensi

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Siapkan dataset

Unduh dataset dari Kaggle dan letakkan file CSV pada folder `data/` sesuai struktur folder di atas.

### 4. Jalankan notebook

Dari direktori `notebook/`, jalankan:

```bash
jupyter notebook
```

Buka `analisis_sleep_debt_revisi_v2.ipynb`, lalu jalankan seluruh cell secara berurutan dari awal hingga akhir.

## Catatan Metodologis dan Keterbatasan

- GA menggunakan Decision Tree dengan `max_depth=10` sebagai evaluator fitness, sedangkan model final menggunakan parameter hasil GridSearchCV. Seleksi fitur dan tuning parameter dilakukan secara bertahap, bukan secara bersamaan.
- Fitness GA menggunakan Macro F1 dan belum memberikan penalti eksplisit terhadap jumlah fitur.
- Encoding dilakukan setelah train-test split dan kolom testing diselaraskan dengan kolom training. Untuk pengembangan lebih lanjut, preprocessing dapat dibuat dalam pipeline menggunakan `ColumnTransformer` dan `OneHotEncoder`.
- Evaluasi akhir menggunakan satu pembagian data dengan `random_state=42`; hasil dapat berubah pada pembagian data yang berbeda.
- Prosedur ini belum menggunakan nested cross-validation.
- Definisi pembentukan label `sleep_debt_category` belum diverifikasi secara langsung dari dokumentasi resmi dataset. Karena itu, potensi target leakage belum dapat dipastikan sepenuhnya.
- Korelasi menunjukkan hubungan statistik, bukan bukti sebab-akibat.

## Teknologi

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Penulis

Kelompok 7 – Mata Kuliah Kecerdasan Artifisial
Program Studi Informatika
Telkom University Surabaya
2026

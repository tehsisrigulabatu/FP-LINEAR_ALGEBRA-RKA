# Final Project Aljabar Linear Rekayasa Kecerdasan Artifisial: Prediksi Konsumsi Energi Bangunan Menggunakan Linear Regression Model

*Final Project* ini bertujuan untuk membangun dan membandingkan model regresi linear teregularisasi (**Ridge**, **Lasso**, dan **Elastic Net**) guna memprediksi total konsumsi energi bangunan berdasarkan karakteristik fisik, aktivitas penghuni, serta kondisi lingkungan.

## Deskripsi Dataset

Dataset yang digunakan berasal dari Kaggle: [Energy Consumption Dataset (Linear Regression)](https://www.kaggle.com/datasets/govindaramsriram/energy-consumption-dataset-linear-regression/data).

Dataset ini berisi data sintetis konsumsi energi bangunan yang terdiri dari fitur numerik dan kategorikal:
- **`Building Type`** *(Kategorikal)*: Jenis bangunan (misalnya: *Residential*, *Commercial*, *Industrial*).
- **`Square Footage`** *(Numerik)*: Luas total bangunan.
- **`Number of Occupants`** *(Numerik)*: Jumlah penghuni atau pengguna bangunan.
- **`Appliances Used`** *(Numerik)*: Jumlah peralatan elektronik/listrik yang digunakan.
- **`Average Temperature`** *(Numerik)*: Suhu rata-rata lingkungan (dalam derajat Celsius).
- **`Day of Week`** *(Kategorikal)*: Kategori hari (*Weekday* atau *Weekend*).
- **`Energy Consumption`** *(Target/Numerik)*: Total konsumsi energi bangunan (variabel yang diprediksi).

## Struktur Folder

```text
├── test_energy_data.csv       
├── EnergyConsumption.ipynb 
└── README.md                        # Dokumentasi proyek
```
## Cara Menjalankan Proyek

Karena proyek ini berbentuk Jupyter Notebook, kode dapat dijalankan melalui dua cara:

### Opsi 1: Menggunakan Google Colab (Paling Praktis)
1. Download file `EnergyConsumption.ipynb` dari repository ini (atau buka langsung melalui *GitHub* di Google Colab).
2. Download dataset dari tautan [Kaggle](https://www.kaggle.com/datasets/govindaramsriram/energy-consumption-dataset-linear-regression/data), lalu upload file `.csv`-nya ke menu **Files** (ikon folder di sebelah kiri layar Google Colab).
3. Pastikan *path* pembacaan dataset di sel `pd.read_csv(...)` sesuai dengan lokasi file yang di-upload (contoh: `pd.read_csv("test_energy_data.csv")`).
4. Klik menu **Runtime** → **Run all** untuk menjalankan seluruh sel secara berurutan.

### Opsi 2: Menggunakan VS Code / Lokal (Jupyter Notebook)
1. **Di terminal, jalankan pip install**
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```
2. **Clone repository ini di terminal**
   ```bash
   git clone [https://github.com/tehsisrigulabatu/](https://github.com/tehsisrigulabatu/)<FP-LINEAR_ALGEBRA-RKA>.git
   cd <FP-LINEAR_ALGEBRA-RKA>
   ```

#### Kelompok 9
|Nama|NRP|
|---|---|
|Melodia Nur Insani Syadenia Reza|5054261028|
|Nayla Anindya Azmi|5054261010|
|Sabira Ziraili Fardiansyah|5054261008|

# Klasifikasi Flora Indonesia dengan Random Forest

Proyek ini menggunakan algoritma **Random Forest** untuk mengklasifikasikan citra flora khas Indonesia berdasarkan ekstraksi fitur warna (HSV), tekstur (GLCM), dan bentuk (kontur).

---

## Dataset

- **Nama Dataset:** IndonesiaFlora (4 kelas)
- **Jumlah Sampel:** 152 citra
- **Jumlah Fitur:** 15 fitur numerik (6 warna HSV, 4 tekstur GLCM, 5 bentuk)
- **Target:** 4 kelas flora:
  - `Amorphophallustitanium` (bunga bangkai raksasa)
  - `Anaphalisjavanica` (edelweiss jawa)
  - `Coelogynepandurata` (anggrek hitam)
  - `Rafflesiaarnoldii` (bunga bangkai)

**Link Dataset:**  
[IndonesiaFlora (Google Drive)](https://drive.google.com/drive/folders/19GyZ5uEU707VvQFKxq6tVs6pfC6sqA0-?usp=sharing)

---

## Metode yang Digunakan

- **Ekstraksi Fitur:**
  - **Warna (HSV):** mean & std untuk channel Hue, Saturation, Value → 6 fitur
  - **Tekstur (GLCM):** contrast, correlation, energy, homogeneity (jarak 1, 4 arah) → 4 fitur
  - **Bentuk (Kontur):** area, perimeter, diameter, eccentricity, solidity dari objek terbesar → 5 fitur
- **Preprocessing:** Normalisasi dengan StandardScaler (opsional untuk Random Forest)
- **Algoritma:** Random Forest dengan `n_estimators=100`, `random_state=42`, `n_jobs=-1`
- **Evaluasi:** Accuracy, Precision, Recall, F1-Score, Confusion Matrix, Feature Importance

---

## Hasil Evaluasi

| Metrik | Nilai |
|--------|-------|
| **Akurasi** | 77.42% |
| **Precision (macro avg)** | 0.79 |
| **Recall (macro avg)** | 0.78 |
| **F1-Score (macro avg)** | 0.76 |

**Classification Report per kelas:**

| Kelas                     | Precision | Recall | F1-Score |
|---------------------------|-----------|--------|----------|
| Amorphophallustitanium    | 0.67      | 1.00   | 0.80     |
| Anaphalisjavanica         | 1.00      | 0.88   | 0.93     |
| Coelogynepandurata        | 0.75      | 0.86   | 0.80     |
| Rafflesiaarnoldii         | 0.75      | 0.38   | 0.50     |

**Top 3 Fitur Penting:** Eccentricity, Solidity, Area (fitur bentuk paling dominan).

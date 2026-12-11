# Praktikum Data Mining – Implementasi End-to-End dengan CRISP-DM

**Studi Kasus: Sistem Peringatan Dini Kelulusan Siswa (Early Warning System)**

Repository ini berisi pengerjaan praktikum mata kuliah **Data Mining** dengan menerapkan metodologi CRISP-DM (*Cross Industry Standard Process for Data Mining*) melalui studi kasus prediksi risiko ketidaklulusan siswa pada mata pelajaran matematika.

Praktikum ini menggunakan dataset Student Performance dari Cortez & Silva (2008) yang berisi data 395 siswa dari dua sekolah menengah di Portugal. Model Machine Learning dikembangkan untuk membantu guru bimbingan konseling (BK) dan wali kelas mengidentifikasi siswa yang berpotensi tidak lulus agar dapat diberikan pendampingan lebih awal.

## 📌 Tujuan Praktikum

1. Memahami dan menerapkan enam fase metodologi CRISP-DM.
2. Melakukan eksplorasi dan persiapan dataset Student Performance.
3. Membangun model klasifikasi untuk memprediksi risiko ketidaklulusan siswa.
4. Membandingkan beberapa algoritma Machine Learning.
5. Mengevaluasi model menggunakan Accuracy, Precision, Recall, dan F1-Score.
6. Menganalisis pengaruh pemilihan fitur dan threshold terhadap performa model.
7. Mengidentifikasi potensi bias melalui analisis atribut sensitif.
8. Mengimplementasikan model sebagai sistem peringatan dini kelulusan siswa.

## 📂 Dataset

Dataset yang digunakan adalah **Student Performance (student-mat.csv)** yang berasal dari penelitian Cortez & Silva (2008) dan tersedia melalui UCI Machine Learning Repository.

Informasi dataset:
- Jumlah data: 395 siswa.
- Mata pelajaran: Matematika.
- Lokasi penelitian: Dua sekolah menengah di Portugal.
- Target klasifikasi: `tidak_lulus`.
- Kriteria tidak lulus: Nilai akhir (`G3`) kurang dari 10 pada skala 0–20.

### Fitur Dataset

Beberapa atribut yang digunakan dalam pemodelan antara lain:

| Fitur | Keterangan |
|---|---|
| age | Usia siswa |
| sex | Jenis kelamin |
| address | Lokasi tempat tinggal |
| studytime | Waktu belajar mingguan |
| failures | Jumlah kegagalan kelas sebelumnya |
| schoolsup | Dukungan pendidikan dari sekolah |
| famsup | Dukungan pendidikan keluarga |
| G1 | Nilai periode pertama |
| G2 | Nilai periode kedua |
| G3 | Nilai akhir |

Kolom G1 dan G2 digunakan sesuai dengan skenario prediksi, sedangkan G3 digunakan untuk membentuk label target dan tidak dimasukkan sebagai fitur prediksi.

## 🛠️ Teknologi dan Library

Praktikum ini menggunakan beberapa teknologi dan library berikut:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

## 📖 Metodologi CRISP-DM

Praktikum ini menerapkan enam fase utama CRISP-DM.

### 1. Business Understanding

Menentukan tujuan bisnis, yaitu membantu guru BK dan wali kelas mengidentifikasi siswa yang berisiko tidak lulus matematika.

Kriteria keberhasilan model:
- Recall kelas tidak lulus minimal 0,70.
- Precision minimal 0,50.

Model digunakan untuk memberikan rekomendasi pendampingan, bukan sebagai dasar pemberian sanksi kepada siswa.

### 2. Data Understanding

Melakukan eksplorasi dataset untuk memahami distribusi nilai, hubungan antaratribut, nilai kosong, dan karakteristik siswa.

Beberapa temuan:
- Sekitar 33% siswa masuk kategori tidak lulus.
- Riwayat kegagalan sebelumnya berkaitan dengan peningkatan risiko ketidaklulusan.
- Nilai G1 dan G2 memiliki korelasi tinggi dengan nilai akhir G3.
- Terdapat 38 siswa dengan nilai akhir G3 sebesar 0 yang perlu diperhatikan dalam analisis data.

### 3. Data Preparation

Melakukan persiapan data sebelum pemodelan, meliputi:
- Membentuk label `tidak_lulus`.
- Memilih atribut yang relevan.
- Mengeluarkan atribut yang berpotensi menyebabkan data leakage.
- Melakukan pembagian data training dan testing sebesar 75:25.
- Menggunakan One-Hot Encoding untuk fitur kategorikal.
- Menggunakan StandardScaler pada model k-NN.
- Menangani nilai kosong menggunakan median data training.

Tiga skenario prediksi digunakan:
- Skenario A: Prediksi awal tahun tanpa nilai G1 dan G2.
- Skenario B: Prediksi setelah nilai periode pertama tersedia (G1).
- Skenario C: Prediksi setelah nilai periode kedua tersedia (G1 dan G2).

### 4. Modeling

Membandingkan empat pendekatan klasifikasi:

1. Baseline Classifier.
2. Decision Tree.
3. Naive Bayes.
4. k-Nearest Neighbors (k-NN).

Decision Tree menggunakan parameter `max_depth=3` dan `class_weight='balanced'`.

Evaluasi awal dilakukan menggunakan 10-Fold Stratified Cross Validation pada data training.

### 5. Evaluation

Mengevaluasi model menggunakan:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Selain itu, dilakukan analisis feature importance, pemeriksaan performa berdasarkan kelompok jenis kelamin, serta eksperimen threshold dan pemilihan atribut.

### 6. Deployment

Mengimplementasikan model Decision Tree terbaik pada skenario B dan menyimpannya menggunakan Joblib.

File model yang dihasilkan:

`model_peringatan_dini_B.joblib`

Model dapat digunakan untuk menghasilkan probabilitas risiko ketidaklulusan siswa berdasarkan atribut yang tersedia setelah periode pertama.

## 📊 Hasil dan Evaluasi

Berdasarkan hasil pengujian pada data testing, diperoleh hasil berikut:

| Skenario | Recall | Precision |
|---|---:|---:|
| A – Awal tahun | 0,485 | 0,552 |
| B – Setelah G1 | 0,970 | 0,667 |
| C – Setelah G2 | 0,939 | - |

Skenario B memberikan hasil terbaik berdasarkan kriteria keberhasilan yang telah ditentukan.

### Hasil Eksperimen

**Tugas 1 – Replikasi Studi Kasus**

Menganalisis alasan atribut `absences` dikeluarkan dari skenario A. Atribut tersebut belum tersedia pada awal tahun ajaran dan dapat menghasilkan pola yang menyesatkan karena 38 siswa dengan nilai akhir 0 tercatat tidak memiliki ketidakhadiran.

**Tugas 2 – Mengejar Kriteria Skenario A**

Menguji tiga perubahan konfigurasi model, yaitu:
- Mengurangi kedalaman pohon keputusan.
- Mengubah nilai threshold.
- Melakukan seleksi atribut.

Hasilnya, tidak ada konfigurasi yang berhasil memenuhi kedua kriteria sekaligus, yaitu recall minimal 0,70 dan precision minimal 0,50.

**Tugas 3 – Atribut Sensitif**

Membandingkan model skenario B dengan dan tanpa atribut sensitif seperti `sex`, `address`, `Pstatus`, `Medu`, `Fedu`, `Mjob`, dan `Fjob`.

Hasil pengujian menunjukkan:
- Recall model lengkap: 0,970.
- Recall model tanpa atribut sensitif: 0,970.
- Precision model lengkap: 0,667.
- Precision model tanpa atribut sensitif: 0,653.

Hasil tersebut menunjukkan bahwa penghapusan atribut sensitif hampir tidak mengubah kemampuan prediksi model.

## 💡 Kesimpulan

Penerapan CRISP-DM berhasil dilakukan melalui enam fase, mulai dari pemahaman masalah hingga deployment model.

Beberapa kesimpulan utama:

1. Decision Tree pada skenario B memberikan performa terbaik dengan recall sebesar 0,970 dan precision sebesar 0,667.
2. Prediksi pada awal tahun memiliki keterbatasan karena belum tersedianya nilai akademik siswa.
3. Penggunaan nilai G1 meningkatkan kemampuan model dalam mendeteksi siswa yang berisiko tidak lulus.
4. Penggunaan atribut sensitif tidak memberikan peningkatan performa yang berarti.
5. Model sebaiknya digunakan sebagai alat bantu pendampingan siswa dengan keputusan akhir tetap berada pada guru BK.

## 🚀 Cara Menjalankan Praktikum

1. Clone repository:

   ```bash
   git clone https://github.com/Faizthahir/Praktikum-Data-Mining-End-to-End-CRISP-DM.git
   ```

2. Masuk ke direktori repository:

   ```bash
   cd Praktikum-Data-Mining-End-to-End-CRISP-DM
   ```

3. Install library yang dibutuhkan:

   ```bash
   pip install pandas numpy matplotlib scikit-learn joblib jupyter
   ```

4. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Buka file `Praktikum_EndToEnd_CRISP-DM.ipynb`.

6. Pastikan file `student-mat.csv` berada dalam direktori yang sama apabila pengunduhan dataset dari internet tidak tersedia.

7. Jalankan seluruh cell notebook secara berurutan.

## 📁 Struktur Repository

```text
Praktikum-Data-Mining-End-to-End-CRISP-DM/
│
├── Praktikum_EndToEnd_CRISP-DM.ipynb
├── student-mat.csv
├── model_peringatan_dini_B.joblib
└── README.md
```

Catatan: File model `.joblib` dihasilkan ketika notebook dijalankan sampai tahap deployment.

---

**Mata Kuliah:** Data Mining  
**Program Studi:** Informatika  
**Fakultas:** Teknik  
**Universitas:** Universitas Negeri Padang

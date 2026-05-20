# Progress-1-
Source code progress 1 proyek akhir Machine Learning tentang deteksi dini penyakit daun jagung menggunakan CNN (MobileNetV2) dan ensemble classifier (Random Forest &amp; XGBoost).
# Anggota Tim Kelompok 10
Siti Aisyah Febriyanti (24031554158)
Arimbi Deby Setyoningrum (24031554186)
Mutiara Nur Fadhilatun Nimah (24031554116)
# Tujuan Proyek
1. Mengembangkan sistem deteksi dini penyakit tanaman jagung menggunakan arsitektur CNN berbasis PyTorch.
2. Mengklasifikasikan kondisi citra daun jagung ke dalam 4 kategori objek.
3. Mengatasi masalah inkonsistensi akurasi model akibat sifat acak pada CPU.
# Dataset & Fitur
Sumber Data: Corn or Maize Leaf Disease Dataset, dari platform Kaggle.
Kelas Klasifikasi : Blight, Common Rust, Gray Leaf Spot, Healthy.
# Progress
1. Inisiasi Proyek
2. Akuisisi Data
3. Split Dataset
5. Preprocessing (Handiling outlier (resize), Under Sampling, CLAHE, Gaussian Blur, Normalize)
6. Baseline Modeling (CNN)
7. Ensamble Classifier (Random Forest & XGBoost)
8. Evaluasi (Accuracy, Prcision, Recall, F1-Score)
9. Perbandingan Ensamble Classifier (Random Forest & XGBoost)
10. Visualisasi grafik train dan validasi
# Temuan & Troubleshooting
1. Penerapan Under Sampling Setelah Data Splitting
2. Penambahan Image Preprocessing
3. Indikasi Adanya Overfitting
4. Penemuan Inkonsistensi Hasil Akurasi

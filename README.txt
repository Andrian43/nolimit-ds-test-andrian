#Sumber Dataset
https://www.kaggle.com/datasets/jocelyndumlao/prdect-id-indonesian-emotion-classification

# Analisis Teks Bahasa Indonesia Menggunakan Random Forest

## Deskripsi Proyek
Proyek ini bertujuan untuk melakukan **analisis teks berbahasa Indonesia** menggunakan algoritma **Machine Learning Random Forest**. Dataset berupa teks yang telah memiliki label (misalnya sentimen atau kategori tertentu).  

Metode yang digunakan mencakup:
- Prapemrosesan teks
- Ekstraksi fitur menggunakan **TF-IDF**
- Klasifikasi menggunakan **Random Forest**
- Evaluasi model menggunakan **Confusion Matrix**
- Analisis **Word Frequency**

---

## Tujuan
1. Mengklasifikasikan teks ke dalam kelas tertentu secara otomatis  
2. Mengukur performa algoritma Random Forest pada data teks  
3. Mengetahui kata-kata yang paling sering muncul pada dataset  
4. Mengevaluasi hasil klasifikasi menggunakan confusion matrix  

---

## Dataset
Karakteristik dataset:
- **Jenis data**: Teks berbahasa Indonesia  
- **Fitur utama**: Kolom teks  
- **Label**: Kategori / kelas target  

Contoh kolom:
- `text` → isi teks  
- `label` → kelas target  

---

## Metodologi
Tahapan analisis yang dilakukan:

1. Load dataset  
2. Preprocessing teks  
   - Case folding  
   - Menghapus tanda baca dan angka  
3. Analisis word frequency 
4. Label encoding target
5. TF-IDF untuk Fitur Teks
6. Pembagian data (train dan test)  
7. Training model Random Forest  
8. Prediksi data uji  
9. Evaluasi model menggunakan confusion matrix  


---

## Algoritma
**Random Forest Classifier**

Alasan penggunaan:
- Mengurangi risiko overfitting
- Stabil terhadap noise
- Cocok untuk data berdimensi tinggi seperti teks
- Tidak memerlukan tuning yang kompleks

---

## Evaluasi Model
Evaluasi dilakukan menggunakan:
- Confusion Matrix  
- Accuracy  
- Precision  
- Recall  
- F1-Score  

Confusion matrix digunakan untuk membandingkan hasil prediksi dengan label aktual.

---

## Word Frequency Analysis
Analisis frekuensi kata dilakukan untuk:
- Mengetahui kata yang paling sering muncul
- Memahami karakteristik data teks
- Mendukung interpretasi hasil klasifikasi  

Hasil analisis divisualisasikan dalam bentuk grafik.

---

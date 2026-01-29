PROJECT UAS
Klasifikasi Sentimen Menggunakan Algoritma Naive Bayes

========================================
IDENTITAS MAHASISWA
========================================
Nama : Alysa Fadila
NIM  : 24146041

========================================
DESKRIPSI PROJECT
========================================
Project ini merupakan tugas Ujian Akhir Semester (UAS) yang bertujuan
untuk membangun sistem klasifikasi sentimen berbasis teks menggunakan
algoritma Naive Bayes. Sistem yang dibuat mampu mengklasifikasikan teks
komentar ke dalam tiga kategori sentimen, yaitu positif, netral, dan negatif.

Dataset yang digunakan berupa kumpulan komentar atau ulasan pengguna
terhadap sebuah platform pembelajaran online yang disusun secara manual
dan disimpan dalam format CSV.

========================================
STRUKTUR FILE PROJECT
========================================
File yang digunakan dalam project ini adalah sebagai berikut:

- alysa.py
  Merupakan file utama untuk menjalankan keseluruhan proses sistem
  klasifikasi sentimen.

- preprocessing.py
  Berisi proses preprocessing teks yang meliputi case folding,
  tokenizing, stopword removal, dan stemming.

- train_model.py
  Berisi proses pembagian dataset, pelatihan model Naive Bayes,
  serta evaluasi model menggunakan metrik evaluasi.

- dataset_sentimen.csv
  Dataset komentar yang telah diberi label sentimen
  (positif, netral, dan negatif).

========================================
ALUR SISTEM
========================================
1. Dataset dibaca dari file dataset_sentimen.csv
2. Teks komentar diproses melalui tahap preprocessing
3. Data dibagi menjadi data latih dan data uji dengan rasio 80:20
4. Fitur teks diekstraksi menggunakan metode TF-IDF
5. Model Multinomial Naive Bayes dilatih menggunakan data latih
6. Model diuji menggunakan data uji
7. Hasil evaluasi ditampilkan dalam bentuk accuracy,
   classification report, dan confusion matrix

========================================
CARA MENJALANKAN PROGRAM
========================================
Pastikan Python dan seluruh library yang dibutuhkan telah terinstall.

Langkah menjalankan program:
1. Buka terminal atau command prompt
2. Arahkan ke folder project
3. Jalankan perintah berikut:

   python alysa.py

Program akan menampilkan hasil evaluasi model klasifikasi sentimen
berdasarkan data uji.

========================================
KESIMPULAN
========================================
Sistem klasifikasi sentimen yang dibangun menggunakan algoritma
Naive Bayes mampu mengklasifikasikan komentar ke dalam kategori
positif, netral, dan negatif dengan performa yang cukup baik.

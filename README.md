---

# Sports Image Classification

Proyek Klasifikasi Gambar Olahraga dengan Deep Learning

## Deskripsi Proyek

Proyek ini mengimplementasikan model Convolutional Neural Network (CNN) untuk melakukan klasifikasi gambar ke dalam berbagai kategori olahraga. Notebook mencakup proses lengkap mulai dari persiapan data, eksplorasi, pelatihan model, evaluasi, hingga konversi model ke berbagai format.

Dataset yang digunakan dapat diunduh melalui Kaggle:
**Sports Image Classification Dataset**
[https://www.kaggle.com/datasets/sidharkal/sports-image-classification](https://www.kaggle.com/datasets/sidharkal/sports-image-classification)

## Fitur Utama

### Persiapan Data

* Pemanggilan dataset dari Google Drive
* Ekstraksi file ZIP
* Pembuatan ImageDataGenerator
* Visualisasi sampel gambar dan distribusi kelas

### Pembangunan Model

* Model CNN dengan lapisan Conv2D dan MaxPooling
* Optimizer: Adam
* Loss function: categorical_crossentropy
* Visualisasi kurva akurasi dan loss

### Evaluasi

* Prediksi pada test set
* Analisis probabilitas softmax
* Penyajian hasil klasifikasi

### Ekspor Model

Model diekspor dalam beberapa format:

* SavedModel
* H5 (.h5)
* TensorFlow.js
* TensorFlow Lite (.tflite)

### Inference

Notebook menyediakan fungsi untuk mengunggah gambar dan melakukan prediksi secara langsung.

## Kebutuhan Lingkungan

Notebook menggunakan library berikut:

* TensorFlow / Keras
* NumPy
* Pandas
* OpenCV
* Matplotlib
* Seaborn
* Pillow

Daftar lengkap dapat dibuat dengan:

```
pip freeze > requirements.txt
```

## Cara Menjalankan

1. Buka notebook di Google Colab
2. Unggah dataset atau hubungkan Google Drive
3. Jalankan setiap sel secara berurutan
4. Unduh model dalam format yang diperlukan

## Informasi Pembuat

Nama: Rodiah Hasan Alaydrus
Email: [diahalaydrus1904@gmail.com](mailto:diahalaydrus1904@gmail.com)
Dicoding ID: diah1904


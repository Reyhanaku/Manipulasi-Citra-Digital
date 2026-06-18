**Nama Mahasiswa:** Hardi Yusuf Turyasa  
**Institusi:** Universitas Darussalam Gontor  
**Mata Kuliah:** Pengolahan Sinyal Digital  

## Deskripsi Singkat Project
Project ini merupakan tugas implementasi manipulasi dasar pada citra digital menggunakan bahasa pemrograman Python. Tujuan utama dari eksperimen ini adalah untuk memahami bagaimana operasi matematis matriks dapat mengubah karakteristik visual dari sebuah citra, termasuk penyesuaian nilai piksel, kecerahan, dan kontras.

## Citra yang Digunakan
Eksperimen ini menggunakan dua citra digital dengan ekstensi `.jpg` yang tersimpan di dalam direktori `images/`. Kedua citra ini di-resize ke resolusi yang sama (600x400 piksel) sebelum dilakukan operasi penggabungan (*blending*).
1. `image1.jpg` - Citra utama untuk eksperimen transformasi.
2. `image2.jpg` - Citra sekunder untuk eksperimen *image blending*.

## Library yang Digunakan
* **OpenCV (`cv2`):** Untuk membaca, melakukan konversi ruang warna (BGR ke RGB), dan mengubah ukuran (*resize*) citra.
* **NumPy (`np`):** Untuk melakukan operasi matematis pada matriks citra, normalisasi nilai piksel, dan perhitungan transformasi logaritmik serta gamma.
* **Matplotlib (`plt`):** Untuk memvisualisasikan citra output dan membuat grafik histogram.

## Cara Menjalankan Notebook
1. Pastikan Python 3.x telah terinstal di environment lokal.
2. Clone repository ini ke komputer lokal.
3. Instal library yang dibutuhkan menggunakan perintah: `pip install -r requirements.txt`.
4. Buka terminal atau command prompt di direktori project, lalu jalankan Jupyter Notebook dengan perintah: `jupyter notebook`.
5. Buka file `notebook/image_manipulation.ipynb` dan jalankan setiap *cell* secara berurutan.

## Struktur Folder Project
```text
manipulasi-citra-digital/
|-- notebook/
    |-- image_manipulation.ipynb
|-- images/
    |-- image1.jpg
    |-- image2.jpg
|-- report/
    |-- laporan.pdf
|-- README.md
|-- requirements.txt
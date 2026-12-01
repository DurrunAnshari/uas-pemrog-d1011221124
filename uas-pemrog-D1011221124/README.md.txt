# Analisis Data CPT B3

## Identitas
- Nama: Durrun Anshari
- NIM: D1011221124
- Mata Kuliah: Pemrograman Komputer

## Deskripsi Proyek
Proyek ini bertujuan untuk menganalisis data Cone Penetration Test (CPT) pada titik B3 dan menghitung penurunan elastis tiang berdasarkan parameter tanah dan tiang yang digunakan.

## Struktur Folder
- `data/`: Berisi data CPT dalam format CSV.
- `notebook/`: Berisi kode program dan analisis dalam Jupyter Notebook.
- `output/`: Berisi hasil grafik analisis.

## Metode Analisis
1. Membaca dan memeriksa data CPT.
2. Memodifikasi nilai tahanan konus (qc) berdasarkan NIM.
3. Mengestimasi modulus elastisitas tanah.
4. Menghitung penurunan elastis batang tiang (S1).
5. Menghitung penurunan elastis ujung tiang (S2).
6. Menghitung penurunan akibat transfer beban selimut tiang (S3).
7. Menyajikan kurva hubungan beban dan penurunan elastis tiang.

## Catatan
Beberapa parameter tanah dan tiang menggunakan asumsi umum karena tidak ditentukan dalam soal. Asumsi tersebut perlu dicantumkan saat menginterpretasikan hasil analisis.

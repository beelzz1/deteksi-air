# Deteksi Tingkat Kekeruhan Air (Offline Training 4 Kelas)

Aplikasi deteksi kekeruhan air berbasis **Pengolahan Citra Digital** dan **Transfer Learning Lokal (MobileNetV2 + MLP)** yang berjalan **100% offline** tanpa API eksternal.

## Kelas Deteksi
1. `bukan_air` — Otomatis menolak gambar non-air dan meminta gambar sampel air yang benar.
2. `air_jernih` — Air Jernih.
3. `keruh` — Keruh.
4. `sangat_keruh` — Sangat Keruh.

## Tahapan Pengolahan Citra
1. Resize standar `224x224` & Restorasi noise (`Median Filter 3x3` + `Gaussian Filter 3x3`).
2. Crop area tengah wadah (`ROI`).
3. Konversi ruang warna (`Grayscale`, `HSV`, `CIE LAB`), peningkatan kontras `CLAHE`, deteksi tepi `Sobel` & `Laplacian`, serta tekstur `GLCM` (25 fitur pengolahan citra).
4. Penggabungan dengan ciri visual `MobileNetV2` dan klasifikasi probabilistik 4 kelas beserta *rejection threshold*.

## Menjalankan Aplikasi
```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```

## Melatih Ulang Model (Jika Menambah Foto Sendiri)
Tambahkan foto Anda ke folder `data/dataset/{bukan_air,air_jernih,keruh,sangat_keruh}` lalu jalankan:
```powershell
.\.venv\Scripts\python.exe -m src.train
```
"# deteksi-air" 
"# deteksi-air" 

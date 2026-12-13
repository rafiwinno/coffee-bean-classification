# Klasifikasi Mutu Biji Kopi Arabika Hijau dengan Transfer Learning

Mengklasifikasikan biji kopi Arabika hijau (belum disangrai) ke dalam empat kelas mutu (**premium, defect, peaberry, longberry**) menggunakan *transfer learning*, dilengkapi demo web untuk mencoba model.

> **Status:** 🚧 Dalam pengerjaan — tahap eksplorasi data (EDA)

## Latar Belakang

Penyortiran biji kopi masih banyak dilakukan secara manual. Prosesnya lambat, rawan salah karena kelelahan, dan hasilnya tidak konsisten antar penyortir. Project ini mengeksplorasi seberapa baik *deep learning* berbasis citra dapat mengotomatiskan klasifikasi biji kopi hijau, sekaligus memahami *alasan* di balik keputusan model.

### Kelas

| Kelas     | Keterangan                                                         |
| --------- | ------------------------------------------------------------------ |
| premium   | Biji normal berkualitas baik                                       |
| defect    | Biji cacat (pecah, berlubang karena hama, berjamur, dan lain-lain) |
| peaberry  | Biji tunggal berbentuk bulat (hanya satu biji tumbuh dalam buah)   |
| longberry | Biji berbentuk panjang/lonjong                                     |

## Dataset

Project ini menggunakan dataset **USK-Coffee** dari Universitas Syiah Kuala:

- 8.000 gambar biji kopi Arabika hijau, 4 kelas seimbang
- Per kelas: 1.200 train / 400 validasi / 400 test
- Lisensi: **CC BY-NC-SA 4.0** (non-komersial, wajib mencantumkan sumber)

Dataset **tidak disertakan** di repositori ini. Unduh dari [Roboflow Universe](https://universe.roboflow.com/norak/usk-coffe-qiph1) dalam format klasifikasi (*Folder Structure*), lalu letakkan di folder `data/`.

**Sitasi:**
> A. Febriana, K. Muchtar, R. Dawood, and C.-Y. Lin, "USK-COFFEE Dataset: A Multi-class Green Arabica Coffee Bean Dataset for Deep Learning," *2022 IEEE International Conference on Cybernetics and Computational Intelligence (CyberneticsCom)*, 2022, pp. 469–473. doi: [10.1109/CyberneticsCom55287.2022.9865489](https://doi.org/10.1109/CyberneticsCom55287.2022.9865489)

## Pendekatan

1. **Eksplorasi data (EDA):** keseimbangan kelas, properti gambar, file rusak, segmentasi biji untuk mengukur bentuk/ukuran/warna, risiko *shortcut* dari latar belakang, kemiripan antar split, dan pengecekan duplikat (*data leakage*).
2. **Baseline:** MobileNetV3 dengan bobot ImageNet yang dibekukan (*feature extraction*).
3. **Eksperimen terkontrol:** membandingkan arsitektur (MobileNetV3, EfficientNet, ResNet50), *feature extraction* vs *fine-tuning*, serta augmentasi data, dengan mengubah satu faktor per eksperimen.
4. **Evaluasi:** akurasi, precision / recall / F1 per kelas (dengan penekanan pada recall kelas *defect*), dan confusion matrix.
5. **Explainability & error analysis:** Grad-CAM untuk melihat bagian gambar yang diperhatikan model, serta analisis gambar yang salah diklasifikasi.
6. **Uji dunia nyata:** evaluasi pada foto biji kopi hijau yang saya ambil sendiri dengan ponsel, untuk mengukur *domain shift*.
7. **Deployment:** demo web (Gradio terlebih dahulu, lalu FastAPI + React).

Sebagai pembanding, penelitian sebelumnya melaporkan akurasi sekitar **84,75%** pada USK-Coffee menggunakan Swin Transformer.

## Struktur Project

```
coffee-bean-classification/
├── data/              # dataset (tidak di-commit, lihat bagian Dataset)
├── notebooks/
│   └── 01-eda.ipynb   # eksplorasi data
├── requirements.txt
└── README.md
```

## Cara Menjalankan

Notebook dapat dijalankan di **Kaggle** atau **Google Colab** (GPU gratis), maupun secara lokal.

1. Unduh USK-Coffee dari Roboflow dalam format *Folder Structure*.
2. Pilih tempat menjalankan:
   - **Kaggle:** unggah ZIP sebagai Kaggle Dataset (private), lalu tambahkan ke notebook. Folder dataset akan terdeteksi otomatis.
   - **Colab:** simpan ZIP di Google Drive dan isi `COLAB_ZIP_PATH` di sel konfigurasi notebook.
   - **Lokal:** ekstrak ke `data/usk-coffee/` lalu pasang dependensi:
     ```bash
     pip install -r requirements.txt
     ```
3. Buka `notebooks/01-eda.ipynb` dan jalankan semua sel.

> Sejak versi 2.11, TensorFlow tidak mendukung GPU di Windows native. Gunakan Kaggle, Colab, atau WSL2 untuk training dengan GPU.

## Roadmap

- [ ] **V1:** EDA, baseline, perbandingan arsitektur, error analysis, Grad-CAM, demo Gradio
- [ ] **V2:** Evaluasi pada foto dunia nyata (*domain shift*), demo FastAPI + React
- [ ] **V3:** Deteksi banyak biji dalam satu gambar (YOLO) dan estimasi persentase biji cacat

## Teknologi

Python · TensorFlow / Keras · scikit-learn · SciPy · Gradio · FastAPI · React · Docker

## Lisensi

- Kode dan dokumentasi: [Lisensi MIT](LICENSE)
- Dataset USK-Coffee: CC BY-NC-SA 4.0, milik para pembuatnya (tidak disertakan di repositori ini)

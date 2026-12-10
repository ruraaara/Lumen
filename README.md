<div align="center">

# 🌃 Lumen
### Estimasi Garis Kemiskinan Kabupaten/Kota dari Cahaya Malam Satelit

*Seberapa jauh cahaya lampu malam yang terlihat dari luar angkasa bisa menggambarkan kemiskinan di daerah?*

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-4285F4?logo=google&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)

**[🌐 Lihat Dashboard](https://ruraaara.github.io/Lumen/)** <!-- aktifkan GitHub Pages dulu, lihat PANDUAN -->

</div>

---

## 📌 Latar Belakang

Data kemiskinan resmi tingkat kabupaten/kota terbit dengan jeda waktu dan butuh survei yang mahal. Citra satelit **cahaya malam (night light)** tersedia rutin dan gratis, dan sering dipakai sebagai *proxy* aktivitas ekonomi.

Lumen menguji seberapa baik night light, ditambah tutupan lahan dan indikator sosial, bisa **mengestimasi garis kemiskinan** tiap kabupaten/kota, lalu memetakan **di mana estimasinya meleset** dan kenapa.

> 🏆 Dibuat untuk lomba ASEC. <!-- ✏️ tambahkan hasil/juara kalau ada -->

## ❓ Pertanyaan

1. Apakah night light bisa mengestimasi garis kemiskinan kabupaten/kota lebih baik daripada sekadar rata-rata provinsi?
2. Wilayah mana yang estimasinya **under-estimate** atau **over-estimate**, dan polanya seperti apa?

## 🗂️ Data

| Sumber | Variabel |
|---|---|
| **VIIRS night light** | Rata-rata intensitas cahaya malam per kabupaten/kota |
| **ESA WorldCover v200** | Proporsi tutupan lahan: pohon, semak, rumput, pertanian, terbangun, lahan kosong, air, mangrove |
| **Statistik resmi** | Garis kemiskinan, IPM, akses air minum |
| **GADM 4.1** | Batas administrasi kabupaten/kota |

Night light dan tutupan lahan dihitung dengan **zonal statistics di Google Earth Engine**. Nama wilayah dari berbagai sumber dicocokkan dengan *fuzzy matching* (`rapidfuzz`).

## 🔧 Metode

- Membandingkan **OLS**, **Ridge**, **Random Forest**, **Gradient Boosting**, dan **Mixed Linear Model**
- Evaluasi dengan **validasi silang** (K-Fold / Leave-One-Out); metrik utama **RRMSE** (*relative root mean squared error*)
- Tiga pendekatan dibandingkan:
  1. **Baseline**: rata-rata provinsi
  2. **Night light saja**: OLS dengan night light sebagai satu-satunya prediktor
  3. **Multivariat (gaya SAE)**: OLS dengan IPM, akses air, tutupan lahan, dan night light
- Selisih estimasi dan nilai asli diubah menjadi **z-score residual**: |z| ≤ 1 dianggap *sesuai*, di luar itu *under-* atau *over-estimate*

## 💡 Hasil

| Pendekatan | RRMSE |
|---|---|
| Baseline rata-rata provinsi | 15,62% |
| Night light saja | 14,11% |
| **Multivariat** (IPM + akses air + tutupan lahan + night light) | **13,24%** |

- **488 dari 494** kabupaten/kota berhasil dievaluasi
- **358** wilayah estimasinya sesuai, **73** under-estimate, **57** over-estimate
- Under-estimate paling ekstrem banyak ditemukan di **Papua** dan **Kepulauan Bangka Belitung**: wilayah yang garis kemiskinannya tinggi tetapi tidak tercermin dari cahaya malamnya

## 🖥️ Dashboard

<!-- ✏️ taruh screenshot peta di sini, misalnya: ![Dashboard Lumen](assets/dashboard.png) -->

- **Peta interaktif** kabupaten/kota berwarna sesuai kategori (sesuai / under / over-estimate)
- Klik wilayah untuk melihat garis kemiskinan asli, nilai night light, prediksi, dan z-score residual
- Perbandingan RRMSE antar metode
- Daftar 10 wilayah dengan selisih paling ekstrem

## 📁 Struktur Folder

```
Lumen/
├── index.html          # dashboard peta (Leaflet), data sudah tertanam
├── Dasboard.ipynb      # menyusun data GeoJSON untuk dashboard
└── datacleaning/
    ├── lumen_zonal_statistics_viirs_landcover.ipynb   # zonal statistics di Google Earth Engine
    └── Clean_data_tabel_dan_coba_model(4).ipynb       # pembersihan data, pemodelan & validasi
```

## 🚀 Cara Menjalankan

**Dashboard:** buka `index.html` di browser.

**Notebook:** dijalankan di Google Colab. Zonal statistics membutuhkan akun Google Earth Engine; data tabel dibaca dari Google Drive (tidak disertakan di repo).

## 👥 Tim

<!-- ✏️ isi nama anggota tim dan peran masing-masing -->

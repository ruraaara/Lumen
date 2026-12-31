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
  2. **Night light + provinsi**: OLS dengan night light dan provinsi
  3. **Model gabungan (gaya SAE)**: OLS dengan IPM, akses air, tutupan lahan, night light, dan provinsi
- Sebagai pembanding di peta, ada juga **night light saja**: OLS dengan night light sebagai satu-satunya prediktor, tanpa provinsi
- Selisih estimasi dihitung sebagai **persen dari garis kemiskinan asli**: meleset ≤10% dianggap *pas*, di luar itu *terlalu rendah* atau *terlalu tinggi*. Batasnya sama untuk semua model, jadi petanya bisa dibandingkan

## 💡 Hasil

| Pendekatan | RRMSE |
|---|---|
| Night light saja | 21,52% |
| Baseline rata-rata provinsi (tanpa validasi silang) | 15,62% |
| Night light + provinsi | 14,11% |
| **Model gabungan** (IPM + akses air + tutupan lahan + night light + provinsi) | **13,24%** |

- Night light saja **kalah** dari rata-rata provinsi. Night light baru unggul setelah digabung dengan provinsi dan indikator lain
- Di peta, rata-rata estimasi meleset **16,6%** dengan night light saja dan **8,8%** dengan model gabungan
- Dengan model gabungan, **311 dari 486** kabupaten/kota meleset paling banyak 10%, **74** terlalu rendah, dan **101** terlalu tinggi
- Di provinsi-provinsi Papua, wilayah yang meleset lebih dari 20% turun dari **23** menjadi **6** dari 38. Kota Jayapura masih meleset 25%
- Estimasi di peta berasal dari model yang dilatih di semua wilayah, jadi ukuran akurasinya tetap RRMSE validasi silang di tabel

## 🖥️ Dashboard

<!-- ✏️ taruh screenshot peta di sini, misalnya: ![Dashboard Lumen](assets/dashboard.png) -->

- **Peta interaktif** kabupaten/kota berwarna sesuai arah dan besar melesetnya
- Tombol untuk membandingkan **model gabungan** dan **night light saja**
- Kotak cari kabupaten/kota
- Klik wilayah untuk melihat garis kemiskinan asli dan estimasi kedua model
- Perbandingan RRMSE antar metode
- Daftar 10 wilayah yang paling meleset, bisa diklik untuk melihatnya di peta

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


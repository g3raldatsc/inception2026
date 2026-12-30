# IHSG Early Warning

Sistem peringatan dini volatilitas Indeks Harga Saham Gabungan (IHSG) berbasis machine learning yang dapat dijelaskan (Explainable AI).

Proyek ini dibuat untuk Data Science Competition INCEPTION 2026, yang diselenggarakan oleh Himpunan Mahasiswa Informatika (HIMATIFA), Fakultas Ilmu Komputer, UPN Veteran Jawa Timur.

## Tujuan

Memprediksi realized volatility IHSG untuk 5 hari kerja ke depan, lalu menerjemahkan prediksinya menjadi level peringatan Hijau, Kuning, atau Merah.

![Sistem peringatan dini pada data uji](xLain-Lain/img/e_9.png)

## Data dan Pendekatan

- **Data:** data harian 2010-2026 berisi IHSG, USD/IDR, S&P 500, VIX, minyak, emas, CPI, BI Rate, dan suku bunga AS.
- **Alur kerja:** CRISP-DM.
- **Model:** LightGBM (rata-rata 5 seed) dengan target skala log dan kendala monoton.
- **Anti-leakage:** pemisahan kronologis dengan purge gap, validasi walk-forward, praproses hanya di-fit pada data latih, dan pengujian bahwa fitur hari t tidak memakai data t+1.
- **XAI:** SHAP untuk penjelasan global, lokal, dan analisis kesalahan.

## Fitur Utama

| Fitur | Nama | Makna |
| --- | --- | --- |
| X1 `vrp_z126` | Fear Gap | Posisi rasio VIX terhadap volatilitas IHSG dibanding 126 hari terakhir |
| X2 `usd_z5` | Rupiah Shock | Besarnya perubahan kurs 5 hari relatif terhadap volatilitasnya |
| X3 `dd60_vol` | Drawdown-Vol | Kedalaman penurunan IHSG dari puncak 60 hari relatif terhadap volatilitasnya |

Model final juga memakai volatilitas IHSG 5, 22, dan 66 hari serta return IHSG 22 hari.

## Hasil

RMSE (semakin kecil semakin baik):

| Model | Validasi walk-forward 2016-2022 | Holdout 2023-2024 |
| --- | --- | --- |
| **LightGBM (final)** | **0,00407** | **0,00311** |
| HAR | 0,00472 | 0,00323 |
| GJR-GARCH | 0,00452 | 0,00371 |
| Baseline naif | 0,00556 | 0,00403 |

Dibanding baseline naif, RMSE turun 26,8% pada validasi dan 22,9% pada holdout.

Untuk level Merah pada validasi, presisinya 74% dan recall 30%: alarm cukup dapat dipercaya, tetapi banyak kejadian volatilitas tinggi yang tidak mencapai level Merah.

![Kontribusi fitur menurut SHAP](xLain-Lain/img/e_3.png)

## Keterbatasan

- Data uji 2025-2026 tidak memiliki nilai aktual, sehingga akurasinya tidak dapat diukur.
- Model cenderung meremehkan puncak volatilitas, terutama pada kejutan saat pasar sebelumnya tenang.
- Keunggulan atas model HAR lebih kecil dibanding atas baseline naif.

## Struktur Repositori

| Folder | Isi |
| --- | --- |
| `Notebook/` | Lima tahap: business understanding, data understanding, data preparation, modeling, evaluation |
| `Model/` | Model final dan parameter terbaik |
| `Catatan/` | Catatan keputusan, uji hipotesis, dan ringkasan hasil |
| `xLain-Lain/img/` | Visualisasi |

## Tim

![Logo DCT](xLain-Lain/img/0_logo_dct.png)

"apa ya namanya, bingung juga" part of Daigaku Coffee Time
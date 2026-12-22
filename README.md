# Toko Al-Hidayah — Sistem Absensi & Evaluasi Kedisiplinan Pegawai (SAW)

Aplikasi web untuk pencatatan absensi harian dan evaluasi kedisiplinan pegawai di **Toko Al-Hidayah** menggunakan metode **Simple Additive Weighting (SAW)** berbasis **Laravel 11** dan **MySQL**.

## Demo
- **Tampilan Demo (Front-end):** https://lanoy6.github.io/Toko_al-hidayah_saw/

> *Catatan: Demo di GitHub Pages menampilkan simulasi antarmuka (front-end). Untuk fitur penuh dengan database MySQL, jalankan proyek Laravel ini secara lokal.*

## Fitur Utama
- **Dashboard:** Ringkasan total pegawai, hadir hari ini, jumlah kriteria, pegawai terbaik, Top 3 kedisiplinan, dan log absensi terbaru.
- **Absensi Harian:** Pencatatan kehadiran (*Hadir Tepat Waktu*, *Terlambat*, *Izin / Sakit*, *Alpha*).
- **Data Pegawai & Nilai (Matriks Keputusan X):** Kelola data pegawai lintas jabatan beserta nilai kriteria C1–C4.
- **Kriteria & Bobot SAW (W):** Pengaturan bobot kriteria dengan validasi total bobot wajib `1.00` (100%).
- **Perhitungan & Ranking SAW:** Normalisasi otomatis (*Benefit* & *Cost*), perhitungan nilai preferensi ($V_i$), pemeringkatan, predikat kedisiplinan, dan cetak laporan.

## Kriteria & Bobot Default
| Kode | Kriteria | Atribut | Bobot |
| :--- | :--- | :--- | :--- |
| **C1** | Kehadiran (%) | Benefit | `0.30` (30%) |
| **C2** | Jumlah Terlambat (Kali) | Cost | `0.25` (25%) |
| **C3** | Kepatuhan SOP (1–100) | Benefit | `0.25` (25%) |
| **C4** | Sikap & Etika Kerja (1–100) | Benefit | `0.20` (20%) |

## Rumus Metode SAW
- **Normalisasi Benefit:** $R_{ij} = \frac{X_{ij}}{\max(X_j)}$
- **Normalisasi Cost:** $R_{ij} = \frac{\min(X_j)}{X_{ij}}$
- **Nilai Preferensi:** $V_i = \sum (W_j \times R_{ij})$

## Cara Instalasi Lokal
1. **Clone repositori**
   ```bash
   git clone [https://github.com/lanoy6/Toko_al-hidayah_saw.git](https://github.com/lanoy6/Toko_al-hidayah_saw.git)
   cd Toko_al-hidayah_saw
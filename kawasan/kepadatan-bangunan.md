---
title: Kepadatan Bangunan
parent: Kawasan Kumuh
nav_order: 3
---

# Kepadatan Bangunan

Kartu **Kepadatan Bangunan** muncul di formulir kawasan, halaman detail kawasan, dan menu [Analisis Poligon](../analisis/poligon.html). Kartu ini menghitung otomatis bangunan di dalam poligon setiap kali poligon dibuat atau diubah. Jejak atap bangunan yang terhitung ditampilkan sebagai kotak **kuning** di peta.

![Kartu Kepadatan Bangunan](../assets/img/kepadatan-bangunan.png)

## Angka utama

| Angka | Arti |
|---|---|
| **bangunan** | Jumlah jejak atap bangunan di dalam poligon |
| **±rumah** | Perkiraan jumlah rumah dari luas atap. Atap yang berimpitan dihitung sebagai beberapa rumah; atap kecil (gudang/kios) tidak dihitung. |
| **unit/Ha** | Jumlah bangunan per hektare |
| **tutupan atap** | Persentase luas poligon yang tertutup atap (setara KDB rata-rata) |

## Tingkat kepadatan

Tabel di bawahnya memberi label **Rendah**, **Sedang**, atau **Tinggi**:

| Ukuran | Rendah | Sedang | Tinggi |
|---|---|---|---|
| Kepadatan bangunan | < 80 unit/Ha | 80–100 unit/Ha | > 100 unit/Ha |
| Tutupan bangunan (KDB rata-rata) | < 50% | 50–70% | > 70% |

Ditampilkan juga **Kepadatan rumah (perkiraan)** dan **Rata-rata luas atap**. Ambang yang dipakai tertera di bagian bawah kartu.

## Hal yang perlu diperhatikan

- Data bangunan berasal dari **Microsoft Global ML Building Footprints**, yaitu hasil deteksi mesin dari citra satelit. Di permukiman padat, atap yang berimpitan dapat terbaca sebagai **satu** bangunan.
- Bila muncul peringatan kuning *Rata-rata luas atap … jauh di atas ukuran rumah umumnya*, jumlah unit dan unit/Ha kemungkinan lebih rendah dari kenyataan. **Gunakan tutupan atap sebagai acuan kepadatan.**
- Hasil bersifat **indikatif**. Untuk penilaian resmi Permen PUPR 14/2018, gunakan hitungan lapangan dan bandingkan dengan KDB/KLB di RDTR.
- Bila muncul *Peta hanya menampilkan sebagian bangunan*, perhitungan tetap memakai seluruh bangunan; hanya tampilan di peta yang dibatasi.

| Pesan | Artinya |
|---|---|
| *Gambar polygon untuk melihat analisis kepadatan bangunan.* | Poligon belum dibuat. |
| *Analisis gagal dihitung. Periksa bentuk polygon.* | Bentuk poligon bermasalah; perbaiki atau gambar ulang. |
| *Data jejak bangunan belum diimport.* | Data bangunan belum dipasang di server. Hubungi pengelola teknis aplikasi. |

---
title: Analisis Poligon
parent: Analisis
nav_order: 1
---

# Analisis Poligon
{: .no_toc }

Menu: **Analisis › Analisis Poligon**.

Halaman ini untuk memeriksa sebuah area dengan cepat, misalnya sebelum memutuskan apakah area tersebut perlu didata sebagai kawasan kumuh. **Hasilnya tidak disimpan.** Untuk mencatat area sebagai kawasan, gunakan [Tambah Kawasan](../kawasan/tambah-ubah.html).

<details open markdown="block">
  <summary>Daftar isi</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Langkah penggunaan

1. Di kartu **Area Analisis**, gambar poligon atau persegi, atau klik **Import KML/KMZ/GeoJSON**. Caranya sama dengan [membuat poligon kawasan](../kawasan/tambah-ubah.html#langkah-1--membuat-poligon-batas-kawasan).
2. Kartu **Kepadatan Bangunan** (di bawah peta) dan **Karakteristik Wilayah** (di kanan) terisi otomatis.
3. Ubah poligon kapan saja; semua hasil dihitung ulang.

![Analisis Poligon: area analisis di kiri, Karakteristik Wilayah di kanan](../assets/img/analisis-poligon.png)

{: .tips }
Lapisan bahaya BNPB (banjir, longsor, gempa bumi, letusan gunung api, dan lainnya) dapat ditampilkan dari pengatur lapisan di **kanan atas peta**.

## Kepadatan Bangunan

Sama seperti di formulir kawasan. Lihat [Kepadatan Bangunan](../kawasan/kepadatan-bangunan.html).

## Karakteristik Wilayah

Kartu ini memuat lima kelompok data. Data diambil dari beberapa layanan daring, sehingga muncul bertahap (*Memuat x dari 5 data…*). Bila salah satu gagal dimuat, klik **Coba lagi** pada bagian tersebut (pada contoh di bawah, bagian Potensi Bencana).

![Isi kartu Karakteristik Wilayah](../assets/img/karakteristik-wilayah.png){: style="max-width: 460px" }

### Kesimpulan kesesuaian lahan

Di bagian paling atas tertera **Kesesuaian lahan (indikatif)**:

| Hasil | Arti |
|---|---|
| 🟢 **Sesuai untuk permukiman** | Tidak ditemukan kendala fisik berarti |
| 🟡 **Sesuai bersyarat** | Ada hal yang perlu diperhatikan atau ditangani |
| 🔴 **Kurang sesuai untuk permukiman** | Ada kendala berat |

Di bawahnya tertera **Fungsi kawasan (SK Mentan 837/1980)** beserta skornya: *Kawasan lindung* (skor ≥ 175), *Kawasan penyangga* (125–174), atau *Kawasan budidaya* (< 125).

### Kelompok data

| Bagian | Isi |
|---|---|
| **Topografi & Kemiringan Lereng** | Ketinggian rata-rata, lereng rata-rata dan maksimum, serta sebaran kelas lereng dalam persen |
| **Potensi Bencana** | Daftar jenis bahaya dari data BNPB dengan indeks maksimum dan tingkat (*Tinggi*, *Sedang*, *Rendah*, *Tidak ada*) |
| **Jenis Tanah** | Jenis tanah dominan, tekstur tanah atas (liat/debu/pasir), dan kemungkinan jenis tanah lain. Dapat memerlukan hingga 1 menit. |
| **Sungai & Saluran Air** | Sungai dan saluran air di sekitar poligon |
| **Curah Hujan** | Ringkasan hujan harian 10 tahun: curah hujan tahunan, jumlah hari hujan, intensitas, hujan harian maksimum, tahun terkering/terbasah, dan tabel bulanan |

{: .catatan }
Semua hasil di kartu ini bersifat **indikatif** untuk penapisan awal. Keputusan teknis tetap memerlukan kajian dan pengecekan lapangan.

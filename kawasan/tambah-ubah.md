---
title: Menambah & Mengubah Kawasan
parent: Kawasan Kumuh
nav_order: 2
---

# Menambah & Mengubah Kawasan
{: .no_toc }

Menu: **Data Kawasan › Tambah Kawasan**, atau tombol **Tambah Kawasan** di Dashboard dan daftar kawasan. Hanya untuk **admin** dan **operator**.

<details open markdown="block">
  <summary>Daftar isi</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Susunan formulir

Formulir terdiri dari empat kartu:

| Kartu | Letak | Isi |
|---|---|---|
| **Batas Kawasan** | kiri atas | Peta untuk menggambar atau mengimport poligon |
| **Kepadatan Bangunan** | kiri, di bawah peta | Analisis bangunan otomatis, lihat [Kepadatan Bangunan](kepadatan-bangunan.html) |
| **Penilaian Kekumuhan** | kiri bawah | Isian survei 7 aspek, lihat [Penilaian Kekumuhan](penilaian.html) |
| **Atribut Kawasan** | kanan | Nama, wilayah, sumber data, status, dan catatan |

![Formulir tambah kawasan yang masih kosong](../assets/img/kawasan-tambah.png)

Urutan kerja yang disarankan: **gambar poligon → periksa deteksi wilayah → isi atribut → (bila ada) isi penilaian → Simpan**.

## Langkah 1 — Membuat poligon batas kawasan

Ada tiga cara membuat poligon.

### Cara A: Menggambar poligon

1. Perbesar peta ke lokasi kawasan. Peta dasar default adalah citra satelit; batas desa ditampilkan sebagai acuan.
2. Klik alat **Digitasi Polygon** (ikon segi lima) pada deretan alat di kiri peta. Nama alat muncul saat tetikus diarahkan ke ikonnya.
3. Klik titik-titik sudut kawasan satu per satu di peta.
4. Untuk menutup poligon, klik kembali **titik pertama**, atau klik **Selesai** di samping alat.

Selama menggambar, klik **Hilangkan Vertex Terakhir** untuk membatalkan titik terakhir, atau **Batal** untuk membatalkan gambar.

{: .catatan }
Garis poligon tidak boleh saling memotong. Aplikasi akan menolak titik yang membuat garis bersilangan.

### Cara B: Menggambar persegi

Klik alat **Digitasi Segi Empat**, klik satu sudut di peta, lalu klik sudut seberangnya. Cocok untuk area kajian yang kasar.

### Cara C: Mengimport file

1. Klik **Import KML/KMZ/GeoJSON** di atas peta.
2. Pilih file `.kml`, `.kmz`, `.geojson`, atau `.json`.
3. Poligon akan tampil dan peta otomatis memperbesar ke lokasinya.

Bila file berisi beberapa poligon (mis. beberapa *placemark*), semuanya digabung menjadi satu kawasan multi-poligon. File yang hanya berisi titik atau garis akan ditolak dengan pesan *Tidak ditemukan polygon di dalam file*.

{: .tips }
File KML dari Google Earth dapat langsung diimport. Data Shapefile dapat dikonversi dulu ke GeoJSON di QGIS (*Export → Save Features As → GeoJSON*, CRS EPSG:4326).

### Memperbaiki poligon

Gunakan alat di kiri peta:

| Alat | Fungsi |
|---|---|
| **Edit Layer** | Menggeser titik sudut. Seret titik untuk memindahkan; seret titik bantu di tengah dua sudut untuk menambah titik baru; klik kanan titik untuk menghapusnya. Klik alat ini lagi untuk selesai. |
| **Geser Layer** | Memindahkan seluruh poligon dengan menyeretnya. |
| **Hilangkan Layer** | Klik poligon untuk menghapusnya. |

Tombol **Hapus polygon** di atas peta juga menghapus poligon agar Anda dapat mulai dari awal. Satu kawasan hanya memiliki satu poligon: menggambar poligon baru akan menggantikan yang lama.

![Poligon kawasan (merah) dengan jejak bangunan (kuning); deretan alat ada di kiri peta](../assets/img/kawasan-form.png)

Di bawah peta tertera **Perkiraan luas** dalam hektare. Luas resmi dihitung ulang oleh server saat disimpan.

## Langkah 2 — Memeriksa deteksi wilayah

Setiap kali poligon dibuat atau diubah, aplikasi mencari desa dan kecamatan yang ditumpangi poligon, lalu mengisi kolom **Kecamatan** dan **Desa/Kel.** secara otomatis. Pesan di bawah kedua kolom tersebut menunjukkan hasilnya:

| Pesan | Artinya & tindakan |
|---|---|
| ✅ *Terdeteksi: [Desa], Kec. [Kecamatan] (xx% luas polygon)* | Wilayah sudah terisi otomatis. |
| ⚠ *Polygon melintasi beberapa desa: …* | Poligon terbagi ke lebih dari satu desa; desa dengan porsi terbesar dipilih. **Pertimbangkan memecah poligon per desa.** |
| *Terdeteksi Kec. …; batas desa belum tersedia* | Pilih desa secara manual. |
| *Polygon berada di luar batas desa yang tersedia* | Periksa kembali lokasi poligon, lalu pilih desa secara manual. |
| *Deteksi otomatis aktif setelah batas wilayah diimport* | Batas wilayah belum ada; minta admin mengimport [batas wilayah](../master-wilayah.html#batas-wilayah). |

Anda tetap boleh memilih desa lain secara manual. Bila pilihan Anda berbeda dari hasil deteksi, muncul tautan **Gunakan [nama desa]** untuk kembali ke hasil deteksi.

## Langkah 3 — Mengisi atribut kawasan

Kolom bertanda <span style="color:red">*</span> wajib diisi.

![Kartu Atribut Kawasan dengan hasil deteksi wilayah di bawah kolom desa](../assets/img/kawasan-atribut.png){: style="max-width: 420px" }

| Kolom | Keterangan |
|---|---|
| **Kode** | Hanya tampil saat mengubah. Dibuat otomatis dan tidak dapat diketik. |
| **Nama kawasan** \* | Nama yang mudah dikenali, mis. nama kampung/RW. |
| **Kecamatan** \*, **Desa/Kel.** \* | Biasanya terisi otomatis dari poligon (Langkah 2). |
| **Sumber data** | *Digitasi Citra Satelit*, *Import KML/GeoJSON*, *Survei Lapangan*, *SK Kawasan Kumuh*, atau *Deteksi Otomatis (Kepadatan Bangunan)*. |
| **Sumber citra** | Nama citra yang dipakai saat digitasi. Default: *Esri World Imagery*. |
| **Tanggal citra** | Tanggal perekaman citra (tidak boleh melebihi hari ini). Lihat menu [Perubahan Tutupan Lahan](../analisis/tutupan-lahan.html) untuk mengetahui tanggal citra di suatu lokasi. |
| **Keyakinan** | Seberapa yakin Anda bahwa area ini kumuh: *Tinggi*, *Sedang*, atau *Rendah*. |
| **Status** | *Draft* atau *Indikasi (digitasi citra)*. Status *Terverifikasi*/*Ditolak* hanya diberikan melalui [verifikasi](detail-verifikasi.html). |
| **Tingkat kekumuhan** | *Ringan*, *Sedang*, *Berat*, atau *Belum ditentukan*. **Isi hanya bila sudah ada hasil survei lapangan.** |
| **Catatan** | Keterangan bebas (maks. 5.000 karakter). |

## Langkah 4 — Menyimpan

1. Klik **Simpan** di bagian bawah kartu Atribut Kawasan.
2. Bila berhasil, muncul pesan *Kawasan KMH-… berhasil ditambahkan* dan Anda dibawa ke [halaman detail](detail-verifikasi.html).
3. Bila ada kolom yang salah, kolom tersebut ditandai merah beserta penjelasannya. Perbaiki lalu klik **Simpan** lagi.

Klik **Batal** untuk kembali tanpa menyimpan.

{: .penting }
Aplikasi tidak menyimpan otomatis. Jangan menutup atau memuat ulang halaman sebelum mengklik **Simpan**.

## Mengubah kawasan

1. Buka kawasan dari daftar, lalu klik ✏ **Ubah** (atau tombol **Ubah** di halaman detail).
2. Ubah poligon, atribut, atau penilaian seperti saat menambah.
3. Klik **Simpan**. Semua perubahan tercatat di **Riwayat Perubahan** pada halaman detail.

Siapa yang dapat mengubah:

- **Operator**: hanya kawasan yang ia buat sendiri, dan hanya selama statusnya *Draft* atau *Indikasi*. Bila membuka halaman ubah untuk kawasan lain, muncul pesan *Anda tidak dapat mengubah kawasan ini*.
- **Admin**: semua kawasan. Untuk kawasan yang sudah *Terverifikasi*/*Ditolak*, kolom status terkunci; ubah status melalui verifikasi.

{: .catatan }
Bila desa diganti, muncul keterangan *kode akan diperbarui mengikuti desa baru saat disimpan*.

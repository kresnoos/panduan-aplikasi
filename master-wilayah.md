---
title: Master Wilayah
nav_order: 9
---

# Master Wilayah
{: .no_toc }

Menu **Master Wilayah** berisi data kecamatan, desa/kelurahan, dan batas wilayahnya. Semua peran dapat melihat; hanya **admin** yang dapat menambah, mengubah, menghapus, dan mengimport batas.

Data awal 42 kecamatan beserta desa dan batas wilayah dari Badan Informasi Geospasial (BIG) sudah terpasang. Menu ini hanya perlu dipakai bila ada pemekaran, perubahan kode, atau pembaruan batas.

<details open markdown="block">
  <summary>Daftar isi</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Kecamatan

Menu: **Master Wilayah › Kecamatan**.

![Daftar kecamatan](assets/img/kecamatan.png)

Tabel menampilkan **Kode**, **Nama Kecamatan**, **Jumlah Desa**, dan **Kawasan Kumuh**. Klik angka jumlah desa atau jumlah kawasan untuk membuka daftar terkait yang sudah tersaring. Gunakan kotak **Cari nama atau kode** untuk mencari.

**Menambah atau mengubah (admin)**

1. Klik **Tambah Kecamatan**, atau tombol ✏ **Ubah** pada baris kecamatan.
2. Isi **Kode Kemendagri** (6 digit, mis. `320501`) dan **Nama kecamatan**.
3. Klik **Simpan**.

**Menghapus (admin)**: klik 🗑 **Hapus**, lalu konfirmasi. Kecamatan yang masih memiliki desa tidak dapat dihapus.

## Desa/Kelurahan

Menu: **Master Wilayah › Desa/Kelurahan**.

![Daftar desa/kelurahan](assets/img/desa.png)

Saring menurut kecamatan, atau cari berdasarkan nama/kode. Tabel menampilkan **Kode**, **Nama Desa/Kelurahan**, **Kecamatan**, dan **Kawasan Kumuh** (klik angkanya untuk membuka daftar kawasan desa tersebut).

**Menambah atau mengubah (admin)**

1. Klik **Tambah Desa**, atau tombol ✏ **Ubah** pada baris desa.
2. Pilih **Kecamatan**, isi **Kode Kemendagri** (10 digit, mis. `3205011001`) dan **Nama desa/kelurahan**.
3. Klik **Simpan**.

**Menghapus (admin)**: klik 🗑 **Hapus**, lalu konfirmasi. Desa yang masih memiliki data kawasan kumuh tidak dapat dihapus.

{: .penting }
Kode desa menjadi bagian dari kode kawasan (`KMH-<kode desa>-<urut>`). Pastikan kode sesuai Kemendagri.

## Batas Wilayah

Menu: **Master Wilayah › Batas Wilayah**.

Batas wilayah dipakai untuk **mendeteksi desa/kecamatan secara otomatis** dari poligon kawasan dan untuk memberi peringatan bila poligon melintasi beberapa desa. Batas juga dipakai di peta, statistik kepadatan wilayah, dan cetak peta.

Dua kotak di atas menunjukkan berapa kecamatan dan desa yang sudah memiliki batas (mis. *42 / 42*).

![Halaman Batas Wilayah](assets/img/batas-wilayah.png)

### Mengimport batas (admin)

1. Pilih **Tingkat wilayah**: **Desa/Kelurahan** atau **Kecamatan**.
2. Pilih file batas berformat **GeoJSON**, **KML**, atau **KMZ**. Jumlah fitur yang terbaca akan tertera.
3. Pada **Kolom kode Kemendagri**, biarkan *Deteksi otomatis* atau pilih nama kolom atribut yang berisi kode wilayah. Kode boleh bertitik (mis. `32.05.01.2001`). Fitur tanpa kode yang cocok akan dicocokkan lewat nama bila nama itu unik.
4. Klik **Import batas …**.

### Membaca hasil import

| Angka | Arti |
|---|---|
| **fitur dibaca** | Jumlah bidang di dalam file |
| **batas tersimpan** | Batas yang berhasil dipasang ke wilayah |
| **tidak cocok** | Fitur yang tidak dapat dicocokkan ke kecamatan/desa mana pun; daftarnya ditampilkan beserta atributnya |
| **tidak valid** | Geometri yang ditolak; daftarnya ditampilkan beserta alasannya |

Perbaiki kode atau nama pada file untuk fitur yang tidak cocok, lalu import ulang.

{: .tips }
Sumber batas resmi: BIG atau Kemendagri. Shapefile dapat dikonversi ke GeoJSON dengan QGIS: *Export → Save Features As → GeoJSON*, CRS **EPSG:4326**.

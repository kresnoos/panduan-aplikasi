---
title: Daftar & Ekspor Kawasan
parent: Kawasan Kumuh
nav_order: 1
---

# Daftar & Ekspor Kawasan
{: .no_toc }

Menu: **Data Kawasan › Kawasan Kumuh**.

<details open markdown="block">
  <summary>Daftar isi</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Membaca tabel

![Daftar kawasan dengan penyaring di atas tabel](../assets/img/kawasan-daftar.png)

Tabel **Daftar Kawasan** berisi kolom:

| Kolom | Keterangan |
|---|---|
| **Kode** | Kode unik kawasan, mis. `KMH-3205011001-03` |
| **Nama Kawasan** | Nama kawasan dan nama petugas yang membuatnya (*oleh …*) |
| **Desa / Kecamatan** | Lokasi administrasi kawasan |
| **Luas (Ha)** | Luas resmi yang dihitung server dari poligon |
| **Keyakinan** | Tingkat keyakinan digitasi: tinggi, sedang, atau rendah |
| **Status** | Draft, Indikasi, Terverifikasi, atau Ditolak |
| **Aksi** | Tombol 👁 **Detail**, ✏ **Ubah**, dan 🗑 **Hapus** (sesuai hak akses) |

Data ditampilkan per halaman. Gunakan tombol nomor halaman di bawah tabel untuk berpindah halaman.

## Mencari dan menyaring

Di atas tabel tersedia kotak penyaring:

1. **Cari** — ketik sebagian nama atau kode kawasan.
2. **Status** — pilih satu status, atau *Semua status*.
3. **Kecamatan** — pilih kecamatan.
4. **Desa/Kelurahan** — aktif setelah kecamatan dipilih.
5. Klik **Terapkan**. Klik **Reset** untuk menghapus semua penyaring.

{: .tips }
Penyaring tersimpan di alamat halaman. Anda dapat menyimpan alamat tersebut sebagai *bookmark* atau mengirimkannya ke rekan agar mereka melihat daftar yang sama.

## Mengekspor data

Tombol **Export** (kanan atas tabel) mengunduh data **sesuai penyaring yang sedang aktif**. Pilih format:

![Pilihan format ekspor](../assets/img/kawasan-export.png)

| Format | Kegunaan |
|---|---|
| **Excel (.xlsx)** | Rekap tabel untuk laporan |
| **CSV** | Data mentah untuk diolah aplikasi lain |
| **GeoJSON (QGIS)** | Data spasial untuk QGIS/ArcGIS |
| **KML (Google Earth)** | Dibuka di Google Earth |
| **Shapefile .shp (ZIP)** | Data spasial format Shapefile, dikemas dalam ZIP |

Berkas akan terunduh ke folder unduhan peramban.

{: .tips }
Untuk mengekspor satu kecamatan saja, pilih kecamatannya di penyaring, klik **Terapkan**, lalu **Export**.

{: .catatan }
Bila muncul pesan *Export gagal*, periksa apakah akun Anda memiliki hak ekspor, lalu coba lagi.

## Menghapus kawasan

Hanya **admin** yang dapat menghapus kawasan.

1. Klik tombol 🗑 **Hapus** pada baris kawasan (atau tombol **Hapus** di halaman detail).
2. Periksa nama dan kode pada jendela konfirmasi.
3. Klik **Hapus** untuk menghapus, atau **Batal** untuk membatalkan.

{: .peringatan }
Kawasan yang dihapus tidak lagi tampil di daftar, peta, ekspor, maupun cetakan. Pertimbangkan memberi status **Ditolak** melalui [verifikasi](detail-verifikasi.html) bila kawasan hanya dinilai bukan kumuh, agar jejak keputusannya tetap tersimpan.

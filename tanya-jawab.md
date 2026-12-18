---
title: Tanya Jawab & Kendala
nav_order: 11
---

# Tanya Jawab & Kendala
{: .no_toc }

<details open markdown="block">
  <summary>Daftar isi</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Masuk dan akun

### Saya lupa kata sandi.
Hubungi admin aplikasi. Admin dapat membuatkan kata sandi baru melalui menu [Pengguna](pengguna.html#mengubah-pengguna-dan-mengganti-kata-sandi).

### Menu yang dijelaskan di buku ini tidak ada di layar saya.
Menu disesuaikan dengan peran akun. Misalnya, viewer tidak melihat **Tambah Kawasan**, dan hanya admin yang melihat **Pengguna**. Lihat [tabel hak akses](memulai.html#peran-dan-hak-akses).

### Saya tiba-tiba kembali ke Dashboard saat membuka sebuah tautan.
Halaman tersebut tidak sesuai dengan hak akses akun Anda.

## Data kawasan

### Tombol Ubah tidak muncul untuk kawasan yang saya buat.
Operator hanya dapat mengubah kawasan miliknya selama berstatus *Draft* atau *Indikasi*. Kawasan yang sudah *Terverifikasi* atau *Ditolak* hanya dapat diubah admin.

### Desa tidak terdeteksi otomatis.
Kemungkinan poligon berada di luar batas desa yang tersedia, atau batas desa belum diimport. Pilih desa secara manual, lalu laporkan ke admin agar [batas wilayah](master-wilayah.html#batas-wilayah) diperiksa.

### Poligon saya melintasi dua desa.
Aplikasi memilih desa dengan porsi terbesar. Bila kedua bagian cukup besar, sebaiknya pecah menjadi dua kawasan, satu per desa, agar rekap per desa akurat.

### Luas di formulir berbeda sedikit dengan luas setelah disimpan.
Luas di formulir adalah perkiraan di peramban. Luas resmi dihitung ulang oleh server saat disimpan.

### File KML saya ditolak.
Pastikan file berisi **bidang/poligon**, bukan titik (*placemark* pin) atau garis. Bila dari Shapefile, konversikan dulu ke GeoJSON dengan CRS EPSG:4326.

### Jumlah bangunan dari citra jauh lebih kecil dari kenyataan.
Di permukiman padat, atap yang berimpitan terbaca sebagai satu bangunan. Gunakan **tutupan atap** sebagai acuan kepadatan, dan isi penilaian dari hitungan lapangan. Lihat [Kepadatan Bangunan](kawasan/kepadatan-bangunan.html#hal-yang-perlu-diperhatikan).

### Klasifikasi kekumuhan tidak muncul.
Klasifikasi baru dihitung setelah ke-16 kriteria terisi. Periksa kriteria yang masih bertanda "—", termasuk kolom dasar **Jumlah bangunan** dan **Jumlah KK**.

### Apakah kolom penilaian yang belum disurvei diisi 0?
**Tidak.** Biarkan kosong. Angka 0 berarti sudah disurvei dan tidak ada yang terdampak.

## Peta dan analisis

### Peta kosong atau citra satelit tidak tampil.
Periksa koneksi internet. Peta dasar diambil dari layanan daring. Coba ganti peta dasar di pengatur lapisan kanan atas peta, lalu muat ulang halaman.

### Bagian Jenis Tanah atau Curah Hujan lama sekali.
Data tersebut diambil dari layanan luar dan dapat memerlukan hingga 1 menit. Bila gagal, klik **Coba lagi**.

### Halaman menampilkan pesan "Data … belum diimport".
Data dasar (jejak bangunan atau jumlah KK) belum dipasang di server. Hubungi pengelola teknis aplikasi.

### Setelah aplikasi diperbarui, halaman tidak mau terbuka.
Muat ulang halaman (tekan **F5** atau **Ctrl + R**). Aplikasi biasanya memuat ulang sendiri setelah pembaruan.

## Ekspor dan cetak

### Muncul pesan "Export gagal".
Periksa hak akses akun Anda, lalu coba lagi. Bila masih gagal, hubungi admin.

### Hasil ekspor tidak memuat semua kawasan.
Ekspor mengikuti penyaring yang aktif di daftar kawasan. Klik **Reset** sebelum mengekspor untuk mengambil semua data.

### Kawasan tertentu tidak muncul di peta cetak.
Kawasan berstatus **Ditolak** memang tidak dicetak. Periksa juga apakah kawasan berada di desa/kecamatan yang dipilih.

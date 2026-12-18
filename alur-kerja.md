---
title: Alur Kerja Pendataan
nav_order: 3
---

# Alur Kerja Pendataan

Bab ini menjelaskan perjalanan satu kawasan kumuh di dalam aplikasi, dari pertama kali digambar sampai diputuskan oleh verifikator.

## Status kawasan

Setiap kawasan memiliki satu dari empat status:

| Status | Arti | Tampil di peta publik? |
|---|---|---|
| **Draft** | Baru digambar atau hasil deteksi otomatis, belum diperiksa petugas. Belum tentu kawasan kumuh. | Ya, di lapisan dan daftar terpisah (garis titik-titik). Tidak dihitung sebagai kawasan kumuh. |
| **Indikasi (digitasi citra)** | Hasil interpretasi citra satelit yang sudah diperiksa operator, tetapi belum dicek di lapangan. | Ya (garis putus-putus). |
| **Terverifikasi** | Sudah diperiksa dan diterima verifikator (admin). | Ya (garis tegas). |
| **Ditolak** | Diperiksa verifikator dan dinyatakan bukan kawasan kumuh. | Tidak. |

## Langkah-langkah

```
 Operator                         Operator                     Admin (verifikator)
┌──────────────┐  periksa citra  ┌──────────────┐   survei &   ┌────────────────────┐
│    Draft     │ ──────────────► │   Indikasi   │ ───────────► │  Terverifikasi  ✔  │
└──────────────┘                 └──────────────┘  penilaian   │     atau           │
        │                                │                     │  Ditolak        ✘  │
        └────────────────────────────────┴───────────────────► └────────────────────┘
```

1. **Menggambar kawasan** — Operator membuka [Tambah Kawasan](kawasan/tambah-ubah.html), menggambar atau mengimport poligon, lalu menyimpannya sebagai **Draft**. Aplikasi otomatis mendeteksi desa/kecamatan, menghitung luas, dan menganalisis kepadatan bangunan.
2. **Menetapkan indikasi** — Setelah poligon diperiksa terhadap citra satelit, operator mengubah status menjadi **Indikasi (digitasi citra)**.
3. **Survei dan penilaian** — Hasil survei lapangan diisikan pada bagian [Penilaian Kekumuhan](kawasan/penilaian.html). Aplikasi menghitung skor dan klasifikasi (ringan/sedang/berat) secara otomatis.
4. **Verifikasi** — Admin membuka [detail kawasan](kawasan/detail-verifikasi.html), meninjau data, lalu memilih **Terverifikasi** (beserta tingkat kekumuhan) atau **Ditolak** (wajib dengan catatan).
5. **Pelaporan** — Data yang sudah masuk dapat [diekspor](kawasan/daftar.html#mengekspor-data) dan [dicetak sebagai peta PDF](cetak-peta.html) per kecamatan atau per desa.

{: .penting }
Setelah kawasan **Terverifikasi** atau **Ditolak**, operator tidak dapat lagi mengubahnya. Perubahan selanjutnya hanya dapat dilakukan admin.

## Kode kawasan

Setiap kawasan mendapat kode otomatis dengan pola `KMH-<kode desa>-<nomor urut>`, misalnya `KMH-3205011001-03` untuk kawasan ketiga di desa berkode Kemendagri 3205011001. Bila desa sebuah kawasan diganti saat diubah (selama masih Draft/Indikasi), kodenya ikut diperbarui mengikuti desa baru.

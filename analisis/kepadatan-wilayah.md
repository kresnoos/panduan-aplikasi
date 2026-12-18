---
title: Kepadatan Wilayah
parent: Analisis
nav_order: 2
---

# Kepadatan Wilayah
{: .no_toc }

Menu: **Analisis › Kepadatan Wilayah**.

Halaman ini menyajikan statistik permukiman setiap kecamatan di Kabupaten Garut: luas permukiman, jumlah bangunan, perkiraan jumlah rumah, jumlah KK, dan kawasan kumuh yang tercatat.

<details open markdown="block">
  <summary>Daftar isi</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Kotak ringkasan kabupaten

![Kotak ringkasan di halaman Kepadatan Wilayah](../assets/img/kepadatan-wilayah.png)

| Kotak | Isi |
|---|---|
| **Luas permukiman** | Total luas permukiman dan persentasenya dari luas wilayah |
| **Jumlah bangunan** | Total bangunan, dan berapa yang berada di dalam permukiman |
| **Estimasi jumlah rumah** | Perkiraan dari luas atap |
| **Jumlah KK** | Dari data kependudukan, beserta periodenya; juga KK per rumah dan KK per Ha permukiman |
| **Kepadatan permukiman** | Bangunan per Ha permukiman, rumah per Ha, dan tutupan atap |
| **Kawasan kumuh tercatat** | Jumlah dan luas kawasan kumuh, serta persentasenya dari luas permukiman |

## Peta tematik

1. Pilih ukuran yang ingin ditampilkan di kotak pilihan kanan atas kartu **Peta**, misalnya *Permukiman dari luas wilayah*, *Kepadatan permukiman*, *Tutupan atap di permukiman*, *Jumlah KK*, *KK per rumah*, atau *Kawasan kumuh dari permukiman*.
2. Kecamatan diwarnai biru muda (rendah) sampai biru tua (tinggi) dalam 5 kelas. Legenda di bawah peta menunjukkan rentang nilai tiap kelas.
3. **Klik sebuah kecamatan** di peta atau di tabel untuk:
   - menampilkan **petak permukiman 1 Ha** (oranye) di kecamatan tersebut, dan
   - menampilkan ringkasan angkanya di bawah peta.
4. Klik **×** pada ringkasan untuk menutup pilihan.

![Petak permukiman (oranye) setelah Kecamatan Tarogong Kidul diklik](../assets/img/kepadatan-wilayah-petak.png)

## Tabel per kecamatan

- Klik judul kolom untuk mengurutkan (klik lagi untuk membalik urutan). Mengganti ukuran peta juga mengurutkan tabel menurut ukuran tersebut.
- Baris terakhir berisi total **Kabupaten Garut**.
- Klik **Excel** atau **CSV** di kanan atas tabel untuk mengunduh tabel.

Arti kolom:

| Kolom | Arti |
|---|---|
| **Luas (Ha)** | Luas wilayah kecamatan dari batas administrasi BIG |
| **Bangunan** | Jumlah jejak atap bangunan (cenderung lebih rendah dari kenyataan di area padat) |
| **Est. rumah** | Perkiraan rumah dari luas atap; atap besar dipecah menjadi beberapa rumah, atap kecil tidak dihitung |
| **KK** | Jumlah Kepala Keluarga dari data kependudukan |
| **KK/rumah** | KK ÷ estimasi rumah. Nilai di atas 1 dapat menandakan kekurangan rumah (*backlog*), tetapi juga dapat karena rumah tertutup pohon. Pakai untuk membandingkan antar-kecamatan. |
| **Permukiman (Ha)** | Jumlah petak 100 × 100 m yang tergolong permukiman × luas petak, termasuk pekarangan dan gang |
| **% wilayah** | Luas permukiman ÷ luas wilayah × 100 |
| **Bangunan/Ha permukiman** | Kepadatan di area yang benar-benar dihuni |
| **Tutupan atap** | Luas atap ÷ luas permukiman × 100 (setara KDB rata-rata); **paling andal** untuk membandingkan kepadatan |
| **Kawasan kumuh** | Jumlah dan luas kawasan berstatus draft, indikasi, dan terverifikasi (yang ditolak tidak dihitung) |

Penjelasan lengkap metode dan waktu perhitungan data tertera di bagian **Metode** dan **Keterangan kolom** di halaman tersebut.

{: .catatan }
Bila muncul pesan *Data bangunan belum diimport* atau *Jumlah KK belum diimport*, data dasar belum dipasang di server. Hubungi pengelola teknis aplikasi.

---
title: Penilaian Kekumuhan
parent: Kawasan Kumuh
nav_order: 4
---

# Penilaian Kekumuhan (Permen PUPR 14/2018)
{: .no_toc }

Kartu **Penilaian Kekumuhan** di formulir kawasan dipakai untuk memasukkan hasil survei lapangan. Aplikasi menghitung persentase, skor, total nilai, dan klasifikasi kekumuhan secara otomatis mengikuti Lampiran **Permen PUPR No. 14/PRT/M/2018** (Format Numerik Tabel 2, pembobotan Tabel 3, klasifikasi Tabel 4).

<details open markdown="block">
  <summary>Daftar isi</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

![Contoh pengisian penilaian: total nilai dan klasifikasi di atas, isian per kriteria di bawahnya](../assets/img/penilaian-ringkas.png)

*Angka pada gambar hanya contoh pengisian.*

## Prinsip pengisian

{: .penting }
**Kosongkan kolom yang belum disurvei — jangan diisi 0.** Angka 0 berarti "sudah disurvei dan tidak ada yang terdampak", sedangkan kolom kosong berarti "belum ada data".

- Isi dengan **angka hasil hitungan lapangan**, bukan persentase. Aplikasi yang menghitung persentasenya.
- Penilaian boleh diisi bertahap. Simpan kawasan, lalu lengkapi lain waktu melalui tombol **Ubah**.
- Bila seluruh kolom penilaian dibiarkan kosong, penilaian tidak dibuat.

## Data umum kawasan

| Kolom | Satuan | Keterangan |
|---|---|---|
| **Luas kawasan** | Ha | Otomatis dari poligon, tidak dapat diketik |
| **Jumlah bangunan** | unit | Dasar persentase kriteria berbasis bangunan. Di bawahnya tertera *pembanding citra* (jumlah jejak atap), yang biasanya lebih rendah dari jumlah rumah sebenarnya — tetap isi dari hitungan lapangan. |
| **Jumlah penduduk** | jiwa | |
| **Jumlah KK** | KK | Dasar persentase kriteria berbasis KK |

{: .catatan }
Bila kolom dasar (jumlah bangunan atau jumlah KK) belum diisi, di bawah kriteria terkait muncul pesan *Perlu … untuk menghitung persentase*.

## Tujuh aspek dan 16 kriteria

Setiap baris kriteria menampilkan kolom isian di tengah, lalu **persentase terdampak** dan **skor** di kanan.

| Aspek | Kode | Kriteria | Yang diisi |
|---|---|---|---|
| **1. Kondisi Bangunan Gedung** | 1a | Ketidakteraturan bangunan | Jumlah bangunan tidak teratur (unit) |
| | 1b | Tingkat kepadatan bangunan | Luas kawasan dengan kepadatan tinggi (Ha) |
| | 1c | Ketidaksesuaian dengan persyaratan teknis bangunan | Jumlah bangunan tidak sesuai persyaratan teknis (unit) |
| **2. Kondisi Jalan Lingkungan** | 2a | Jaringan jalan tidak melayani seluruh lingkungan | Panjang jalan ideal & panjang jalan eksisting (m') |
| | 2b | Kualitas permukaan jalan buruk | Panjang jalan dengan permukaan retak dan perubahan bentuk (m') |
| **3. Kondisi Penyediaan Air Minum** | 3a | Akses aman air minum tidak tersedia | Jumlah KK tidak terakses air minum berkualitas |
| | 3b | Kebutuhan air minum minimal tidak terpenuhi | Jumlah KK tidak terpenuhi air minum cukup (60 liter/orang/hari) |
| **4. Kondisi Drainase Lingkungan** | 4a | Drainase tidak tersedia | Panjang drainase ideal & panjang saluran eksisting (m') |
| | 4b | Drainase tidak mampu mengalirkan limpasan (genangan) | Luas kawasan terkena genangan > 30 cm, > 2 jam, > 2x setahun (Ha) |
| | 4c | Kualitas konstruksi drainase buruk | Panjang saluran drainase rusak (m') |
| **5. Kondisi Pengelolaan Air Limbah** | 5a | Sistem air limbah tidak sesuai standar | Jumlah KK tidak terakses sistem air limbah standar |
| | 5b | Sarana-prasarana air limbah tidak sesuai | Jumlah KK dengan sarpras air limbah tidak sesuai standar teknis |
| **6. Kondisi Pengelolaan Persampahan** | 6a | Sarana-prasarana persampahan tidak sesuai | Jumlah KK dengan sarpras pengolahan sampah tidak sesuai |
| | 6b | Sistem persampahan tidak sesuai | Jumlah KK dengan sistem pengolahan sampah tidak sesuai |
| **7. Kondisi Proteksi Kebakaran** | 7a | Prasarana proteksi kebakaran tidak tersedia | Jumlah bangunan tidak terlayani prasarana proteksi kebakaran |
| | 7b | Sarana proteksi kebakaran tidak tersedia | Jumlah bangunan tidak terlayani sarana proteksi kebakaran |

Cara aplikasi menghitung persentase:

- Kriteria berbasis **bangunan** atau **KK**: nilai isian ÷ jumlah bangunan atau jumlah KK.
- Kriteria berbasis **area** (1b, 4b): luas isian ÷ luas kawasan.
- Kriteria **2a** dan **4a**: kekurangan panjang, yaitu (panjang ideal − panjang eksisting) ÷ panjang ideal.
- Kriteria **2b** dan **4c**: panjang rusak ÷ panjang eksisting.

{: .tips }
Untuk kriteria 1b, aplikasi menampilkan *pembanding citra* berupa luas area yang melebihi ambang kepadatan. Data citra cenderung menggabungkan atap yang berimpitan sehingga jarang mencapai ambang; tetap isi dari hitungan lapangan.

## Skor dan klasifikasi

Skor setiap kriteria:

| Persentase terdampak | Skor |
|---|---|
| 76–100% | 5 |
| 51–75% | 3 |
| 25–50% | 1 |
| di bawah 25% | 0 |

Kotak ringkasan di bagian atas kartu menampilkan **Total nilai** (maksimum 80) dan **Klasifikasi**:

| Total nilai | Klasifikasi |
|---|---|
| 60–80 | Kumuh Berat |
| 38–59 | Kumuh Sedang |
| 16–37 | Kumuh Ringan |
| di bawah 16 | Di bawah ambang kumuh ringan |

Klasifikasi baru muncul setelah **ke-16 kriteria terisi**. Sebelum itu tertera *Belum lengkap: x dari 16 kriteria terisi*.

{: .catatan }
Angka di formulir adalah pratinjau. Nilai resmi dihitung ulang oleh server saat kawasan disimpan.

## Legalitas lahan dan informasi survei

| Kolom | Pilihan |
|---|---|
| **Kejelasan status penguasaan lahan** | *Belum diketahui*; *(+) Seluruh lokasi jelas statusnya*; *(−) Sebagian/seluruh lokasi tidak jelas statusnya* |
| **Kesesuaian dengan rencana tata ruang (RTR)** | *Belum diketahui*; *(+) Seluruh lokasi di zona perumahan/permukiman*; *(−) Sebagian/seluruh lokasi bukan zona perumahan/permukiman* |
| **Sumber data** | Teks bebas, mis. *Observasi, Wawancara, Format Isian, Dokumen IMB* |
| **Tanggal survei** | Tanggal pelaksanaan survei |
| **Catatan survei** | Keterangan bebas |

Dari kedua pertanyaan legalitas, halaman detail menampilkan kesimpulan **(+) Status lahan legal** atau **(−) Status lahan tidak legal**.

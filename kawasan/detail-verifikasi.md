---
title: Detail & Verifikasi
parent: Kawasan Kumuh
nav_order: 5
---

# Detail & Verifikasi Kawasan
{: .no_toc }

Buka halaman detail dengan mengklik nama kawasan atau tombol 👁 **Detail** di daftar kawasan.

<details open markdown="block">
  <summary>Daftar isi</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Isi halaman detail

![Halaman detail kawasan](../assets/img/kawasan-detail.png)

**Kolom kiri**

| Kartu | Isi |
|---|---|
| Peta (berjudul kode kawasan) | Poligon kawasan dan jejak bangunan (kuning). Tombol **Ubah** dan **Hapus** tampil sesuai hak akses. |
| **Kepadatan Bangunan** | Lihat [Kepadatan Bangunan](kepadatan-bangunan.html) |
| **Penilaian Kekumuhan** | Total nilai, klasifikasi, legalitas lahan, dan tabel skor per kriteria. Kriteria yang belum diisi bertanda *belum disurvei*. Di bagian bawah tertera tanggal survei, sumber data, dan nama pengisi. Bila belum ada data, tersedia tautan **Isi penilaian**. |
| **Riwayat Perubahan** | Linimasa siapa membuat/mengubah kawasan dan kapan, lengkap dengan nilai lama (dicoret) dan nilai baru untuk setiap kolom yang berubah. |

![Kartu Riwayat Perubahan](../assets/img/riwayat.png)

**Kolom kanan**

| Kartu | Isi |
|---|---|
| **Informasi** | Status, desa, kecamatan, luas (Ha dan m²), titik tengah (koordinat), sumber data, citra dan tanggalnya, keyakinan, tingkat kekumuhan, pembuat, verifikator, catatan, dan catatan verifikator |
| **Verifikasi** | Hanya tampil untuk **admin** |

## Memverifikasi kawasan (admin)

![Kartu Verifikasi](../assets/img/verifikasi.png){: style="max-width: 360px" }

1. Tinjau poligon, kepadatan bangunan, dan hasil penilaian kekumuhan.
2. Di kartu **Verifikasi**, pilih salah satu:
   - **Terverifikasi** — kawasan diterima sebagai kawasan kumuh.
   - **Ditolak** — kawasan dinyatakan bukan kawasan kumuh.
3. Bila memilih **Terverifikasi**, pilih **Tingkat kekumuhan** (*Ringan*, *Sedang*, *Berat*, atau *Belum ditentukan*). Di bawah pilihan ini tertera hasil penilaian Permen PUPR 14/2018 sebagai acuan, mis. *Hasil penilaian: Kumuh Sedang (42/80)*. Bila penilaian belum lengkap, tertera *Penilaian 7 aspek belum lengkap*.
4. Isi **Catatan verifikator**. Catatan **wajib** diisi bila memilih **Ditolak**.
5. Klik **Simpan Verifikasi**. Muncul pesan *Kawasan berhasil diverifikasi* atau *Kawasan ditandai ditolak*.

Nama verifikator dan waktunya tercatat di kartu Informasi.

{: .penting }
Setelah diverifikasi atau ditolak, operator tidak lagi dapat mengubah kawasan tersebut. Admin tetap dapat membuka kartu Verifikasi untuk mengubah keputusan bila diperlukan.

{: .tips }
Sebaiknya tingkat kekumuhan yang dipilih sesuai dengan klasifikasi hasil penilaian. Bila berbeda, jelaskan alasannya di catatan verifikator.

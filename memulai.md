---
title: Memulai
nav_order: 2
---

# Memulai
{: .no_toc }

<details open markdown="block">
  <summary>Daftar isi</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Kebutuhan

- Komputer atau laptop dengan peramban (browser) terbaru: Google Chrome, Microsoft Edge, atau Mozilla Firefox.
- Koneksi internet. Peta dasar (citra satelit) dan beberapa analisis mengambil data dari layanan daring.
- Akun panel admin (email dan kata sandi) dari administrator. Peta publik dapat dibuka tanpa akun.

{: .tips }
Gunakan layar lebar (laptop/monitor) untuk menggambar poligon dan mengisi penilaian. Di ponsel, menu samping disembunyikan dan dibuka dengan tombol **☰** di kiri atas.

## Masuk ke panel admin

1. Buka alamat aplikasi di peramban. Halaman pertama yang tampil adalah **peta publik**.
2. Klik tombol **Masuk** di pojok kanan atas.
3. Isi **Email** dan **Kata sandi** akun Anda.
4. Centang **Ingat saya** bila komputer ini hanya dipakai sendiri, agar tidak perlu masuk ulang.
5. Klik **Masuk**. Anda akan dibawa ke halaman **Dashboard**.

![Halaman masuk](assets/img/login.png)

Bila muncul pesan kesalahan berwarna merah, periksa kembali email dan kata sandi. Bila lupa kata sandi, hubungi administrator untuk dibuatkan kata sandi baru (lihat [Pengguna](pengguna.html)).

{: .catatan }
Bila Anda membuka alamat halaman panel tertentu sebelum masuk, setelah login Anda langsung dibawa ke halaman tersebut.

## Mengenal tampilan panel admin

Tampilan panel terdiri dari tiga bagian:

![Tampilan panel admin: menu samping di kiri, bilah atas, dan isi halaman](assets/img/dashboard.png)

### 1. Menu samping (kiri)

Berisi logo dan semua menu, dikelompokkan menjadi *Ruang Kerja*, *Data Kawasan*, *Analisis*, *Kebencanaan*, *Laporan*, *Master Wilayah*, dan *Pengaturan*. Menu yang tidak sesuai hak akses Anda tidak ditampilkan.

### 2. Bilah atas

- **Lokasi halaman** (mis. *Panel › Kawasan Kumuh*) menunjukkan halaman yang sedang dibuka.
- **Cari menu**: ketik sebagian nama menu (mis. "cetak") lalu tekan **Enter** untuk langsung membukanya. Tekan **Ctrl + K** dari halaman mana pun untuk langsung mengetik di kotak ini. Gunakan tombol panah **↑ ↓** untuk memilih hasil.
  ![Cari menu dengan Ctrl + K](assets/img/cari-menu.png)
- Tombol **Mode gelap / Mode terang** (ikon bulan/matahari) mengganti warna tampilan. Pilihan Anda diingat di komputer ini.

### 3. Profil pengguna (kiri bawah)

Menampilkan nama dan peran Anda. Klik untuk membuka pilihan:

- **Peta publik**: membuka peta publik.
- **Keluar**: mengakhiri sesi.

{: .penting }
Selalu klik **Keluar** setelah selesai bila memakai komputer bersama.

## Peran dan hak akses

Setiap akun memiliki satu peran. Peran menentukan menu dan tombol yang tampil.

| Kemampuan | Admin | Operator | Viewer |
|---|:---:|:---:|:---:|
| Melihat dashboard, daftar & detail kawasan | ✔ | ✔ | ✔ |
| Menu Analisis (poligon, kepadatan wilayah, tutupan lahan) | ✔ | ✔ | ✔ |
| Ekspor data & Cetak Peta | ✔ | ✔ | ✔ |
| Menambah kawasan baru | ✔ | ✔ | — |
| Mengubah kawasan | semua kawasan | hanya milik sendiri, selama berstatus *Draft* atau *Indikasi* | — |
| Menghapus kawasan | ✔ | — | — |
| Memverifikasi (menerima/menolak) kawasan | ✔ | — | — |
| Melihat master wilayah (kecamatan, desa, batas) | ✔ | ✔ | ✔ |
| Mengubah master wilayah & import batas | ✔ | — | — |
| Mengelola pengguna | ✔ | — | — |

Ringkasnya:

- **Admin**: akses penuh, termasuk verifikasi, wilayah, dan pengguna.
- **Operator**: menambah dan mengubah kawasan miliknya sebelum diverifikasi.
- **Viewer**: hanya melihat dan mengekspor data.

{: .catatan }
Bila Anda mencoba membuka halaman yang tidak sesuai hak akses (misalnya dari tautan yang dikirim rekan), aplikasi akan mengembalikan Anda ke Dashboard.

## Mengoperasikan peta

Hampir semua halaman memakai peta interaktif dengan cara kerja yang sama:

| Tindakan | Cara |
|---|---|
| Memperbesar / memperkecil | Gulir roda tetikus, atau tombol **+** / **−** di kiri atas peta |
| Menggeser peta | Klik dan seret |
| Mengganti peta dasar | Arahkan ke ikon lapisan di **kanan atas** peta, lalu pilih **Citra Satelit (Esri)**, **Topografi (Esri)**, atau **OpenStreetMap** |
| Menampilkan lapisan tambahan | Di pengatur lapisan yang sama, centang **Label tempat**, **Batas kecamatan**, **Batas desa**, atau lapisan bahaya BNPB (mis. **Rawan Banjir (BNPB)**, **Rawan Tanah Longsor (BNPB)**) |
| Melihat keterangan kawasan | Klik poligon kawasan; jendela keterangan akan muncul |

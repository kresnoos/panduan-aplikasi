# Buku Panduan Pengguna PETA KUMUH

Folder ini berisi situs buku panduan (Jekyll + tema [Just the Docs](https://just-the-docs.com/)) yang siap diterbitkan di GitHub Pages (`*.github.io`). File ini tidak ikut ditampilkan di situs.

## Menerbitkan ke GitHub Pages

Cara termudah: jadikan folder ini isi sebuah repositori tersendiri.

1. Buat repositori baru di GitHub, mis. `panduan-petakumuh` (Public).
2. Salin **isi** folder `docs/panduan-pengguna/` ke akar repositori tersebut, lalu commit dan push ke cabang `main`.
3. Di repositori: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**
4. Tunggu 1–2 menit. Situs tersedia di `https://<nama-akun>.github.io/panduan-petakumuh/`.

Tidak perlu memasang Ruby/Jekyll: GitHub Pages membangun situs secara otomatis (tema dimuat lewat `remote_theme`).

## Pratinjau lokal (opsional)

Butuh Ruby. Buat `Gemfile` berisi:

```ruby
source "https://rubygems.org"
gem "github-pages", group: :jekyll_plugins
```

lalu jalankan `bundle install` dan `bundle exec jekyll serve`, buka `http://localhost:4000`.

## Menambah tangkapan layar

Simpan gambar di `assets/img/`, lalu sisipkan di halaman:

```markdown
![Formulir tambah kawasan](assets/img/tambah-kawasan.png)
```

Untuk halaman di subfolder (`kawasan/`, `analisis/`), gunakan `../assets/img/...`.

## Struktur

| File | Bab |
|---|---|
| `index.md` | Beranda |
| `memulai.md` | Login, tampilan, peran & hak akses, cara memakai peta |
| `alur-kerja.md` | Status dan alur pendataan kawasan |
| `peta-publik.md` | Peta publik |
| `dashboard.md` | Dashboard |
| `kawasan/` | Daftar & ekspor, tambah & ubah, kepadatan bangunan, penilaian, detail & verifikasi |
| `analisis/` | Analisis poligon, kepadatan wilayah, perubahan tutupan lahan |
| `cetak-peta.md` | Cetak peta PDF |
| `master-wilayah.md` | Kecamatan, desa, batas wilayah |
| `pengguna.md` | Manajemen pengguna |
| `tanya-jawab.md` | Tanya jawab & kendala |
| `istilah.md` | Daftar istilah |

Panduan menu **Kebencanaan › Lahan Relokasi** belum disertakan.

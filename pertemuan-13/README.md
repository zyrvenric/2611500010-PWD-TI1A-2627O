## B.1 Pemeriksaan Artefak Baseline P12
- Direktori sumber: `pertemuan - 12/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Formulir Kontak: Dapat ditampilkan
- Fitur READ: Data kontak berhasil ditampilkan
- Fitur CREATE: Data kontak baru berhasil disimpan
Catatan hasil pemeriksaan:
Aplikasi P12 dapat dijalankan melalui localhost. Data kontak dari tabel `tbl_kontak_nim` berhasil
ditampilkan. Formulir tambah juga dapat digunakan untuk menyimpan data kontak baru.
Status pemeriksaan: Berhasil
Catatan kendala:
[Tidak ada.]

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan
**Lokasi direktori proyek:**
http://localhost/pwd/2627o/ti1a/2611500010-PWD-TI1A-2627O/pertemuan-13/
**Hasil pemeriksaan struktur direktori:**
- `index.php`: [Sesuai]
- `fungsi.php`: [Tersedia]
- `koneksi.php`: [Tersedia]
- `script.js`: [Tersedia]
- `style.css`: [Tersedia]
- `README.md`: [Tersedia]
- `db_pwd_nim.sql`: [Tersedia]
- Direktori `img/` dan berkas `foto - profil.jpg`: [Tersedia]
**Hasil pemeriksaan layanan:**
- Apache: [Berjalan]
- MySQL: [Berjalan]
**Alamat aplikasi P13:**
http://localhost/pwd/2627o/ti1a/2611500010-PWD-TI1A-2627O/pertemuan-13/
**Hasil pengujian aplikasi:**
- Halaman utama: [Dapat diakses]
- Tampilan profil dan navigasi: [Sesuai]
- Formulir Kontak: [Dapat ditampilkan]
- Penyajian data kontak: [Data berhasil ditampilkan]
**Catatan hasil pemeriksaan:**
Direktori P13 telah disiapkan dari salinan direktori P12. Direktori P12 tetap dipertahankan dan tidak diubah. Layanan Apache dan MySQL berjalan melalui Laragon. Aplikasi P13 dapat diakses melalui localhost dan data kontak berhasil ditampilkan.
**Status pemeriksaan:** [Berhasil]
**Catatan kendala:** [Tidak ada]

## B.3 Pemeriksaan Basis Data dan Tabel Kontak
- Nama basis data: db_pwd_2611500010
- Nama tabel: tbl_kontak_2611500010
- Atribut primary key: id
- Tipe data id: INT
- AUTO_INCREMENT: Ya
- Jumlah record saat pemeriksaan: [3]
- Record yang tersedia untuk pengujian: [3]
Hasil pemeriksaan:
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya
Catatan: [Tidak ada kendala.]

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key
**Hasil pemeriksaan tautan Edit:**

| ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
|---|---|---|---|
| 1 | Dipilih | `id=1` | Sesuai |

**Contoh URL yang dihasilkan:**
- Record ID 1: `index.php?id=1#contact`
**Catatan hasil pengujian:**
Tautan Edit berhasil mengirimkan primary key record melalui parameter GET. URL menampilkan `id=1#contact` sesuai dengan ID record yang dipilih. Tampilan halaman diarahkan ke bagian formulir Kontak.
**Status pengujian:** Berhasil
**Catatan kendala:** Tidak ada.

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET
**Hasil pengujian:**
| Parameter ID | Kondisi yang Diuji | Hasil Aktual |
| ------------ | ------------------------ | ------------------------ |
| `1` | Bilangan bulat positif | [Lolos validasi] |
| `abc` | Bukan bilangan bulat | [Ditolak] |
| `0` | Di bawah batas minimal 1 | [Ditolak] |
**Contoh URL yang diuji:**
- ID valid: `index.php?id=1#contact`
- ID tidak valid: `index.php?id=abc#contact`
- ID tidak valid: `index.php?id=0#contact`
**Catatan hasil pengujian:**
Berdasarkan hasil pengujian, ID valid 1 tidak menghasilkan pesan kesalahan validasi. Sementara itu, nilai abc dan 0 ditolak dan aplikasi menampilkan pesan ID data tidak valid.
**Status pengujian:** [Berhasil]
**Catatan kendala:** [Tidak ada.]

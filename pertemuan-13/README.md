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

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement
### 1. Kueri SELECT
Kueri yang digunakan untuk mengambil satu record berdasarkan primary key:
```sql
SELECT * FROM tbl_kontak_2611500010 WHERE id = 1
```
### 2. Penggunaan MySQLi Prepared Statement
- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID menggunakan tipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record dalam bentuk larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement.
### 3. Penanganan Kondisi
| Kondisi | Pesan aplikasi |
| ------------------------- | ---------------------------------------- |
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan. |
| Eksekusi kueri gagal | Kueri pengambilan data gagal dijalankan. |
| Hasil kueri gagal dibaca | Hasil pengambilan data gagal dibaca. |
| Record tidak ditemukan | Data dengan ID tersebut tidak ditemukan. |
| Record ditemukan | Data berhasil ditemukan. |
### 4. Hasil Pengujian
| ID yang Diuji | Kondisi Record | Pesan Aktual | Hasil |
| ------------- | --------------------- | ---------------------------- | --------------------- |
| 1 | Record tersedia | [Data berhasil ditemukan ] | [Sesuai] |
| 10 | Record tidak tersedia | [Data dengan ID tersebut tidak ditemukan.] | [Sesuai] |
### 5. Catatan Hasil Pengujian
Aplikasi berhasil mengambil satu record berdasarkan primary key menggunakan MySQLi prepared statement. Record dengan ID 1 berhasil ditemukan dan menampilkan pesan "Data berhasil ditemukan.". Sementara itu, ID 10 tidak ditemukan dan menampilkan pesan "Data dengan ID tersebut tidak ditemukan.".
**Status pengujian:** [Berhasil]
**Catatan kendala:** [Tidak ada.]

## G.1 Penentuan Sumber Nilai Formulir
**Variabel yang digunakan:**
| Variabel | Fungsi |
| --- | --- |
| `$modeEdit` | Menentukan apakah URL memuat parameter `id` |
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT |
| `$nilaiForm` | Menentukan sumber nilai awal formulir |
| `$oldInput` | Mempertahankan masukan sebelumnya pada formulir tambah |
**Hasil pemeriksaan kode:**
- Kode pengambilan `$oldInput` dari session: Tetap tersedia
- Deklarasi `$modeEdit`: Sesuai
- Deklarasi `$recordDitemukan`: Sesuai
- Penentuan `$nilaiForm`: Sesuai
**Catatan hasil pemeriksaan:**
Kode penentuan sumber nilai formulir telah ditambahkan setelah proses pengambilan data session. Pada mode edit, `$nilaiForm` menggunakan `$dataEdit` jika record ditemukan. Pada kondisi lainnya, `$nilaiForm` menggunakan `$oldInput`.
**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada.

## G. 2 Pengolahan Data Minat untuk Checkbox
**Kode pengolahan:**
```php
$minatForm = $recordDitemukan
? array_map("trim", explode(",", $dataEdit["minat"]))
: ($oldInput["minat"] ?? []);
```
**Hasil pemeriksaan kode:**
- Sumber data mode edit: `$dataEdit["minat"]`
- Pemisah data: koma (`,`)
- Fungsi pemisah teks: `explode()`
- Fungsi penghapus spasi: `array_map("trim", ...)`
- Sumber data mode tambah: `$oldInput["minat"]`
**Contoh perubahan data:**
Data teks: `HTML, CSS`
Hasil larik: `["HTML", "CSS"]`
**Catatan hasil pemeriksaan:**
Deklarasi $minatForm telah ditambahkan tepat setelah deklarasi $nilaiForm. Data minat dari record diubah menjadi larik menggunakan explode() dan array_map("trim", ...). Jika record tidak ditemukan, sumber data menggunakan $oldInput["minat"] atau larik kosong jika tidak tersedia.
**Status pemeriksaan:** [Sesuai]
**Catatan kendala:**
[Tidak ada.]

## G.3 Penerapan Nilai Awal pada Input dan Textarea
**Elemen formulir yang diperbarui:**
| Elemen | Sumber nilai | Pengamanan keluaran |
|---|---|---|
| Nama | `$nilaiForm["nama"]` | `bersihkan()` |
| Email | `$nilaiForm["email"]` | `bersihkan()` |
| Semester | `$nilaiForm["semester"]` | `bersihkan()` |
| Tanggal | `$nilaiForm["tanggal"]` | `bersihkan()` |
| Pesan | `$nilaiForm["pesan"]` | `bersihkan()` |
**Hasil pemeriksaan kode:**
- Input nama: Sesuai
- Input email: Sesuai
- Input semester: Sesuai
- Input tanggal: Sesuai
- Textarea pesan: Sesuai
**Catatan hasil pemeriksaan:**
Kelima elemen formulir telah menggunakan `$nilaiForm` sebagai sumber nilai dan tetap menggunakan `bersihkan()` sebelum nilai ditampilkan ke HTML. Nilai textarea ditampilkan di antara tag pembuka dan penutup.
**Status pemeriksaan:** Sesuai
**Catatan kendala:**
Tidak ada.

## G.4 Pengujian Prefill Radio, Checkbox, dan Select
**Data pilihan pada record yang diuji:**
- ID record: [Isi ID record]
- Jenis pesan: [Pertanyaan/Saran]
- Minat: [HTML/CSS atau pilihan aktual]
- Program studi: [Sistem Informasi/Teknik Informatika]
**Hasil pemeriksaan formulir edit:**
| Elemen | Data pada record | Hasil tampilan |
|---|---|---|
| Radio jenis pesan | [Nilai record] | [Sesuai] |
| Checkbox HTML | [Dipilih] | [Sesuai] |
| Checkbox CSS | [Dipilih] | [Sesuai] |
| Select program studi | [Nilai record] | [Sesuai] |
**Pemeriksaan formulir tambah:**
- Radio jenis pesan: [Sesuai]
- Checkbox minat: [Sesuai]
- Select program studi: [Sesuai]
**Catatan hasil pengujian:**
[Tuliskan hasil aktual pengujian.]
**Status pengujian:** [Berhasil]
**Catatan kendala:**
[Tidak ada.]

## G.5 Pengujian Mode Formulir Tambah dan Edit

| Mode formulir | Hasil pengujian |
|---|---|
| Formulir tambah | Tombol Kirim dan Batal ditampilkan |
| Formulir edit | Tombol Kirim dan Batal disembunyikan |
| Formulir edit | Pesan bahwa penyimpanan perubahan diterapkan pada P14 ditampilkan |

**Status pengujian:** Berhasil

**Catatan kendala:**

Tidak ada.
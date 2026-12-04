1. B1 menyalin artefak p11 ke 12 sebagai baseline
2. B2 memastikan layanan Apache dan MySQL berjalan serta aplikasi P12 dapat diakses melalui localhost
3. B3 Memeriksa Ketersediaan Basis Data dan Tabel Kontak
4. D1 Mengaktifkan Session pada Halaman Utama
5. D2 Pengiriman Data Menggunakan POST
Berkas: index.php
Pemeriksaan:
- Terdapat pemeriksaan `$_SERVER["REQUEST_METHOD"] === "POST"`.
- Terdapat larik `$errors = []`.
- Pemrosesan formulir dilakukan di dalam kondisi POST.
6. D3 Mengambil dan Menormalisasi Data Formulir
Pada tahap ini dilakukan pengambilan data teks dari formulir
menggunakan variabel `$_POST`.

Setiap nilai diperiksa menggunakan fungsi `is_string()`
untuk memastikan data berbentuk teks. Selanjutnya, fungsi
`trim()` digunakan untuk menghilangkan spasi di awal dan
akhir masukan.
7. D4 Menerapkan Validasi Sisi Peladen
Pada tahap ini dilakukan validasi sisi peladen menggunakan PHP untuk memastikan data formulir memenuhi ketentuan sebelum digunakan dalam proses penyimpanan.

Validasi yang diterapkan meliputi:
1. Validasi nama: Nama harus memiliki panjang 3 sampai 50 karakter.
2. Validasi email: Memeriksa format alamat email menggunakan `filter_var()` dengan `FILTER_VALIDATE_EMAIL`.
3. Validasi semester: Semester harus berupa bilangan bulat dalam rentang 1 sampai 14.
4. Validasi tanggal: Memeriksa format tanggal `YYYY-MM-DD` dan memastikan tanggal benar-benar valid menggunakan `checkdate()`.
5. Validasi jenis pesan: Jenis pesan hanya menerima pilihan `pertanyaan` atau `saran`.
6. Validasi program studi: Program studi hanya menerima pilihan `SI` atau `TI`.
7. Validasi pesan: Pesan wajib diisi dan maksimal 300 karakter.

Setiap data yang tidak memenuhi ketentuan akan menambahkan pesan kesalahan ke dalam larik `$errors`.
8. D5 Mengolah Pilihan Checkbox dan Menyiapkan Nilai Data
Pada tahap ini dilakukan pengolahan pilihan checkbox topik yang diminati menggunakan PHP.

Data checkbox diterima melalui `$_POST` sebagai larik. Setiap pilihan diperiksa menggunakan `is_array()`, `foreach`, `is_string()`, dan `in_array()`.

Pilihan yang diperbolehkan hanya:
- HTML
- CSS

Pilihan yang valid disimpan ke dalam `$minatValid`. PHP juga memastikan pengguna memilih minimal satu topik. Jika tidak ada pilihan yang valid, sistem menampilkan pesan:

`Pilih minimal satu topik yang diminati.`

Selanjutnya, pilihan yang valid digabungkan menjadi satu teks menggunakan `implode(", ", $minatValid)`.

Pengujian:
- Memilih HTML: berhasil melewati validasi checkbox.
- Memilih CSS: berhasil melewati validasi checkbox.
- Tidak memilih checkbox: sistem menampilkan pesan kesalahan minimal satu pilihan.

Hasil pengujian menunjukkan bahwa validasi pilihan checkbox berjalan sesuai ketentuan.
9. D6 Menguji Validasi dan Normalisasi Data Formulir
Pada tahap ini dilakukan pengujian untuk memastikan PHP dapat membedakan data formulir yang valid dan tidak valid.

Hasil Pengujian:
| No. | Pengujian | Hasil |
|---|---|---|
| 1 | Mengirim formulir dengan data valid | Tidak muncul pesan kesalahan validasi. |
| 2 | Menggunakan email tidak valid (`ricky@`) | Muncul pesan `Alamat email tidak valid.` |
| 3 | Menggunakan semester di luar rentang (`20`) | Muncul pesan `Semester harus berupa angka 1 sampai 14.` |
| 4 | Menggunakan tanggal tidak valid (`2026-02-30`) | Muncul pesan `Tanggal kunjungan tidak valid.` |
| 5 | Tidak memilih jenis pesan | Browser menampilkan pesan `Pilih jenis pesan.` |
| 6 | Tidak memilih program studi | Browser menampilkan pesan `Pilih program studi.` |

Kesimpulan:
Pengujian menunjukkan bahwa validasi PHP dapat mendeteksi data yang tidak sesuai aturan. Validasi bawaan browser juga mencegah formulir dikirim ketika pilihan wajib belum diisi. Setelah pengujian selesai, atribut `data-validation="contact"` dikembalikan seperti semula agar validasi JavaScript tetap berjalan.
10. E1 Menentukan Kueri INSERT pada Tabel Kontak
Kueri INSERT telah ditambahkan pada `index.php` untuk menyimpan data formulir ke tabel `tbl_kontak_611500010`.
11. E2 Menyiapkan Statement Menggunakan mysqli_prepare()
Pada tahap ini, statement INSERT disiapkan menggunakan fungsi `mysqli_prepare()` pada berkas `index.php`.
12. E3 Mengikat Parameter Menggunakan mysqli_stmt_bind_param()
Pada tahap ini, parameter kueri INSERT diikat menggunakan fungsi `mysqli_stmt_bind_param()` pada berkas `index.php`.
13. E4 Menjalankan Kueri Menggunakan mysqli_stmt_execute()
Pada tahap ini, statement INSERT dijalankan menggunakan fungsi `mysqli_stmt_execute()`.
14. E5 Memeriksa Hasil Eksekusi dan Menutup Statement
Pada tahap ini, statement ditutup menggunakan fungsi `mysqli_stmt_close()` setelah proses eksekusi dan pemeriksaan hasil selesai.
15. E6 Menguji Penyimpanan Data dan Penanganan Kegagalan INSERT
Hasil Pengujian:
1. Apache dan MySQL berhasil dijalankan melalui Laragon.
2. Halaman aplikasi P12 dapat dibuka melalui browser tanpa error PHP.
3. Formulir diisi menggunakan data valid dan checkbox HTML serta CSS dipilih.
4. Setelah formulir dikirim, pesan "Data berhasil disimpan ke database." berhasil ditampilkan.
5. Record baru berhasil ditambahkan ke tabel `tbl_kontak_611500010` melalui phpMyAdmin.
6. Kode penanganan kegagalan `mysqli_stmt_execute()` telah diperiksa. Jika eksekusi gagal, aplikasi menyimpan pesan "Data gagal disimpan ke database." ke session beserta nilai masukan sebelumnya.
7. Pengujian kegagalan INSERT tidak dilakukan dengan merusak struktur database. Penanganannya diperiksa melalui kode.

16. F6 Pengujian PRG, Flash Message, dan Old Input
- Pengiriman form berhasil dan menampilkan pesan sukses.
- Data berhasil tersimpan pada tabel `tbl_kontak_611500010`.
- Reload halaman tidak mengirim ulang data dan jumlah record tetap sama.
- Pengujian validasi PHP menampilkan pesan kesalahan ketika Nama tidak valid.
- Old input berhasil mempertahankan data yang telah diisi pada form.
- Atribut `data-validation` dikembalikan menjadi `contact` setelah pengujian.
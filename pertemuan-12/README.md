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
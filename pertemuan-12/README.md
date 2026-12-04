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
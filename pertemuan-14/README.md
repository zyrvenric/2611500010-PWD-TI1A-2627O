# PWD – Pertemuan 14 (UPDATE II)
## Identitas Pengembangan
- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 14
- Topik: CRUD – UPDATE II: Validasi dan Penyimpanan Perubahan Data
- Direktori pengembangan: `pertemuan - 14/`
- Baseline: Kode final P13
## Ruang Lingkup P14
Pengembangan P14 melanjutkan aplikasi P13 dengan menambahkan proses validasi dan penyimpanan
perubahan data melalui operasi UPDATE pada tabel `tbl_kontak_nim`.
Ruang lingkup pengembangan meliputi:
1. Pemrosesan formulir edit menggunakan metode POST.
2. Validasi primary key dan data masukan di sisi peladen.
3. Normalisasi masukan sebelum penyimpanan.
4. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
5. Penerapan PRG dan flash message berbasis session.
6. Pemertahanan nilai masukan ketika validasi atau UPDATE tidak berhasil.
7. Pengujian UPDATE dan verifikasi hasil melalui READ.
8. Dokumentasi dan pengelolaan perkembangan kode menggunakan Git/GitHub.
Operasi CREATE dan READ dari P13 tetap dipertahankan. Operasi DELETE tidak termasuk dalam pembahasan
P14.
## Catatan Tahapan Pengembangan
**Tahap A – Pendahuluan**
- Posisi P14: Melanjutkan proses UPDATE dari pemilihan data dan formulir edit pada P13.
- Fokus pengembangan: Validasi dan penyimpanan perubahan data.
- Status: Ruang lingkup pengembangan telah dipahami.
- Perubahan kode: Belum dilakukan pada tahap ini.

## B.1 Pemeriksaan Artefak P13
- Direktori sumber: `pertemuan-13/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Fitur READ: Data berhasil ditampilkan
- Formulir edit: Data record berhasil ditampilkan
- Fitur CREATE: Berhasil
**Catatan hasil pemeriksaan:**
Aplikasi P13 berhasil dijalankan melalui Laragon. Tampilan profil dan navigasi dapat diakses dengan baik. Daftar data kontak berhasil ditampilkan melalui fitur READ. Formulir edit berhasil menampilkan data sesuai record yang dipilih. Formulir tambah juga dapat digunakan.
**Status pemeriksaan:** Berhasil
**Catatan kendala:** Tidak ada.

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan
**Lokasi direktori proyek:**
http://localhost/pwd/2627o/ti1a/2611500010-PWD-TI1A-2627O/pertemuan-14/
**Hasil pemeriksaan struktur direktori:**
- `index.php`: [Tersedia]
- `fungsi.php`: [Tersedia]
- `koneksi.php`: [Tersedia]
- `script.js`: [Tersedia]
- `style.css`: [Tersedia]
- `README.md`: [Tersedia]
- `database p13.sql`: [Tersedia]
- Direktori `img/` dan berkas `foto - profil.jpg`: [Tersedia]
**Hasil pemeriksaan layanan:**
- Apache: [Berjalan]
- MySQL: [Berjalan]
**Alamat aplikasi P14:**
http://localhost/pwd/2627o/ti1a/2611500010-PWD-TI1A-2627O/pertemuan-14/
**Hasil pengujian aplikasi:**
- Halaman utama: [Dapat diakses]
- Tampilan profil dan navigasi: [Sesuai]
- Penyajian data kontak: [Data berhasil ditampilkan]
**Catatan hasil pemeriksaan:**
[Direktori pertemuan-14/ telah berhasil disiapkan sebagai lingkungan pengembangan untuk praktikum P14. Berkas utama dan seluruh berkas pendukung tersedia sesuai struktur direktori yang ditentukan. Direktori img/ beserta berkas foto profil juga tersedia.]
**Status pemeriksaan:** [Berhasil]
**Catatan kendala:** ["Tidak ada".]

## B.3 Pemeriksaan Basis Data dan Tabel Kontak
- Nama basis data: `db_pwd_nim`
- Nama tabel: `tbl_kontak_nim`
- Atribut primary key: `id`
- Tipe data `id`: `INT`
- `AUTO_INCREMENT`: [Ya]
- Jumlah record saat pemeriksaan: [3]
- Record yang tersedia untuk pengujian: [3]
**Hasil pemeriksaan:**
- Basis data tersedia: [Ya]
- Tabel kontak tersedia: [Ya]
- Struktur atribut sesuai: [Ya]
- Primary key dan `AUTO_INCREMENT` sesuai: [Ya]
- Record kontak tersedia : [Ya]
**Catatan hasil pemeriksaan:**
[Berdasarkan pemeriksaan pada tab Structure, tabel memiliki atribut id, nama, email, semester, tanggal, jenis_pesan, minat, prodi, dan pesan. Atribut id menggunakan tipe data INT, ditetapkan sebagai PRIMARY KEY, dan menggunakan AUTO_INCREMENT.]
**Status pemeriksaan:** [Berhasil]
**Catatan kendala:** [tidak ada]

## C. Pemahaman Alur Validasi dan Penyimpanan Perubahan Data
Materi yang telah dipelajari:
1. Alur UPDATE tahap kedua.
2. Pengiriman data formulir edit menggunakan POST.
3. Pemeriksaan metode permintaan dan aksi formulir.
4. Validasi primary key sebelum UPDATE.
5. Normalisasi dan validasi data masukan.
6. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
7. Pola Post - Redirect - Get (PRG) dan flash message.
8. Pemertahanan nilai masukan menggunakan session.
9. Verifikasi perubahan melalui operasi READ.
**Hasil pemahaman:**
[Proses UPDATE P14 dimulai dengan mengirim data formulir menggunakan POST, kemudian memeriksa ID dan memvalidasi data yang dimasukkan. Jika data valid, perubahan disimpan ke database menggunakan MySQLi Prepared Statement. Setelah itu, aplikasi melakukan redirect dan menampilkan pesan hasil. Terakhir, perubahan diperiksa kembali menggunakan READ untuk memastikan data berhasil diperbarui.]
**Status pembelajaran:** [Selesai]
**Perubahan kode:** Belum ada. Pembahasan bagian C berfokus pada pemahaman konsep dan alur
pengembangan P14.

## D.2 Mengaktifkan Pengiriman Formulir Edit
- Berkas: `index.php`
- Lokasi perubahan: Elemen pembuka `#contactForm`
- Metode pengiriman: `POST`
- Atribut `onsubmit="return false;"`: [Sudah dihapus/Belum dihapus]
**Hasil pemeriksaan aktual:**
[Atribut onsubmit="return false;" sudah dihapus dari elemen pembuka formulir #contactForm. Formulir edit sekarang dapat mengirim data menggunakan metode POST.]
**Status:** [Selesai]
**Catatan:** Pengiriman formulir telah diaktifkan. Informasi aksi dan primary key akan ditambahkan
pada tahap berikutnya.

## D.3 Menambahkan Aksi Formulir dan Primary Key
- Berkas: `index.php`
- Lokasi penambahan: Setelah elemen pembuka `<form>` dan sebelum `form-feedback`.
- Input tersembunyi `aksi`: Sudah ditambahkan
- Input tersembunyi `id` pada mode edit: Sudah ditambahkan
**Hasil pemeriksaan formulir edit:**
- Nilai `aksi`: `update`
- Nilai `id`: [Isi ID record yang diperiksa]
**Hasil pemeriksaan formulir tambah:**
- Nilai `aksi`: `tambah`
**Status:** Selesai
**Catatan kendala:** Tidak ada.

## D.4 Pemisahan Tombol Formulir Tambah dan Edit
**Hasil pemeriksaan formulir tambah:**
- Tombol Kirim: [Ditampilkan/Tidak ditampilkan]
- Tombol Batal: [Ditampilkan/Tidak ditampilkan]
**Hasil pemeriksaan formulir edit:**
- Tombol Simpan Perubahan: [Ditampilkan/Tidak ditampilkan]
- Tautan Batal: [Ditampilkan/Tidak ditampilkan]
- Tujuan tautan Batal: [Sesuai/Tidak sesuai]
**Hasil pemeriksaan record tidak ditemukan:**
- Tombol pengiriman formulir: [Tidak ditampilkan/Masih ditampilkan]
**Catatan hasil pengujian:**
[Tuliskan hasil aktual pemeriksaan mode tambah dan edit.]
**Status:** [Selesai/Belum selesai]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]

## E.1 Pemeriksaan Metode Permintaan
- Berkas: `index.php`
- Pemeriksaan: `$_SERVER["REQUEST_METHOD"] === "POST"`
- Kondisi pemeriksaan: Tetap tersedia
- Posisi pemeriksaan: Sebelum pemrosesan data formulir.
**Hasil pemeriksaan aktual:**
Pemeriksaan metode POST tetap tersedia pada `index.php` sebelum kode pemrosesan data formulir. Tidak perlu menambahkan pemeriksaan baru.
**Status:** Selesai

## E.2 Pemeriksaan Aksi Formulir
- Berkas: `index.php`
- Variabel aksi: `$aksiForm`
- Nilai yang diizinkan: `tambah` dan `update`
- Pemeriksaan menggunakan: `in_array()`
- Penanganan aksi tidak valid: Session, redirect, dan `exit`.
**Hasil pemeriksaan aktual:**
Kode pemeriksaan aksi sudah ditambahkan di dalam blok POST sebelum pengambilan data formulir. Nilai aksi `tambah` dan `update` sudah disesuaikan dengan hidden input pada formulir.
**Status:** Selesai
**Catatan kendala:** Tidak ada.

## E.3 Validasi Primary Key
- Berkas: `index.php`
- Variabel masukan: `$idInput`
- Variabel hasil validasi: `$idUpdate`
- Sumber nilai: `$_POST["id"]`
- Fungsi validasi: `FILTER_VALIDATE_INT`
- Batas minimum: `1`
- Penanganan primary key tidak valid: Session, redirect, dan `exit`.
**Hasil pemeriksaan aktual:**
Kode validasi primary key ditambahkan setelah pemeriksaan aksi formulir dan sebelum pemrosesan data formulir. Validasi hanya dijalankan untuk aksi `update` dengan batas minimum ID sebesar 1.
**Status:** Selesai

## E.4 Penanganan Aksi dan Primary Key Tidak Valid
**Hasil pemeriksaan aktual:**
Urutan pemeriksaan aksi formulir dan validasi primary key sudah diperiksa. Aksi formulir diperiksa terlebih dahulu, kemudian primary key divalidasi sebelum data formulir diproses.
**Status:** Selesai
**Catatan kendala:** Tidak ada.

## F.1 Pengambilan Data Masukan Formulir
- Berkas: `index.php`
- Sumber data: `$_POST`
- Data teks: nama, email, semester, tanggal, jenis pesan, program studi, dan pesan.
- Data checkbox: `minat`
- Pemeriksaan tipe data: `is_string()` dan `is_array()`
- Pembatasan pilihan checkbox: `HTML` dan `CSS`
**Hasil pemeriksaan aktual:**
Data formulir diambil menggunakan `$_POST`. Data teks diperiksa menggunakan `is_string()` dan `trim()`. Data checkbox diperiksa menggunakan `is_array()` dan hanya menerima pilihan HTML dan CSS.
**Status:** Selesai
**Catatan kendala:** Tidak ada.

## F.2 Normalisasi Data Masukan
- Normalisasi teks: `trim()`
- Pembatasan checkbox: `in_array()` dengan nilai `HTML` dan `CSS`
- Penghapusan duplikasi: `array_unique()`
- Penyusunan ulang indeks: `array_values()`
**Hasil pemeriksaan aktual:**
Data teks dinormalisasi menggunakan `trim()`. Pilihan checkbox dibatasi hanya HTML dan CSS. Pilihan yang sama dihapus menggunakan `array_unique()` dan indeks array disusun ulang menggunakan `array_values()`.
**Status:** Selesai
**Catatan kendala:** Tidak ada.

## F.3 Validasi Data Masukan
Validasi sisi peladen dilakukan untuk memeriksa nama, email, semester, tanggal, jenis pesan, minat, program studi, dan pesan.
**Hasil pemeriksaan aktual:**
- Nama: Sesuai, 3 sampai 50 karakter.
- Email: Sesuai, menggunakan validasi format email.
- Semester: Sesuai, angka 1 sampai 14.
- Tanggal: Sesuai, memeriksa format dan tanggal kalender.
- Jenis pesan: Sesuai, hanya pertanyaan atau saran.
- Minat: Sesuai, minimal satu pilihan HTML atau CSS.
- Program studi: Sesuai, hanya SI atau TI.
- Pesan: Sesuai, wajib diisi dan maksimal 300 karakter.
**Status:** Selesai
**Catatan kendala:** Tidak ada.

## F.4 Menyusun Nilai Masukan untuk Proses UPDATE
- **Berkas:** `index.php`
- **Variabel:** `$oldInput`
- **Status:** Selesai
**Hasil pemeriksaan aktual:**
Data formulir disimpan ke dalam array `$oldInput` agar nilai yang sudah dimasukkan dapat digunakan kembali jika validasi gagal.
**Catatan kendala:** Tidak ada.

## F.5 Menyimpan Pesan Kesalahan dan Input Lama ke Session
- **Berkas:** `index.php`
- **Session:** `form_errors` dan `old_input`
- **Status:** Selesai
**Hasil pemeriksaan aktual:**
Pesan kesalahan dan data formulir disimpan ke session jika validasi gagal. Jika validasi berhasil, proses penyimpanan data dijalankan.
**Catatan kendala:** Tidak ada.

## G.1 Memeriksa Keberadaan Record Berdasarkan Primary Key
- **Berkas:** `index.php`
- **Tabel:** `tbl_kontak_611500010`
- **Status:** Selesai
**Hasil pemeriksaan aktual:**
Pemeriksaan ID dilakukan menggunakan MySQLi Prepared Statement untuk memastikan data yang akan diubah tersedia di database.
**Catatan kendala:** Belum ada.

## G.2 Penyusunan Kueri UPDATE
- **Nama tabel:** `tbl_kontak_611500010`
- **Variabel kueri:** `$sqlUpdate`
- **Jumlah atribut yang diperbarui:** 8
- **Kondisi record:** `WHERE id = ?`
- **Penggabungan pilihan minat:** `implode(", ", $minatValid)`
**Hasil pemeriksaan aktual:**
Kueri UPDATE disusun untuk memperbarui delapan atribut data kontak berdasarkan primary key `id`.
**Status:** Selesai
**Catatan kendala:** Tidak ada.

## G.3 Persiapan Kueri UPDATE
- **Fungsi:** `mysqli_prepare()`
- **Koneksi:** `$koneksi`
- **Kueri:** `$sqlUpdate`
- **Variabel statement:** `$stmtUpdate`
**Hasil pemeriksaan aktual:**
Kueri UPDATE disiapkan menggunakan fungsi `mysqli_prepare()` dengan koneksi database `$koneksi`.
**Status:** Selesai
**Catatan kendala:** Tidak ada.

## G.4 Pengikatan Parameter UPDATE
- Fungsi: `mysqli_stmt_bind_param()`
- Statement: `$stmtUpdate`
- String tipe: `ssisssssi`
- Jumlah parameter: 9
- Primary key: `$idUpdate`
**Hasil pemeriksaan aktual:**
Parameter berhasil disusun untuk mengisi sembilan placeholder pada kueri UPDATE sesuai urutan variabel.
**Status:** Selesai
**Catatan kendala:** Tidak ada.

## G.5 Menjalankan Kueri UPDATE Menggunakan mysqli_stmt_execute()
- Fungsi: `mysqli_stmt_execute()`
- Statement: `$stmtUpdate`
- Pesan berhasil: `$_SESSION["status_validasi"]`
- Pesan gagal: `$_SESSION["form_errors"]`
- Menutup statement: `mysqli_stmt_close()`
**Hasil pemahaman:**
Kueri UPDATE dijalankan setelah parameter diikat. Hasil eksekusi diperiksa untuk mengetahui apakah perubahan data berhasil atau gagal.
**Status:** Selesai
**Catatan kendala:** Belum dilakukan pengujian.

## G.6 Menangani Hasil dan Kegagalan Proses UPDATE
- Fungsi: `mysqli_prepare()`
- Kondisi kegagalan: `if ($stmtUpdate)` bernilai false.
- Pesan kesalahan: `$_SESSION["form_errors"]`
- Menyimpan input sebelumnya: `$_SESSION["old_input"]`
**Hasil pemeriksaan aktual:**
Jika statement UPDATE gagal disiapkan, aplikasi menampilkan pesan kesalahan dan menyimpan kembali nilai masukan sebelumnya.
**Status:** Selesai
**Catatan kendala:** Belum dilakukan pengujian.

## H.1 Memahami Pola PRG
- Metode pengiriman formulir: POST
- Metode setelah redirect: GET
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`
- Penyimpanan pesan sementara: Session
**Hasil pemeriksaan aktual:**
Formulir menggunakan POST, kemudian PHP memproses data dan mengarahkan kembali ke halaman menggunakan header(). Proses dihentikan dengan exit agar halaman dibuka kembali melalui GET.
**Status:** Selesai
**Catatan kendala:** Tidak ada.

## H.2 Penentuan Tujuan Redirect
- Variabel pemeriksaan: `$updateGagal`
- Kondisi: Aksi `update` dan terdapat pesan kesalahan.
- Tujuan ketika UPDATE gagal: `index.php?id={id}#contact`
- Tujuan ketika UPDATE berhasil: `index.php#contact`
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`
**Hasil pemeriksaan aktual:**
Tujuan redirect dibedakan berdasarkan hasil UPDATE. Jika gagal, halaman kembali ke formulir edit dengan ID yang sama. Jika berhasil, halaman kembali ke bagian kontak.
**Status:** Selesai
**Catatan kendala:** Belum dilakukan pengujian.

## H.3 Pemertahanan Konteks Edit
**Hasil pemeriksaan kode:**
- Kondisi kegagalan UPDATE: Sesuai
- Primary key disertakan pada tujuan redirect ketika gagal: Ya
- Tujuan redirect ketika gagal: `index.php?id={id}#contact`
- Tujuan redirect ketika berhasil: `index.php#contact`
**Catatan hasil pemeriksaan:**
Jika UPDATE gagal, pengguna kembali ke formulir edit dengan ID yang sama. Jika berhasil, pengguna kembali ke halaman utama.
**Status:** Selesai

## H.4 Penampilan Flash Message
- Variabel pesan kesalahan: `$errors`
- Variabel pesan keberhasilan: `$statusValidasi`
- Tampilan pesan kesalahan: `form-feedback-error`
- Tampilan pesan keberhasilan: `form-feedback-success`
- Fungsi penanganan keluaran: `bersihkan()`
**Hasil pemeriksaan aktual:**
- Pesan kesalahan ditampilkan jika terdapat kesalahan validasi.
- Pesan keberhasilan ditampilkan jika proses berhasil.
- Pesan diletakkan sebelum formulir Contact.
- Pesan kesalahan memiliki prioritas dibanding pesan keberhasilan.
**Status:** Selesai.

## H.5 Pengelolaan Flash Message dan Session
**Hasil pemeriksaan aktual:**
- Pengambilan `form_errors`: Sesuai
- Pengambilan `status_validasi`: Sesuai
- Pengambilan `old_input`: Sesuai
- Pemeriksaan `hasOldInput`: Belum tersedia (akan ditambahkan pada I.2)
- Pengambilan `blokir_form`: Sesuai
- Penghapusan session setelah diambil: Sesuai
**Status:** Selesai.
**Catatan kendala:** Tidak ada.

## I.1 Penyimpanan Nilai Masukan ke Session
**Hasil pemeriksaan kode:**
- Validasi gagal: Tersedia
- Record tidak ditemukan: Tersedia
- Kueri UPDATE gagal disiapkan: Tersedia
- Eksekusi UPDATE gagal: Tersedia
**Catatan hasil pemeriksaan:**
Nilai masukan disimpan ke dalam session ketika validasi atau proses UPDATE gagal agar data formulir tetap tersedia.
**Status pemeriksaan:** Sesuai
**Catatan kendala:** Tidak ada.

## I.2 Pengambilan Nilai Masukan dari Session
**Hasil pemeriksaan kode:**
- Pengambilan `$oldInput`: Sesuai
- Deklarasi `$hasOldInput`: Sesuai
- Penghapusan `$_SESSION["old_input"]`: Sesuai
- Urutan penempatan kode: Sesuai
**Catatan hasil pemeriksaan:**
Nilai masukan diambil dari session dan diperiksa menggunakan `$hasOldInput` sebelum session dihapus.
**Status pemeriksaan:** Sesuai
**Catatan kendala:** Tidak ada.

## I.3 menentuan Sumber Nilai Formulir
**Hasil pemeriksaan kode:**
- `$nilaiForm` menggunakan `$dataEdit` ketika record ditemukan dan tidak terdapat old input: Sesuai
- `$nilaiForm` menggunakan `$oldInput` ketika old input tersedia: Sesuai
- `$minatForm` menggunakan sumber nilai yang sesuai: Sesuai
**Catatan hasil pemeriksaan:**
Sumber nilai formulir disesuaikan menggunakan `$hasOldInput` agar masukan terakhir tetap ditampilkan ketika proses edit gagal.
**Status pemeriksaan:** Sesuai
**Catatan kendala:** Tidak ada.

## I.4 Pengujian Pemertahanan Nilai Formulir
**Data record yang diuji:**
- ID record: [Isi ID record]
- Nama: [Isi nama record]
**Hasil pengujian:**
| Elemen formulir | Hasil tampilan |
|---|---|
| Nama | Sesuai |
| Email | Sesuai |
| Semester | Sesuai (menampilkan 0) |
| Tanggal | Sesuai |
| Radio jenis pesan | Sesuai |
| Checkbox minat | Sesuai |
| Select program studi | Sesuai |
| Pesan | Sesuai |
**Catatan hasil pengujian:**
Pengujian berhasil. Ketika semester diisi 0, pesan validasi muncul dan semua nilai formulir tetap ditampilkan kembali dalam mode Edit.
**Status pengujian:** Berhasil
**Catatan kendala:** Tidak ada.

## I.5 Pengujian Primary Key dan Record Tidak Ditemukan
**Hasil pengujian primary key tidak valid:**
- ID yang diuji: `abc`
- Pesan kesalahan: Ditampilkan
- Formulir: Diblokir
**Hasil pengujian record tidak ditemukan:**
- ID yang diuji: `999999`
- Pesan kesalahan: Ditampilkan
- Formulir edit: Tidak ditampilkan
- Tombol Simpan Perubahan: Tidak ditampilkan
**Catatan hasil pengujian:**
Pengujian berhasil. ID tidak valid menampilkan pesan kesalahan dan formulir diblokir. ID yang tidak ditemukan juga menampilkan pesan kesalahan tanpa tombol Simpan Perubahan.
**Status pengujian:** Berhasil
**Catatan kendala:** Tidak ada.

## J.1 Memastikan Pemisahan Aksi Formulir
**Hasil pemeriksaan mode tambah:**
- Aksi formulir: `tambah`
- Primary key ID: Tidak dikirim
**Hasil pemeriksaan mode edit:**
- Aksi formulir: `update`
- Primary key ID: Ditampilkan sesuai data yang dipilih
- Hasil: Berhasil
**Hasil pemeriksaan record tidak ditemukan:**
- Input aksi UPDATE: Tidak muncul
- Input ID: Tidak muncul
**Catatan hasil pemeriksaan:**
Pemisahan aksi formulir tambah dan edit sudah berjalan dengan benar. ID hanya dikirim ketika data berhasil ditemukan.
**Status pengujian:** Berhasil
**Catatan kendala:** Tidak ada.

## J.2 Memastikan Formulir Edit Berdasarkan Record
**Hasil pemeriksaan record ditemukan:**
- Data awal formulir: [Ditampilkan/Tidak ditampilkan]
- Tombol Simpan Perubahan: [Ditampilkan/Tidak ditampilkan]
- Tautan Batal: [Ditampilkan/Tidak ditampilkan]
**Hasil pemeriksaan record tidak ditemukan:**
- Pesan data tidak ditemukan: [Ditampilkan/Tidak ditampilkan]
- Tombol pengiriman formulir: [Tidak ditampilkan/Masih ditampilkan]
**Hasil pemeriksaan mode tambah:**
- Tombol Kirim: [Ditampilkan/Tidak ditampilkan]
- Tombol Batal: [Ditampilkan/Tidak ditampilkan]
**Catatan hasil pengujian:**
[Isi sesuai hasil pemeriksaan.]
**Status:** [Selesai/Belum selesai]

## J.3 Menerapkan dan Menguji Kondisi Penampilan Formulir
- Kondisi penampilan: `if (!$blokirForm)`
- Pengujian kondisi normal: Formulir ditampilkan
- Pengujian sementara `$blokirForm = true`: [Formulir disembunyikan/Tidak]
- Setelah perintah sementara dihapus: [Formulir ditampilkan/Tidak]
- Perintah pengujian sementara: Sudah dihapus
**Catatan hasil pengujian:**
[Tuliskan hasil pemeriksaan aktual.]
**Status:** [Selesai/Belum selesai]

## J.4 Memverifikasi Hasil UPDATE melalui READ
**Data record yang diuji:**
- ID record: [Isi ID record]
- Nama sebelum UPDATE: [Isi nama awal]
- Nama setelah UPDATE: [Isi nama hasil perubahan]
**Hasil pengujian:**
- Proses UPDATE: [Berhasil/Belum berhasil]
- Pesan keberhasilan: [Ditampilkan/Tidak ditampilkan]
- Data terbaru pada READ: [Ditampilkan/Tidak ditampilkan]
- Kesesuaian data hasil READ: [Sesuai/Tidak sesuai]
**Catatan hasil pengujian:**
[Tuliskan hasil aktual dan atribut yang berhasil diperbarui.]
**Status:** [Berhasil/Belum berhasil]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]


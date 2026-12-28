# BusKita – Sistem Pemesanan Tiket Bus

BusKita merupakan proyek akhir pembelajaran Teknik Informatika berupa aplikasi pemesanan tiket bus berbasis web. Aplikasi ini membantu pengguna melihat jadwal perjalanan, mencari bus berdasarkan kota asal, kota tujuan, dan tanggal keberangkatan, memilih kursi, serta melihat riwayat pemesanan.

Proyek ini dibuat menggunakan HTML, CSS, dan JavaScript. Penyimpanan data pada versi ini menggunakan `LocalStorage` browser, sedangkan informasi sesi login menggunakan `SessionStorage`.

## A. Fitur Aplikasi

### 1. Pengguna
- Melihat halaman beranda dan informasi jumlah jadwal bus.
- Melakukan pendaftaran akun baru.
- Login dan logout.
- Mencari jadwal berdasarkan kota asal, kota tujuan, dan tanggal keberangkatan.
- Melihat informasi bus, rute, jam keberangkatan, harga, dan jumlah kursi tersedia.
- Memesan tiket dengan memilih nomor kursi yang masih tersedia.
- Mendapatkan kode pesanan.
- Melihat riwayat dan status pesanan pada halaman **Pesanan Saya**.

### 2. Admin
- Login menggunakan akun admin.
- Melihat ringkasan jumlah jadwal, jumlah pesanan, dan total nilai pesanan yang tidak dibatalkan.
- Menambahkan jadwal bus baru.
- Melihat daftar jadwal bus.
- Menghapus jadwal selama belum memiliki transaksi.
- Melihat data pemesanan.
- Mengubah status pesanan menjadi **Dikonfirmasi** atau **Dibatalkan**.

## B. Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| HTML5 | Membuat struktur halaman aplikasi |
| CSS3 | Mengatur tata letak, warna, dan tampilan antarmuka |
| JavaScript | Menangani proses login, pencarian, pemesanan, dan pengelolaan data |
| LocalStorage | Menyimpan data akun, jadwal bus, dan pesanan pada browser |
| SessionStorage | Menyimpan sesi pengguna yang sedang login |

## C. Struktur Folder

```text
BusKita_UPGRIS_HTML_CSS_JS/
├── admin.html
├── beranda.html
├── cari-bus.html
├── daftar.html
├── login.html
├── pesanan-saya.html
├── css/
│   ├── admin.css
│   ├── beranda.css
│   ├── cari-bus.css
│   ├── common.css
│   └── pesanan-saya.css
├── images/
│   └── bus.png
└── js/
    ├── admin.js
        └── app.js
```

# D. Cara Menjalankan Aplikasi

1. Unduh dan ekstrak file proyek BusKita.
2. Buka folder `BusKita_UPGRIS_HTML_CSS_JS` menggunakan Visual Studio Code.
3. Pastikan struktur folder dan file tidak berubah agar tautan CSS, JavaScript, dan gambar tetap berfungsi.
4. Jalankan file `beranda.html` melalui browser. Anda juga dapat menggunakan ekstensi **Live Server** pada Visual Studio Code.
5. Gunakan menu navigasi untuk mencoba fitur aplikasi.

Aplikasi versi ini merupakan aplikasi front-end dan tidak memerlukan instalasi database server atau backend PHP.

## E. Akun Demo

Aplikasi menyediakan akun awal yang dibuat otomatis ketika data belum tersedia di browser.

| Jenis Akun | Email | Password |
|---|---|---|
| Pengguna | `user@buskita.id` | `user123` |
| Admin | `admin@buskita.id` | `admin123` |

Untuk akun admin, buka halaman `login.html`, masukkan email dan password admin. Setelah berhasil login, pengguna akan diarahkan ke `admin.html`.

## F. Alur Penggunaan

1. Pengguna membuka halaman beranda BusKita.
2. Pengguna mendaftar akun atau login.
3. Pengguna membuka menu **Cari Bus**.
4. Pengguna memilih kota asal, kota tujuan, dan tanggal keberangkatan.
5. Sistem menampilkan jadwal yang sesuai dengan pencarian.
6. Pengguna menekan tombol **Pesan** dan memilih kursi yang tersedia.
7. Sistem menyimpan pesanan dan membuat kode pesanan.
8. Pengguna dapat melihat pesanan melalui menu **Pesanan Saya**.
9. Admin dapat mengelola jadwal dan memperbarui status pesanan melalui dashboard admin.

## G. Tujuan Proyek

Proyek BusKita dibuat sebagai penerapan dasar pengembangan aplikasi web menggunakan HTML, CSS, dan JavaScript. Melalui proyek ini, konsep pembuatan antarmuka, pengelolaan data pada browser, autentikasi sederhana, pencarian data, serta proses pemesanan tiket dapat dipelajari dan diterapkan dalam sebuah studi kasus transportasi bus.




**BusKita**  
Proyek Akhir – Teknik Informatika  
Universitas PGRI Semarang

ADIB MUZAKKI 25670056
| RISQI PERMANA PUTRA 25670027

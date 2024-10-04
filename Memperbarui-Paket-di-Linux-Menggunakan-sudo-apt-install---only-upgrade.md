### Wiki: Upgrade `curl` menggunakan `sudo apt install --only-upgrade`

#### Deskripsi
Perintah `sudo apt install --only-upgrade` digunakan untuk memperbarui paket yang sudah diinstal di sistem tanpa menginstal ulang paket yang sama jika sudah ada versi terbarunya. Dalam kasus ini, perintah ini digunakan untuk memperbarui paket `curl`.

`curl` adalah alat baris perintah untuk mentransfer data menggunakan berbagai protokol, seperti HTTP, HTTPS, FTP, dan lainnya. Alat ini sangat populer dan banyak digunakan dalam skrip atau otomatisasi untuk mengambil dan mengirim data antar server.

#### Sintaks Perintah
```
sudo apt install --only-upgrade <nama_paket>
```

#### Contoh Penggunaan
Untuk memperbarui `curl` ke versi terbaru yang tersedia pada repositori sistem, jalankan perintah berikut:
```
sudo apt install --only-upgrade curl
```

#### Penjelasan:
- **sudo**: Menjalankan perintah sebagai pengguna super (root) karena penginstalan paket memerlukan hak akses administratif.
- **apt install**: Perintah `apt` digunakan untuk mengelola paket di distribusi berbasis Debian seperti Ubuntu. Argumen `install` digunakan untuk menginstal atau memperbarui paket.
- **--only-upgrade**: Opsi ini memastikan bahwa hanya paket yang memiliki versi baru yang diperbarui. Jika paket sudah di versi terbaru, perintah ini tidak akan melakukan apa-apa.
- **curl**: Nama paket yang ingin diperbarui, dalam hal ini adalah `curl`.

#### Catatan:
- Pastikan sistem Anda terhubung ke internet untuk dapat mengakses repositori dan memperbarui paket.
- Jika tidak ada pembaruan yang tersedia untuk `curl`, perintah ini tidak akan melakukan perubahan.

#### Langkah-langkah:
1. Buka terminal di sistem Anda.
2. Jalankan perintah `sudo apt update` untuk memperbarui daftar paket.
3. Gunakan perintah `sudo apt install --only-upgrade curl` untuk memperbarui `curl` jika versi yang lebih baru tersedia.


buatkan html dan css dalam satu file html 

Untuk mencari paket-paket yang terkait dengan PHP yang mungkin tersisa di sistem Ubuntu Anda, Anda dapat menggunakan perintah `dpkg -l` (list) dengan filter untuk mencari paket yang mengandung kata "php". Berikut adalah langkah-langkahnya:

1. **Buka terminal** di Ubuntu Anda.

2. **Jalankan perintah berikut**:

   ```bash
   dpkg -l | grep php
   ```

   Perintah ini akan menampilkan daftar semua paket yang mengandung kata "php".

3. **Lihat hasilnya** dan pastikan untuk memeriksa paket-paket yang mungkin masih terinstal atau tersisa setelah mencoba menghapus PHP sebelumnya.

4. Jika Anda menemukan paket-paket yang masih terinstal dan ingin menghapusnya, Anda bisa menggunakan perintah `sudo apt purge <nama_paket>` untuk masing-masing paket yang ingin dihapus.

Misalnya, jika Anda melihat paket `php8.1-cli` masih terinstal:

```bash
sudo apt purge php8.1-cli

```

kalau semua paket php yang terinstall tanpa terkecuali:

```bash 
sudo apt purge --auto-remove '^php.*'

sudo rm -rf /etc/php/
sudo apt autoremove
```

Pastikan untuk memeriksa dengan hati-hati sebelum menghapus paket-paket tersebut untuk menghindari penghapusan yang tidak disengaja dari paket penting lainnya.


***
***
# Untuk menghapus semua versi PHP dan komponennya dari sistem Ubuntu Anda, termasuk file konfigurasi, ikuti langkah-langkah berikut:

Untuk menghapus semua versi PHP dan komponennya dari sistem Ubuntu Anda, termasuk file konfigurasi, ikuti langkah-langkah berikut:

### 1. Purging All PHP Versions

Mulailah dengan menghapus semua paket PHP yang terinstal di sistem Anda. Anda dapat melakukan ini dengan menentukan versi PHP yang ingin Anda hapus, atau secara umum menghapus semua versi yang terinstal.

```bash
sudo apt purge --auto-remove '^php.*'
```

Perintah di atas akan menghapus semua paket yang dimulai dengan `php`, termasuk semua versi yang terinstal dan ekstensi-ekstensinya.

### 2. Menghapus File Konfigurasi PHP

Setelah menghapus paket-paket PHP, hapus juga file konfigurasi PHP untuk membersihkan sepenuhnya.

```bash
sudo rm -rf /etc/php/
```

Ini akan menghapus seluruh direktori konfigurasi PHP beserta subdirektorinya.

### 3. Membersihkan Ketergantungan yang Tidak Diperlukan

Jalankan perintah berikut untuk membersihkan ketergantungan yang tidak lagi dibutuhkan setelah menghapus paket PHP:

```bash
sudo apt autoremove
```

### 4. Verifikasi Penghapusan PHP

Terakhir, verifikasi bahwa PHP telah dihapus dari sistem Anda dengan memeriksa versi PHP:

```bash
php -v
dpkg -l | grep php
```

Jika PHP telah berhasil dihapus, perintah ini seharusnya mengembalikan pesan bahwa PHP tidak terinstal.

Dengan mengikuti langkah-langkah ini, Anda seharusnya dapat menghapus semua versi PHP dan komponennya, serta file konfigurasi dari sistem Ubuntu Anda. Pastikan untuk memeriksa dan mengonfirmasi tindakan Anda dengan hati-hati, terutama saat menghapus file konfigurasi yang tidak dapat dikembalikan.
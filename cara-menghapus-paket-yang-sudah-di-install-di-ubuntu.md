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
# langkah-langkah untuk menginstal dan menguninstall Google Chrome di Ubuntu
Berikut adalah langkah-langkah untuk menginstal dan menguninstall Google Chrome di Ubuntu:

### Cara Menginstal Google Chrome

1. **Unduh Paket Instalasi:**
   - Buka terminal dan gunakan perintah berikut untuk mengunduh Google Chrome (paket `.deb`):
     ```bash
     wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
     ```

2. **Instal Google Chrome:**
   - Setelah mengunduh, instal paket dengan menggunakan `dpkg`:
     ```bash
     sudo dpkg -i google-chrome-stable_current_amd64.deb
     ```
   - Jika ada ketergantungan yang hilang, jalankan perintah berikut untuk memperbaikinya:
     ```bash
     sudo apt-get install -f
     ```

3. **Jalankan Google Chrome:**
   - Setelah instalasi selesai, Anda bisa membuka Google Chrome dari menu aplikasi atau dengan mengetik `google-chrome` di terminal.

### Cara Menguninstall Google Chrome

1. **Uninstall Google Chrome:**
   - Untuk menghapus Google Chrome dari sistem Anda, gunakan perintah berikut di terminal:
     ```bash
     sudo apt-get remove google-chrome-stable
     ```

2. **Hapus Konfigurasi dan Data:**
   - Jika Anda juga ingin menghapus semua konfigurasi dan data pengguna, gunakan perintah ini:
     ```bash
     sudo apt-get purge google-chrome-stable
     ```

3. **Bersihkan Paket yang Tidak Diperlukan:**
   - Setelah menguninstall, Anda bisa membersihkan paket yang tidak diperlukan dengan perintah:
     ```bash
     sudo apt-get autoremove
     ```

Dengan langkah-langkah di atas, Anda dapat menginstal dan menguninstall Google Chrome di Ubuntu dengan mudah. Jika ada pertanyaan lebih lanjut, jangan ragu untuk bertanya!
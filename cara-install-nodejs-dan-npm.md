# menginstal Node.js dan npm di Ubuntu Server
Untuk menginstal Node.js dan npm di Ubuntu Server, ikuti langkah-langkah berikut:

1. **Update Daftar Paket:**
   ```bash
   sudo apt update
   ```

2. **Install Node.js dan npm:**
   Anda bisa menggunakan paket yang tersedia di repositori Ubuntu, tapi biasanya repositori tersebut tidak memiliki versi terbaru. Jika Anda ingin menginstal versi terbaru, gunakan NodeSource.

   - **Instal Node.js dari Repositori Ubuntu:**
     ```bash
     sudo apt install nodejs npm
     ```

   - **Instal Node.js dari NodeSource (versi terbaru):**
     ```bash
     # Install curl jika belum terpasang
     sudo apt install curl

     # Ambil skrip instalasi dari NodeSource
     curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -

     # Instal Node.js dan npm
     sudo apt install -y nodejs
     ```

     (Ganti `setup_18.x` dengan versi yang diinginkan, misalnya `setup_20.x` untuk versi 20.x.)

3. **Verifikasi Instalasi:**
   Periksa versi Node.js dan npm untuk memastikan mereka terinstal dengan benar:
   ```bash
   node -v
   npm -v
   ```

Jika Anda ingin mengelola berbagai versi Node.js, Anda bisa menggunakan `nvm` (Node Version Manager). Berikut cara menginstal `nvm`:

1. **Instal nvm:**
   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
   ```

   (Periksa [situs nvm](https://github.com/nvm-sh/nvm) untuk versi terbaru.)

2. **Restart Shell atau Muat Skrip nvm:**
   ```bash
   source ~/.bashrc
   ```

3. **Instal Versi Node.js Menggunakan nvm:**
   ```bash
   nvm install node  # Instal versi terbaru
   nvm install 18    # Instal versi 18.x (ganti dengan versi yang diinginkan)
   ```

4. **Setel Versi Default (Opsional):**
   ```bash
   nvm alias default 18
   ```

Dengan `nvm`, Anda bisa mengelola beberapa versi Node.js dan beralih di antara mereka dengan mudah.


***

***

***
# menghapus Node.js dan npm secara menyeluruh dari Ubuntu Server menggunakan `purge`
Untuk menghapus Node.js dan npm secara menyeluruh dari Ubuntu Server menggunakan `purge`, Anda bisa mengikuti langkah-langkah berikut:

1. **Hapus Node.js dan npm:**
   Jika Anda menginstal Node.js menggunakan repositori APT, Anda bisa menghapusnya dengan perintah berikut:
   ```bash
   sudo apt purge nodejs npm
   ```

2. **Hapus Dependensi yang Tidak Lagi Diperlukan:**
   Setelah menghapus Node.js dan npm, Anda mungkin memiliki paket-paket yang tidak lagi diperlukan. Anda bisa menghapusnya dengan:
   ```bash
   sudo apt autoremove
   ```

3. **Hapus Direktori dan File Konfigurasi Tertinggal:**
   Kadang-kadang, beberapa file konfigurasi atau direktori terkait mungkin masih ada. Anda bisa menghapusnya dengan:
   ```bash
   sudo rm -rf /usr/local/lib/node_modules
   sudo rm -rf ~/.npm
   sudo rm -rf ~/.nvm
   sudo rm -rf ~/.node_repl_history
   sudo rm -rf /usr/local/bin/node
   sudo rm -rf /usr/local/bin/npm
   ```

4. **Hapus File Konfigurasi dan Cache yang Mungkin Tersisa:**
   Hapus file konfigurasi tambahan atau cache yang mungkin ada:
   ```bash
   sudo rm -rf /etc/node
   sudo rm -rf /var/lib/node_modules
   sudo rm -rf /var/cache/node
   ```

5. **Periksa File Konfigurasi di PATH:**
   Pastikan PATH tidak berisi referensi ke direktori Node.js yang mungkin masih ada. Periksa file `.bashrc`, `.bash_profile`, atau `.profile` di direktori home Anda:
   ```bash
   nano ~/.bashrc
   nano ~/.bash_profile
   nano ~/.profile
   ```

   Hapus baris-baris yang terkait dengan Node.js atau npm, jika ada.

6. **Restart Shell atau Logout dan Login Kembali:**
   Setelah menghapus semua file dan direktori terkait, restart shell atau logout dan login kembali untuk memastikan bahwa semua perubahan diterapkan.

Dengan mengikuti langkah-langkah ini, Node.js dan npm seharusnya dihapus sepenuhnya dari sistem Anda.
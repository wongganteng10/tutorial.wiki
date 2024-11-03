Untuk menghubungkan TP-Link TL-WR722N ke server Ubuntu Anda, Anda dapat mengikuti langkah-langkah berikut:

### Langkah 1: Periksa Koneksi USB
1. **Colokkan TP-Link TL-WR722N** ke port USB di server Ubuntu Anda.
2. Buka terminal dan jalankan perintah berikut untuk memastikan perangkat dikenali:
   ```bash
   lsusb
   ```
   Anda harus melihat entri yang menunjukkan TP-Link TL-WR722N.

### Langkah 2: Instal Driver
Kebanyakan distribusi Ubuntu sudah memiliki driver untuk TP-Link TL-WR722N. Namun, jika tidak berfungsi, Anda dapat menginstal driver tambahan menggunakan `apt`. Pastikan Anda memiliki akses ke internet untuk menginstal paket yang diperlukan:

1. **Perbarui daftar paket:**
   ```bash
   sudo apt update
   ```

2. **Instal paket yang diperlukan:**
   ```bash
   sudo apt install firmware-atheros
   ```

### Langkah 3: Konfigurasi Koneksi
Setelah perangkat dikenali dan driver terinstal, Anda bisa mengkonfigurasi koneksi:

1. **Buka file konfigurasi jaringan:**
   ```bash
   sudo nano /etc/netplan/01-netcfg.yaml
   ```

2. **Tambahkan konfigurasi untuk adapter TP-Link Anda.** Misalnya:
   ```yaml
   network:
     version: 2
     renderer: networkd
     wifis:
       wlan0: # Ganti dengan nama interface Anda
         dhcp4: true
         access-points:
           "SSID_Jaringan_Anda":
             password: "Kata_Sandi_Jaringan_Anda"
   ```

3. **Simpan dan keluar dari editor.**

4. **Terapkan konfigurasi:**
   ```bash
   sudo netplan apply
   ```

### Langkah 4: Verifikasi Koneksi
Setelah konfigurasi diterapkan, Anda dapat memverifikasi koneksi dengan menjalankan:
```bash
ip a
```
Periksa apakah alamat IP telah diterapkan pada interface Anda.

### Langkah 5: Tes Koneksi Internet
Jalankan perintah berikut untuk menguji koneksi internet:
```bash
ping google.com
```

Jika Anda menerima balasan, maka TP-Link TL-WR722N telah berhasil terhubung ke server Ubuntu Anda.

Jika Anda mengalami masalah atau kesulitan di salah satu langkah, silakan beri tahu saya!
Berikut adalah versi wiki dari informasi mengenai cara mengubah dan mengembalikan MAC address di Linux:

---

### Mengubah dan Mengembalikan MAC Address pada Linux

#### Mengubah MAC Address Secara Sementara

Untuk mengubah MAC address sementara di Linux, Anda dapat mengikuti langkah-langkah berikut:

1. **Matikan Interface Jaringan**

   Matikan interface yang ingin Anda ubah MAC address-nya. Misalnya, jika interface Anda adalah `wlan0`, jalankan perintah berikut:

   ```bash
   sudo ifconfig wlan0 down
   ```

2. **Ubah MAC Address**

   Ubah MAC address interface yang dimaksud menggunakan perintah berikut, dengan mengganti `XX:XX:XX:XX:XX:XX` dengan MAC address yang baru:

   ```bash
   sudo ifconfig wlan0 hw ether XX:XX:XX:XX:XX:XX
   ```

3. **Aktifkan Kembali Interface**

   Setelah MAC address diubah, aktifkan kembali interface dengan perintah:

   ```bash
   sudo ifconfig wlan0 up
   ```

4. **Verifikasi Perubahan**

   Untuk memastikan bahwa MAC address telah berubah, gunakan perintah berikut:

   ```bash
   ifconfig wlan0
   ```

   Anda akan melihat MAC address yang baru diterapkan. Perubahan ini akan bertahan selama sesi aktif dan akan hilang setelah reboot.

---

#### Mengembalikan MAC Address ke Asli

Jika Anda ingin mengembalikan MAC address ke nilai aslinya, berikut adalah dua metode yang bisa digunakan:

##### Metode 1: Restart Interface

1. **Matikan Interface Jaringan**

   Matikan interface yang ingin dikembalikan MAC address-nya:

   ```bash
   sudo ifconfig wlan0 down
   ```

2. **Aktifkan Kembali Interface**

   Cukup aktifkan kembali interface, dan biasanya MAC address asli akan dipulihkan secara otomatis:

   ```bash
   sudo ifconfig wlan0 up
   ```

##### Metode 2: Menggunakan `ip link`

1. **Lihat MAC Address Asli**

   Untuk melihat MAC address asli, gunakan perintah:

   ```bash
   ip link show wlan0
   ```

   Catat MAC address yang tertera pada bagian `link/ether`.

2. **Ubah MAC Address ke Asli**

   Setelah Anda mencatat MAC address asli, gunakan perintah berikut untuk mengembalikannya:

   ```bash
   sudo ifconfig wlan0 hw ether <MAC_ADDRESS_ASLI>
   ```

   Gantilah `<MAC_ADDRESS_ASLI>` dengan alamat MAC asli yang telah dicatat sebelumnya.

---

#### Catatan

- MAC address yang diubah menggunakan cara ini hanya bersifat sementara dan akan kembali ke alamat aslinya setelah reboot.
- Beberapa alamat MAC seperti `00:00:00:00:00:00` tidak dapat diterima oleh sistem, sehingga Anda harus menggunakan alamat MAC yang valid.

---

Dengan mengikuti langkah-langkah ini, Anda dapat dengan mudah mengubah dan mengembalikan MAC address pada interface jaringan di Linux.
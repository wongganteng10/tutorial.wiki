

# Konfigurasi Netplan di Ubuntu Server

### Tujuan
Mengatasi peringatan tentang `gateway4` yang sudah tidak direkomendasikan dan memastikan layanan `ovsdb-server` berjalan.

### Langkah-langkah

#### 1. Mengganti `gateway4` dengan Rute Default

1. **Periksa Konfigurasi Netplan**:
   - Buka file konfigurasi netplan yang biasanya terletak di `/etc/netplan/`.
   - File tersebut bisa memiliki nama seperti `01-netcfg.yaml` atau yang lainnya.

2. **Edit Konfigurasi Netplan**:
   - Jika konfigurasi Anda menggunakan `gateway4`, ganti dengan rute default.
   - Contoh:
     Sebelum:
     ```yaml
     network:
       version: 2
       ethernets:
         eth0:
           dhcp4: no
           addresses:
             - 192.168.100.2/24
           gateway4: 192.168.100.1
     ```
     Sesudah:
     ```yaml
     network:
       version: 2
       ethernets:
         eth0:
           dhcp4: no
           addresses:
             - 192.168.100.2/24
           routes:
             - to: default
               via: 192.168.100.1
           nameservers:
             addresses:
               - 8.8.8.8
               - 8.8.4.4
     ```

     atau

     ```
     network:
       version: 2
       renderer: networkd
       ethernets:
         enp0s8:
           dhcp4: no
           addresses: [192.168.1.100/24]  # Ganti dengan alamat IP yang Anda inginkan
           routes:
             - to: 0.0.0.0/0
               via: 192.168.1.1  # Ganti dengan gateway yang sesuai
           nameservers:
             addresses: [8.8.8.8, 8.8.4.4]  # DNS Google
     ```

3. **Simpan Perubahan dan Terapkan Konfigurasi**:
   - Simpan file konfigurasi yang telah diedit.
   - Terapkan konfigurasi baru dengan menjalankan perintah:
     ```bash
     sudo netplan apply
     ```

#### 2. Memastikan `ovsdb-server` Berjalan

1. **Periksa Status `ovsdb-server`**:
   - Jalankan perintah berikut untuk memeriksa status `ovsdb-server`:
     ```bash
     sudo systemctl status ovsdb-server
     ```

2. **Mulai `ovsdb-server` Jika Tidak Berjalan**:
   - Jika `ovsdb-server` tidak aktif, mulai layanan tersebut dengan perintah:
     ```bash
     sudo systemctl start ovsdb-server
     ```

3. **Aktifkan `ovsdb-server` untuk Berjalan Otomatis**:
   - Untuk memastikan `ovsdb-server` berjalan otomatis saat booting, jalankan:
     ```bash
     sudo systemctl enable ovsdb-server
     ```

### Referensi
- [Dokumentasi Netplan - Rute Default](https://netplan.io/reference/#routes)
- [Open vSwitch Documentation](http://docs.openvswitch.org/en/latest/)

### Kesimpulan
Dengan mengikuti langkah-langkah di atas, Anda dapat mengatasi peringatan tentang `gateway4` yang sudah tidak direkomendasikan dan memastikan bahwa layanan `ovsdb-server` berjalan dengan benar pada sistem Ubuntu Server Anda.

---

Anda dapat menambahkan atau memodifikasi bagian ini sesuai kebutuhan spesifik jaringan dan sistem Anda.
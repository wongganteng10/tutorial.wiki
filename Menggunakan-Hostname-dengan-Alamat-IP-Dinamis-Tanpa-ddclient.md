## Menggunakan Hostname dengan Alamat IP Dinamis Tanpa `ddclient`

Jika Anda ingin menggunakan hostname dengan alamat IP dinamis tanpa menginstal perangkat lunak tambahan seperti `ddclient`, Anda bisa menggunakan skrip sederhana dan pengaturan sistem bawaan. Berikut adalah panduan langkah-langkahnya:

### 1. Menetapkan Hostname

Pastikan hostname server Anda sudah diatur dengan perintah berikut:

```bash
sudo hostnamectl set-hostname domain.local
```

Gantilah `domain.local` dengan hostname yang Anda inginkan.

### 2. Membuat Skrip Pembaruan IP

Untuk memperbarui file `/etc/hosts` saat alamat IP berubah, Anda dapat membuat skrip sederhana. Berikut cara membuatnya:

#### a. Buat Skrip Pembaruan

1. **Buka terminal dan buat skrip**:
   ```bash
   sudo nano /usr/local/bin/update_hosts.sh
   ```

2. **Tambahkan kode berikut ke dalam skrip**:
   ```bash
   #!/bin/bash

   # Ambil alamat IP baru
   NEW_IP=$(hostname -I | awk '{print $1}')
   HOSTNAME="domain.local"

   # Perbarui /etc/hosts
   if grep -q "$HOSTNAME" /etc/hosts; then
       # Jika hostname sudah ada, perbarui IP
       sudo sed -i "s/^.*$HOSTNAME/$NEW_IP $HOSTNAME/" /etc/hosts
   else
       # Jika hostname belum ada, tambahkan
       echo "$NEW_IP $HOSTNAME" | sudo tee -a /etc/hosts
   fi
   ```

3. **Simpan skrip**: Tekan `CTRL + X`, lalu `Y`, dan `Enter`.

#### b. Beri Hak Akses Eksekusi pada Skrip

Untuk menjalankan skrip, tambahkan hak akses eksekusi:

```bash
sudo chmod +x /usr/local/bin/update_hosts.sh
```

### 3. Menjadwalkan Skrip dengan Cron

Agar skrip dijalankan secara berkala, Anda bisa menggunakan cron:

1. **Buka crontab**:
   ```bash
   crontab -e
   ```

2. **Tambahkan jadwal berikut untuk menjalankan skrip setiap 10 menit**:
   ```plaintext
   */10 * * * * /usr/local/bin/update_hosts.sh
   ```

3. **Simpan dan keluar**: Tekan `CTRL + X`, lalu `Y`, dan `Enter`.

### 4. Verifikasi

Setelah konfigurasi selesai, Anda bisa memeriksa apakah hostname dapat diakses:

```bash
ping domain.local
```

### 5. Manual Update (Jika Diperlukan)

Jika Anda tidak menggunakan cron, Anda bisa menjalankan skrip secara manual dengan perintah berikut saat mendeteksi perubahan alamat IP:

```bash
/usr/local/bin/update_hosts.sh
```

Dengan metode ini, Anda dapat memperbarui file `/etc/hosts` secara otomatis tanpa perlu perangkat lunak tambahan.
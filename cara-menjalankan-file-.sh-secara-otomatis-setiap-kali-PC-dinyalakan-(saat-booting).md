Untuk menjalankan file `.sh` secara otomatis setiap kali PC dinyalakan (saat booting), kamu bisa menambahkan script tersebut ke crontab dengan opsi `@reboot` atau menggunakan systemd untuk menjalankan script sebagai service.

### Metode 1: Menggunakan `crontab`
Ini adalah cara yang sederhana untuk menjalankan script saat sistem booting.

1. **Buka Crontab**:

   ```bash
   crontab -e
   ```

2. **Tambahkan Baris Berikut**:

   Tambahkan baris berikut di akhir file crontab:

   ```bash
   @reboot /path/to/download_torrent.sh
   ```

   **Gantilah** `/path/to/download_torrent.sh` dengan path lengkap ke script `.sh` yang sudah kamu buat sebelumnya.

3. **Simpan dan Keluar**:
   - Setelah menambahkan baris tersebut, simpan dan keluar dari editor.

Dengan ini, script akan otomatis dijalankan setiap kali sistem melakukan booting.

### Metode 2: Menggunakan `systemd`
Jika kamu ingin kontrol lebih baik atas proses yang dijalankan pada saat startup, kamu bisa membuat service dengan `systemd`.

1. **Buat File Service**:

   Buat file service di `/etc/systemd/system/` dengan nama `download-torrent.service`:

   ```bash
   sudo nano /etc/systemd/system/download-torrent.service
   ```

2. **Tambahkan Konfigurasi Service**:

   Isi file tersebut dengan konfigurasi berikut:

   ```ini
   [Unit]
   Description=Torrent Download Service
   After=network.target

   [Service]
   ExecStart=/path/to/download_torrent.sh
   WorkingDirectory=/path/to/your/download/directory
   User=your-username
   Group=your-group
   Restart=on-failure

   [Install]
   WantedBy=multi-user.target
   ```

   **Gantilah**:
   - `/path/to/download_torrent.sh` dengan path lengkap ke script `.sh` yang kamu buat.
   - `/path/to/your/download/directory` dengan direktori tempat file akan didownload.
   - `your-username` dan `your-group` dengan nama user dan grup kamu di sistem.

3. **Reload systemd Daemon**:

   Setelah menyimpan file service, reload daemon systemd untuk mengenali service baru:

   ```bash
   sudo systemctl daemon-reload
   ```

4. **Enable dan Start Service**:

   Aktifkan service agar otomatis berjalan saat boot:

   ```bash
   sudo systemctl enable download-torrent.service
   ```

   Kamu juga bisa langsung menjalankannya tanpa harus reboot:

   ```bash
   sudo systemctl start download-torrent.service
   ```

Dengan setup ini, script kamu akan berjalan secara otomatis setiap kali PC dinyalakan, dan jika ada masalah seperti PC mati mendadak, download torrent akan dilanjutkan ketika PC kembali hidup.
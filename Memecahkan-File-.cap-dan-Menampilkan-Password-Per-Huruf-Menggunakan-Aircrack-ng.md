## Wiki: Memecahkan File `.cap` dan Menampilkan Password Per Huruf Menggunakan Aircrack-ng

**Tujuan**: Melakukan brute-force pada file `.cap` untuk menemukan password WiFi, dengan melihat proses setiap tebakan kata sandi secara berurutan.

### Langkah-Langkah

1. **Instalasi Aircrack-ng**  
   Pastikan `Aircrack-ng` sudah terinstal di sistem. Di Ubuntu Server, jalankan perintah berikut:
   ```bash
   sudo apt update
   sudo apt install aircrack-ng
   ```

2. **Menjalankan Aircrack-ng untuk Crack File `.cap`**  
   Gunakan perintah berikut untuk mulai melakukan brute-force pada file `.cap`:
   ```bash
   aircrack-ng -w /path/to/wordlist.txt -l hasil_password.txt /path/to/wifi.cap
   ```
   - `-w /path/to/wordlist.txt`: Tentukan lokasi file wordlist, misalnya `rockyou.txt`.
   - `-l hasil_password.txt`: Menyimpan hasil jika kata sandi berhasil ditemukan.
   - `/path/to/wifi.cap`: Lokasi file `.cap` yang berisi handshake WiFi.

3. **Menampilkan Setiap Tebakan Password**  
   Untuk melihat setiap tebakan yang dilakukan oleh `Aircrack-ng`, tambahkan opsi `-v`:
   ```bash
   aircrack-ng -w /path/to/wordlist.txt -v /path/to/wifi.cap
   ```
   - Dengan opsi `-v`, setiap tebakan kata sandi akan ditampilkan secara berurutan di terminal.

> **Catatan**: Proses brute-force dapat memakan waktu cukup lama, tergantung panjang dan kompleksitas kata sandi serta ukuran wordlist yang digunakan.
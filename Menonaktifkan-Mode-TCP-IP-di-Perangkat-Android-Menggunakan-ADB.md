
## Menonaktifkan Mode TCP/IP di Perangkat Android Menggunakan ADB

Untuk menonaktifkan mode TCP/IP di perangkat Android menggunakan ADB, Anda dapat mengikuti langkah-langkah berikut:

### Langkah 1: Hubungkan Perangkat
1. **Pastikan Perangkat Terhubung**: Hubungkan perangkat Android Anda ke komputer menggunakan kabel USB.

### Langkah 2: Buka Command Prompt
2. **Buka Command Prompt**:
   - Tekan `Windows + R`, ketik `cmd`, dan tekan `Enter`.

### Langkah 3: Cek Koneksi ADB
3. **Cek Koneksi ADB**: Jalankan perintah berikut untuk memastikan perangkat terdeteksi:
   ```bash
   adb devices
   ```

   Pastikan perangkat Anda muncul dalam daftar.

### Langkah 4: Nonaktifkan TCP/IP
4. **Nonaktifkan TCP/IP**: Jalankan perintah berikut untuk menonaktifkan mode TCP/IP:
   ```bash
   adb disconnect
   ```

   Perintah ini akan memutuskan koneksi TCP/IP dari perangkat ke komputer. Jika Anda ingin memastikan bahwa TCP/IP dinonaktifkan, Anda bisa mencoba perintah ini:
   ```bash
   adb tcpip 5555
   ```

   Ini akan mengatur perangkat kembali ke mode USB.

### Langkah 5: Verifikasi
5. **Verifikasi**: Anda dapat memeriksa kembali dengan perintah `adb devices` untuk memastikan perangkat hanya terhubung melalui USB dan tidak dalam mode TCP/IP.

### Catatan
- Pastikan Anda memiliki ADB yang terinstal dan perangkat Anda memiliki USB Debugging diaktifkan.
- Jika Anda menjalankan perangkat dalam mode TCP/IP dan ingin kembali ke mode USB, cukup cabut koneksi TCP/IP dengan menjalankan `adb disconnect` dan pastikan Anda terhubung kembali dengan USB.

Jika Anda mengalami kesulitan atau ada pertanyaan lebih lanjut, silakan beri tahu!

--- 
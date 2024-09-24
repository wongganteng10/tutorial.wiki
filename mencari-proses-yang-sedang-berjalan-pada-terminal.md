# mencari proses yang sedang berjalan pada terminal
Perintah `ps ax | grep pts/0` digunakan untuk mencari proses yang sedang berjalan pada terminal tertentu, dalam hal ini terminal pseudo-terminal slave (`pts/0`). 

Langkah-langkah untuk menjalankan perintah ini:

1. **Buka terminal**.
2. Ketikkan perintah berikut:

   ```bash
   ps ax | grep pts/0
   ```

   - **`ps ax`**: Menampilkan semua proses yang sedang berjalan.
   - **`grep pts/0`**: Menyaring hasilnya untuk hanya menampilkan proses yang terkait dengan terminal `pts/0`.

Jika ada proses yang berjalan pada terminal `pts/0`, perintah ini akan menampilkan detailnya, termasuk **PID** (Process ID), status, dan informasi lainnya.

Jika kamu mencari suatu hal tertentu terkait `pts/0`, beri tahu saja agar saya bisa bantu lebih lanjut!
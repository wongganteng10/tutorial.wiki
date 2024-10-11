

## Mengatasi Pesan Error GitHub Terkait Otentikasi

Pesan error yang muncul menunjukkan bahwa GitHub telah menghapus dukungan untuk otentikasi menggunakan password saat melakukan push melalui HTTPS. Sebagai gantinya, GitHub mendorong pengguna untuk menggunakan **Personal Access Tokens (PAT)** atau **SSH** untuk autentikasi. Berikut adalah langkah-langkah untuk menyelesaikan masalah ini:

### Pilihan 1: Menggunakan Personal Access Token (PAT)

1. **Buat Personal Access Token:**

   - Masuk ke akun GitHub kamu.
   - Buka **Settings**.
   - Di sidebar, klik **Developer settings**.
   - Klik **Personal access tokens** > **Tokens (classic)**.
   - Klik tombol **Generate new token**.
   - Beri nama pada token, pilih scope yang diinginkan (minimal centang `repo` untuk akses penuh ke repositori), lalu klik **Generate token**.
   - **Salin token** yang dihasilkan (ini hanya ditampilkan sekali).

2. **Gunakan Personal Access Token saat Melakukan Push:**

   Ketika kamu melakukan push dan diminta untuk memasukkan username dan password, masukkan:

   - **Username:** nama pengguna GitHub kamu (misalnya, `wongganteng10`).
   - **Password:** gunakan **Personal Access Token** yang baru saja kamu buat sebagai password.

### Pilihan 2: Menggunakan SSH

Jika kamu lebih suka menggunakan SSH daripada HTTPS, kamu bisa mengikuti langkah-langkah berikut untuk mengkonfigurasi SSH:

1. **Buat SSH Key (Jika Belum Ada):**

   Jika kamu belum memiliki SSH key, buat SSH key baru dengan perintah berikut:

   ```bash
   ssh-keygen -t rsa -b 4096 -C "wongganteng732@gmail.com"
   ```

   Tekan `Enter` untuk menggunakan lokasi default dan masukkan passphrase jika diinginkan.

2. **Tambahkan SSH Key ke SSH Agent:**

   Jalankan perintah berikut untuk memastikan agent SSH berjalan:

   ```bash
   eval "$(ssh-agent -s)"
   ```

   Tambahkan SSH key ke agent:

   ```bash
   ssh-add ~/.ssh/id_rsa
   ```

3. **Tambahkan SSH Key ke GitHub:**

   Salin public SSH key ke clipboard dengan perintah berikut:

   ```bash
   cat ~/.ssh/id_rsa.pub
   ```

   - Buka GitHub.
   - Masuk ke **Settings** > **SSH and GPG keys** > **New SSH key**.
   - Tempelkan SSH key yang sudah disalin dan beri nama pada key tersebut.
   - Klik **Add SSH key**.

4. **Ubah URL Remote ke SSH:**

   Ubah URL remote repository agar menggunakan SSH alih-alih HTTPS:

   ```bash
   git remote set-url origin git@github.com:wongganteng10/nama-repository.git
   ```

5. **Push ke Remote:**

   Setelah mengkonfigurasi SSH, coba lagi untuk melakukan push:

   ```bash
   git push origin main
   ```

### Kesimpulan

Menggunakan Personal Access Token atau SSH adalah cara yang tepat untuk mengautentikasi ke GitHub setelah penghapusan dukungan untuk password. Pilih metode yang paling nyaman untukmu. Jika kamu memerlukan bantuan lebih lanjut, silakan beri tahu!

--- 
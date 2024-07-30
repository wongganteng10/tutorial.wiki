# Panduan `passwd` Command

Perintah `passwd` di Linux digunakan untuk mengelola kata sandi pengguna dan pengaturannya. Berikut adalah ringkasan penggunaannya dan opsi-opsinya.

### Penggunaan
```bash
passwd [opsi] [LOGIN]
```

### Opsi

- `-a, --all`  
  Melaporkan status kata sandi untuk semua akun.

- `-d, --delete`  
  Menghapus kata sandi untuk akun yang ditentukan, sehingga menghilangkan persyaratan kata sandi.

- `-e, --expire`  
  Memaksa kata sandi untuk akun yang ditentukan agar segera kadaluarsa, memaksa perubahan kata sandi pada login berikutnya.

- `-h, --help`  
  Menampilkan pesan bantuan dan keluar.

- `-k, --keep-tokens`  
  Mengubah kata sandi hanya jika sudah kadaluarsa.

- `-i, --inactive INACTIVE`  
  Menetapkan kata sandi menjadi tidak aktif setelah kadaluarsa selama jumlah hari yang ditentukan (INACTIVE).

- `-l, --lock`  
  Mengunci kata sandi akun yang ditentukan, mencegah login menggunakan kata sandi.

- `-n, --mindays MIN_DAYS`  
  Menetapkan jumlah hari minimum yang diperlukan antara perubahan kata sandi menjadi MIN_DAYS.

- `-q, --quiet`  
  Menjalankan dalam mode tenang, menekan pesan output.

- `-r, --repository REPOSITORY`  
  Mengubah kata sandi di repositori yang ditentukan.

- `-R, --root CHROOT_DIR`  
  Mengubah root ke CHROOT_DIR, memungkinkan modifikasi seolah-olah perintah dijalankan dari direktori tersebut.

- `-S, --status`  
  Melaporkan status kata sandi saat ini untuk akun yang ditentukan.

- `-u, --unlock`  
  Membuka kunci kata sandi akun yang ditentukan, memungkinkan login menggunakan kata sandi.

- `-w, --warndays WARN_DAYS`  
  Menetapkan jumlah hari untuk peringatan sebelum kata sandi kadaluarsa menjadi WARN_DAYS.

- `-x, --maxdays MAX_DAYS`  
  Menetapkan jumlah hari maksimum yang diizinkan sebelum perubahan kata sandi diperlukan menjadi MAX_DAYS.

### Contoh

1. **Periksa status kata sandi untuk pengguna tertentu:**
   ```bash
   passwd -S nama_pengguna
   ```

2. **Paksa kata sandi kadaluarsa segera:**
   ```bash
   passwd -e nama_pengguna
   ```

3. **Tetapkan kata sandi kadaluarsa setelah 60 hari:**
   ```bash
   passwd -x 60 nama_pengguna
   ```

4. **Kunci kata sandi untuk akun:**
   ```bash
   passwd -l nama_pengguna
   ```

5. **Buka kunci kata sandi untuk akun:**
   ```bash
   passwd -u nama_pengguna
   ```

Jika Anda memerlukan penjelasan lebih lanjut atau contoh tambahan, jangan ragu untuk bertanya!
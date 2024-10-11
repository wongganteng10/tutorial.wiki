### Cara Menghapus Remote Git dan Konfigurasi Global Git

#### Menghapus Remote Git

Remote Git digunakan untuk menghubungkan repository lokal dengan repository jarak jauh (seperti di GitHub). Jika kamu ingin menghapus remote Git yang sudah ditambahkan, ikuti langkah-langkah berikut:

##### 1. **Hapus Remote Origin:**

Untuk menghapus remote `origin`, jalankan perintah berikut:

```bash
git remote remove origin
```

##### 2. **Verifikasi Penghapusan Remote:**

Setelah remote dihapus, kamu dapat memverifikasinya dengan menjalankan perintah:

```bash
git remote -v
```

Jika remote berhasil dihapus, perintah ini tidak akan menampilkan apa pun. Jika kamu ingin menambahkan remote baru, kamu bisa menggunakan perintah seperti ini:

```bash
git remote add origin git@github.com:wongganteng10/nama-repository-baru.git
```

---

#### Menghapus Konfigurasi Global Git (user.email dan user.name)

Git memungkinkan pengaturan informasi pengguna secara global atau lokal. Untuk menghapus pengaturan global `user.email` dan `user.name`, ikuti langkah-langkah berikut:

##### 1. **Hapus `user.email`:**

Untuk menghapus pengaturan `user.email` dari konfigurasi global Git, jalankan perintah ini:

```bash
git config --global --unset user.email
```

##### 2. **Hapus `user.name`:**

Untuk menghapus pengaturan `user.name` dari konfigurasi global Git, jalankan perintah ini:

```bash
git config --global --unset user.name
```

##### 3. **Verifikasi Penghapusan:**

Setelah pengaturan dihapus, kamu bisa memverifikasi apakah konfigurasi tersebut benar-benar telah dihapus dengan menjalankan perintah:

```bash
git config --global --list
```

Perintah ini akan menampilkan semua konfigurasi global Git yang tersisa. Jika `user.email` dan `user.name` sudah dihapus, mereka tidak akan muncul dalam daftar ini.

---

Dengan langkah-langkah di atas, kamu dapat mengelola remote repository dan konfigurasi global Git dengan mudah.
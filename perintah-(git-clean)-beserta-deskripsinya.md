Tentu, ini adalah macam-macam perintah `git clean` beserta deskripsinya.

Perintah `git clean` digunakan untuk **menghapus file-file yang tidak dilacak (*untracked files*)** dari *working directory* Anda. Ini adalah perintah yang kuat dan berpotensi merusak, karena dapat menghapus data yang belum pernah di-*commit* (belum disimpan) secara permanen. Oleh karena itu, selalu disarankan untuk menggunakan opsi *dry-run* terlebih dahulu.

-----

## 🗑️ Perintah Utama `git clean`

| Perintah | Deskripsi |
| :--- | :--- |
| `git clean -n` atau `git clean --dry-run` | **Menampilkan file yang akan dihapus tanpa benar-benar menghapusnya.** **Selalu** jalankan perintah ini terlebih dahulu sebelum menghapus file apa pun. |
| `git clean -f` atau `git clean --force` | **Menghapus file yang tidak dilacak** dari direktori saat ini. Opsi `-f` (force) wajib digunakan kecuali jika konfigurasi `clean.requireForce` disetel ke `false`. Secara *default*, perintah ini **tidak menghapus** direktori yang tidak dilacak (folder kosong atau berisi file tidak terlacak). |
| `git clean -f -d` | **Menghapus file yang tidak dilacak** **DAN** **direktori yang tidak dilacak** (folder) yang kosong atau hanya berisi file yang tidak dilacak. |
| `git clean -f -x` | **Menghapus file yang tidak dilacak** **DAN** **file yang diabaikan (*ignored files*)** yang biasanya dilindungi oleh `.gitignore`. Ini sangat agresif dan berguna untuk membersihkan proyek secara menyeluruh. |
| `git clean -f -X` | **Hanya menghapus file yang diabaikan (*ignored files*)** (yang ada di `.gitignore`), tetapi **tidak** menghapus file yang tidak dilacak lainnya. |

-----

## ⚠️ Peringatan dan Alur Kerja Aman

Karena sifatnya yang destruktif, alur kerja aman saat menggunakan `git clean` adalah sebagai berikut:

1.  **Cek Apa yang Akan Dihapus:**

    ```bash
    git clean -n -d
    ```

    *Contoh Output: `Would remove untracked_file.txt` dan `Would remove untracked_folder/`*

2.  **Jika Hasilnya Sesuai, Lanjutkan Penghapusan:**

    ```bash
    git clean -f -d
    ```

    *Ini akan menghapus semua file dan folder yang tidak terlacak (tetapi tidak yang di-*ignore*).*

3.  **Hapus Termasuk File yang Di-*Ignore* (Hanya jika yakin):**

    ```bash
    git clean -f -x
    ```

Perintah `git clean` sering digunakan bersama dengan `git reset --hard` untuk mengembalikan repositori ke kondisi *commit* terakhir yang bersih dan rapi.

Apakah ada perintah Git lain yang ingin Anda pelajari, seperti perintah untuk mencari *commit* (`git grep`)?
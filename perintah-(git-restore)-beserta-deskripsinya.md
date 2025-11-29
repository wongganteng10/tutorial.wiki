Tentu, ini adalah macam-macam perintah `git restore` beserta deskripsinya.

Perintah `git restore` adalah perintah modern (diperkenalkan di Git versi 2.23) yang khusus dirancang untuk **membatalkan atau memulihkan perubahan pada *working directory* atau *staging area*** Anda. Perintah ini dibuat untuk menggantikan beberapa fungsi *overloaded* dari `git checkout` dan `git reset`, menjadikannya lebih jelas dan lebih aman.

-----

## ↩️ Perintah Utama `git restore` (Working Directory)

Perintah ini digunakan untuk membatalkan perubahan yang belum di-*stage* (*unstaged changes*) di *working directory* Anda. Ia memulihkan file ke kondisi terakhirnya di *staging area* atau *commit* terakhir.

| Perintah | Deskripsi | Efek |
| :--- | :--- | :--- |
| `git restore <file>` | **Membuang perubahan yang belum di-*stage*** pada file spesifik (`<file>`) di *working directory* Anda. File akan dikembalikan ke statusnya yang ada di **Staging Area** (jika sudah di-*stage*) atau **HEAD** (*commit* terakhir). | Membatalkan perubahan *unstaged*. |
| `git restore .` | **Membuang semua perubahan yang belum di-*stage*** di seluruh direktori kerja. | Membatalkan semua perubahan *unstaged*. |
| `git restore --source=<commit> <file>` | **Memulihkan file** dari sumber *commit* spesifik (`<commit>`) ke *working directory* Anda. Ini berguna untuk "mengambil" versi lama dari suatu file tanpa mengubah riwayat. | Memulihkan file dari riwayat. |
| `git restore --staged <file>` | **Memindahkan file dari *Staging Area*** kembali ke *Working Directory* sebagai perubahan yang tidak terlacak (*unstaged changes*). Perubahan pada file **tidak hilang**, hanya dipindahkan dari *Staging Area*. | Membatalkan pen-*stage*-an. |

-----

## 🎯 Perintah `git restore` (Memulihkan Staging Area)

Perintah ini digunakan untuk memulihkan *staging area* (indeks) ke kondisi yang diinginkan.

| Perintah | Deskripsi | Efek |
| :--- | :--- | :--- |
| `git restore --staged <file>` | **Memulihkan *staging area*** untuk file spesifik. Perubahan pada file dikeluarkan dari *staging area* dan dikembalikan ke *working directory*. Ini setara dengan `git reset HEAD <file>`. | Membatalkan pen-*stage*-an file. |
| `git restore --source=<commit> --staged <file>` | **Memulihkan *staging area*** untuk file spesifik ke versi yang ada pada *commit* tertentu (`<commit>`). Ini mempersiapkan file untuk di-*commit* dengan konten dari *commit* tersebut. | Memuat versi lama ke *staging*. |

-----

## 📝 Contoh Penerapan

Bayangkan Anda telah membuat perubahan pada `index.html` dan `style.css`.

1.  **Stage satu file, biarkan file lain *unstaged*:**

    ```bash
    git add index.html
    # style.css masih unstaged
    ```

2.  **Batalkan perubahan yang *belum* di-*stage* (di `style.css`):**

    ```bash
    git restore style.css
    # style.css kembali ke versi HEAD
    ```

3.  **Batalkan pen-*stage*-an (kembalikan `index.html` ke *working directory*):**

    ```bash
    git restore --staged index.html
    # index.html sekarang kembali ke unstaged, tetapi perubahannya masih ada.
    ```

4.  **Batalkan semua perubahan di *working directory* (mengembalikan ke kondisi terakhir di *staging*):**

    ```bash
    git restore .
    ```

`git restore` membantu memisahkan tanggung jawab antara mengelola file di *working directory* dan mengelola *commit* (yang kini ditangani oleh `git reset` dan `git switch`), yang sebelumnya banyak dilakukan oleh `git checkout`.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengubah *branch* secara eksplisit, seperti `git switch`?
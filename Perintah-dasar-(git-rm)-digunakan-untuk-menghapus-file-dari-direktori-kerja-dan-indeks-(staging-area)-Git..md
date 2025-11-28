# Perintah dasar git rm digunakan untuk menghapus file dari direktori kerja dan indeks (staging area) Git.

Tentu, saya akan memberikan macam-macam perintah `git rm` beserta deskripsinya.

Perintah dasar `git rm` digunakan untuk **menghapus file dari direktori kerja dan indeks (staging area) Git**. Setelah file dihapus, perubahan ini perlu di-commit untuk menjadikannya permanen dalam riwayat Git.

-----

## 💻 Macam-Macam Perintah `git rm`

Berikut adalah variasi utama dari perintah `git rm` yang sering digunakan:

| Perintah | Deskripsi |
| :--- | :--- |
| `git rm <file>` | **Menghapus file dari direktori kerja dan dari indeks (staging area) Git.** Ini adalah bentuk perintah yang paling umum. File tersebut akan hilang secara fisik dari *working directory* Anda setelah perintah dijalankan, dan perubahan penghapusan akan tercatat di indeks, siap untuk di-commit. |
| `git rm --cached <file>` | **Menghapus file dari indeks Git saja, tetapi membiarkannya tetap ada di direktori kerja Anda.** File akan menjadi *untracked* lagi. Ini berguna jika Anda ingin **berhenti melacak file** yang sebelumnya sudah di-commit (misalnya, jika Anda ingin menambahkannya ke `.gitignore`) tanpa menghapusnya secara fisik. |
| `git rm -f <file>` atau `git rm --force <file>` | **Menghapus file secara paksa** dari direktori kerja dan indeks. Perintah ini wajib digunakan jika file yang akan dihapus memiliki **modifikasi** di direktori kerja yang **berbeda** dengan versi terakhir yang sudah di-commit (yaitu, Anda mengubahnya setelah commit terakhir). Git memerlukan penegasan paksa untuk menghindari kehilangan perubahan lokal yang belum disimpan dalam riwayat commit. |

-----

## 📝 Contoh Penggunaan

Misalnya, Anda memiliki file bernama `laporan.txt`:

1.  **Menghapus file secara total (fisik dan dari pelacakan):**

    ```bash
    git rm laporan.txt
    git commit -m "Hapus file laporan.txt"
    ```

2.  **Berhenti melacak file (tetapi file tetap ada):**

    ```bash
    git rm --cached laporan.txt
    git commit -m "Berhenti melacak laporan.txt"
    ```

3.  **Menghapus folder secara rekursif (jika folder terlacak):**

    ```bash
    git rm -r folder_lama/
    git commit -m "Hapus folder_lama/"
    ```

Apakah ada perintah atau topik Git lain yang ingin Anda pelajari lebih lanjut, seperti `git revert` atau `git reset`?
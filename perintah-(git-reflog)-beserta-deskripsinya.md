Tentu, ini adalah macam-macam perintah `git reflog` beserta deskripsinya.

Perintah `git reflog` (singkatan dari **Reference Log**) adalah mekanisme keselamatan yang sangat penting di Git. Perintah ini **mencatat setiap kali *HEAD* (posisi *branch* Anda) diubah**, baik karena *commit*, *merge*, *rebase*, *reset*, *checkout*, atau operasi lainnya.

`git reflog` adalah *log* lokal yang memungkinkan Anda **memulihkan *commit* yang hilang** atau riwayat yang secara tidak sengaja terhapus, karena ia melacak setiap posisi di mana Anda pernah berada, bahkan jika *commit* tersebut tidak lagi dirujuk oleh *branch* atau *tag*.

-----

## 🕒 Perintah Utama `git reflog`

| Perintah | Deskripsi |
| :--- | :--- |
| `git reflog` | **Menampilkan riwayat aktivitas *HEAD* lokal** (di *branch* saat ini) secara kronologis terbalik, dimulai dari aktivitas terbaru. |
| `git reflog show <branch-name>` | **Menampilkan riwayat aktivitas untuk *branch* spesifik** (`<branch-name>`), bukan hanya *HEAD* repositori. |
| `git reflog --relative-date` | **Menampilkan waktu aktivitas** menggunakan format relatif (misalnya, `10 minutes ago`). Ini adalah *default* yang umum. |
| `git reflog expire --dry-run` | **Menampilkan entri *reflog* yang akan dihapus** karena sudah melewati masa kedaluwarsa, tanpa benar-benar menghapusnya. Secara *default*, entri disimpan selama 90 hari. |
| `git reflog expire --all` | **Secara permanen menghapus** semua entri *reflog* yang sudah kedaluwarsa. Gunakan ini dengan sangat hati-hati karena ini menghapus titik pemulihan lama. |
| `git reflog delete <ref>` | **Menghapus entri spesifik** dari *reflog*. Misalnya, `git reflog delete HEAD@{5}`. |

-----

## ⏪ Memulihkan *Commit* yang Hilang (The Magic)

Fungsi paling berharga dari `git reflog` adalah kemampuannya untuk memulihkan *commit* setelah Anda melakukan operasi yang merusak (seperti `git reset --hard` atau *rebase* yang salah).

Setiap entri dalam *reflog* direferensikan sebagai **`HEAD@{<nomor>}`** (misalnya, `HEAD@{1}`, `HEAD@{5}`).

| Perintah Pemulihan | Deskripsi |
| :--- | :--- |
| `git reset --hard HEAD@{<nomor>}` | **Memulihkan repositori Anda** ke *state* tempat Anda berada pada entri *reflog* tersebut. Ini adalah metode yang paling umum untuk "membatalkan pembatalan" atau kembali ke *commit* yang hilang. |
| `git cherry-pick HEAD@{<nomor>}` | **Membuat *commit* baru** berdasarkan *commit* yang ditemukan pada entri *reflog* tersebut. Ini memungkinkan Anda mengambil hanya *commit* yang hilang tanpa mengubah seluruh *state* repositori Anda. |
| `git branch <nama-baru> HEAD@{<nomor>}` | **Membuat *branch* baru** yang menunjuk ke *commit* yang ditemukan pada entri *reflog* tersebut. Ini adalah cara yang aman untuk memeriksa *commit* yang hilang sebelum memutuskan untuk memulihkannya. |

### 📝 Contoh Alur Kerja Pemulihan

Bayangkan Anda baru saja melakukan `git reset --hard origin/main` dan menyadari Anda telah kehilangan 5 *commit* lokal yang belum didorong:

1.  **Cek Riwayat *Reflog*:**

    ```bash
    git reflog
    ```

    *Output:*

    ```
    a1b2c3d HEAD@{0}: reset: moving to origin/main (operasi reset terakhir)
    f4e5d6c HEAD@{1}: commit (initial): Fix bug A
    ... (commit lokal yang hilang)
    ```

2.  **Identifikasi *Commit* Sebelum *Reset*:**
    Dalam contoh di atas, *commit* yang Anda inginkan (sebelum *reset*) adalah **`HEAD@{1}`**.

3.  **Pulihkan Riwayat Anda:**

    ```bash
    git reset --hard HEAD@{1}
    ```

    *Repositori Anda kini dikembalikan ke status tepat sebelum Anda melakukan `git reset --hard`, dan *commit* Anda yang hilang kini kembali.*

`git reflog` adalah jaring pengaman utama Anda di Git, karena hampir tidak ada data yang hilang secara permanen jika Anda tahu cara menggunakannya.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengubah riwayat, seperti `git revert`?
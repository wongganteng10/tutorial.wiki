Tentu, ini adalah macam-macam perintah `git remote` beserta deskripsinya.

Perintah `git remote` digunakan untuk **mengelola koneksi ke repositori *remote* (jarak jauh)**. Repositori *remote* adalah salinan repositori Anda yang disimpan di server, dan digunakan untuk berkolaborasi dan berbagi pekerjaan dengan orang lain.

-----

## 🔗 Perintah Utama `git remote`

| Perintah | Deskripsi |
| :--- | :--- |
| `git remote` | **Menampilkan daftar singkat** dari nama-nama *remote* yang dikonfigurasi dalam repositori lokal Anda. Secara *default*, *remote* utama biasanya bernama `origin`. |
| `git remote -v` atau `git remote --verbose` | **Menampilkan daftar *remote* secara rinci**, termasuk URL *fetch* (untuk mengunduh) dan *push* (untuk mengirimkan) untuk setiap *remote*. |
| `git remote add <nama-remote> <url-repo>` | **Menambahkan koneksi *remote* baru** ke repositori lokal Anda. `<nama-remote>` adalah alias lokal yang Anda gunakan untuk merujuk ke URL tersebut. Contoh: `git remote add upstream https://github.com/original-project.git`. |
| `git remote remove <nama-remote>` | **Menghapus koneksi *remote* spesifik** dari repositori lokal Anda. |
| `git remote rename <nama-lama> <nama-baru>` | **Mengganti nama *remote* yang sudah ada.** Misalnya, jika Anda ingin mengganti nama `origin` menjadi `server`. |
| `git remote show <nama-remote>` | **Menampilkan informasi mendetail** tentang *remote* spesifik, termasuk URL, *branch* mana yang dilacak, dan konfigurasi *push* mana yang digunakan. |
| `git remote set-url <nama-remote> <url-baru>` | **Mengubah URL** tempat Git mencari atau mengirimkan data untuk *remote* spesifik. Berguna jika URL repositori *remote* berubah. |
| `git remote prune <nama-remote>` | **Menghapus *remote-tracking branches* lokal** (misalnya, `origin/fitur-lama`) yang sudah dihapus di repositori *remote*. Ini menjaga daftar *branch* lokal Anda tetap bersih. |

-----

## 🛠️ Opsi Konfigurasi URL

Perintah `git remote set-url` dapat digunakan untuk mengatur URL *fetch* dan *push* yang berbeda:

| Perintah | Deskripsi |
| :--- | :--- |
| `git remote set-url --push <nama-remote> <url-push>` | **Mengatur URL yang berbeda secara eksplisit untuk operasi `git push`**. Ini berguna jika Anda menggunakan URL HTTPS untuk *fetch* dan URL SSH untuk *push* (yang sering memerlukan autentikasi). |
| `git remote set-url --add <nama-remote> <url-baru>` | **Menambahkan URL *fetch* alternatif** ke *remote* yang sudah ada. Git akan mencoba mengambil data dari semua URL yang terdaftar. |

### 📝 Contoh Alur Kerja

Misalnya, Anda mengkloning proyek (yang secara otomatis membuat *remote* bernama `origin`), dan kemudian Anda ingin menambahkan *remote* ke proyek *upstream* aslinya:

1.  **Cek *remote* yang sudah ada:**

    ```bash
    git remote -v
    # Output: origin    https://github.com/your-fork/project.git (fetch)
    #         origin    https://github.com/your-fork/project.git (push)
    ```

2.  **Tambahkan *remote* *upstream* asli:**

    ```bash
    git remote add upstream https://github.com/original-creator/project.git
    ```

3.  **Cek lagi untuk memverifikasi:**

    ```bash
    git remote -v
    # Output: origin    ...your-fork... (fetch/push)
    #         upstream  ...original-creator... (fetch/push)
    ```

4.  **Menghapus *remote* yang tidak lagi relevan:**

    ```bash
    git remote remove upstream
    ```

`git remote` adalah perintah kunci untuk menjaga koneksi dan sinkronisasi dengan repositori pusat dan kolaborator.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengubah riwayat, seperti `git revert`?
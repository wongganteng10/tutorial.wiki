Tentu, ini adalah macam-macam perintah `git notes` beserta deskripsinya.

Perintah `git notes` digunakan untuk **menambahkan atau melihat informasi tambahan (seperti catatan)** tentang objek Git (terutama *commit*) tanpa benar-benar mengubah *commit* tersebut atau *commit ID* (hash) nya. Catatan ini disimpan dalam *branch* terpisah (secara *default* adalah `refs/notes/commits`) dan dapat didorong (*push*) dan ditarik (*pull*) secara independen.

Fitur ini sangat berguna untuk menambahkan metadata, komentar, atau hasil pengujian setelah *commit* dibuat, tanpa mengganggu riwayat utama.

-----

## 📝 Perintah Utama `git notes`

| Perintah | Deskripsi |
| :--- | :--- |
| `git notes add -m "<catatan>"` | **Menambahkan catatan baru** ke *commit* saat ini (`HEAD`) dengan pesan (`<catatan>`) yang ditentukan. |
| `git notes add -m "<catatan>" <commit-id>` | **Menambahkan catatan baru** ke *commit* spesifik (`<commit-id>`). |
| `git notes show` | **Menampilkan catatan** yang terkait dengan *commit* saat ini (`HEAD`). |
| `git notes show <commit-id>` | **Menampilkan catatan** yang terkait dengan *commit* spesifik (`<commit-id>`). |
| `git notes remove` | **Menghapus catatan** yang terkait dengan *commit* saat ini (`HEAD`). |
| `git notes remove <commit-id>` | **Menghapus catatan** yang terkait dengan *commit* spesifik (`<commit-id>`). |
| `git notes edit <commit-id>` | **Membuka editor teks** Git untuk **mengedit catatan** yang sudah ada pada *commit* spesifik. |
| `git notes append -m "<tambahan>"` | **Menambahkan konten** (`<tambahan>`) ke akhir catatan yang sudah ada untuk *commit* saat ini. |

-----

## 🔄 Mengelola *Notes* di Repositori *Remote*

Karena catatan disimpan di *branch* terpisah (`refs/notes/commits`), Anda harus secara eksplisit mendorong dan menariknya.

| Perintah | Deskripsi |
| :--- | :--- |
| `git notes push <remote-name>` | **Mendorong semua catatan lokal** ke repositori *remote* (`<remote-name>`). |
| `git notes pull <remote-name>` | **Menarik semua catatan dari *remote*** dan menggabungkannya dengan catatan lokal Anda. |

### 📝 Menggunakan *Ref* Catatan Kustom

Secara *default*, Git menggunakan `refs/notes/commits`. Anda dapat menggunakan *ref* catatan kustom untuk mengisolasi jenis catatan yang berbeda:

| Perintah | Deskripsi |
| :--- | :--- |
| `git notes --ref "testing" add -m "Passed build on Jenkins"` | **Menambahkan catatan ke *ref* kustom** bernama `testing`. *Ref* ini kemudian dapat didorong ke *remote* sebagai `refs/notes/testing`. |
| `git notes --ref "testing" show` | **Menampilkan catatan** dari *ref* kustom `testing`. |

### Contoh Alur Kerja

Misalnya, Anda ingin menambahkan hasil peninjauan kode ke *commit* `a1b2c3d`:

1.  **Tambahkan Catatan:**

    ```bash
    git notes add -m "Code review: Approved by security team. Verified no XSS." a1b2c3d
    ```

2.  **Tampilkan Catatan:**

    ```bash
    git notes show a1b2c3d
    ```

3.  **Dorong Catatan ke Server (misalnya, `origin`):**

    ```bash
    git notes push origin
    ```

Perintah `git notes` memungkinkan tim untuk menambahkan informasi kaya dan terpisah ke riwayat tanpa mengubah *commit* yang sudah ditandatangani atau disebarluaskan, menjadikannya alat yang luar biasa untuk sistem audit dan dokumentasi.
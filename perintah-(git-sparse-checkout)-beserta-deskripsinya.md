Tentu, ini adalah macam-macam perintah `git sparse-checkout` beserta deskripsinya.

Perintah `git sparse-checkout` adalah fitur Git modern yang dirancang untuk **memuat hanya sebagian dari *tree* repositori** ke *working directory* Anda, mengabaikan file dan direktori lain yang tidak relevan. Ini sangat berguna untuk repositori monolitik (*monorepo*) yang sangat besar, di mana Anda hanya perlu bekerja pada subdirektori tertentu.

Menggunakan *sparse-checkout* dapat **mengurangi waktu *checkout*** dan **menghemat ruang disk** secara signifikan.

-----

## 🛠️ Perintah Utama `git sparse-checkout`

| Perintah | Deskripsi |
| :--- | :--- |
| `git sparse-checkout init` | **Menginisialisasi fitur *sparse-checkout*** di repositori lokal saat ini. Ini akan mengaktifkan mode *sparse-checkout* dan membersihkan *working directory* agar hanya berisi file yang saat ini ada di pola *sparse-checkout* (jika belum ada, *working directory* mungkin menjadi kosong). |
| `git sparse-checkout set <pola-1> <pola-2> ...` | **Menetapkan pola jalur baru** (file atau direktori) yang ingin Anda lihat di *working directory* Anda. Perintah ini akan: 1. **Menghapus** semua file yang tidak cocok dengan pola baru. 2. **Memuat** file yang cocok dengan pola baru dari *database* Git. |
| `git sparse-checkout add <pola-tambahan>` | **Menambahkan pola jalur tambahan** ke daftar pola yang sudah ada. Ini memungkinkan Anda untuk memuat direktori atau file baru tanpa mengubah pola yang sudah ditetapkan sebelumnya. |
| `git sparse-checkout list` | **Menampilkan daftar pola jalur** yang saat ini telah dikonfigurasi untuk *sparse-checkout* di repositori Anda. |
| `git sparse-checkout disable` | **Menonaktifkan fitur *sparse-checkout***. Ini akan memulihkan *working directory* Anda agar berisi **semua file** yang dilacak oleh Git di *branch* saat ini. |

-----

## ⚙️ Bekerja dengan Pola Jalur

Pola jalur di `git sparse-checkout` disimpan dalam file `.git/info/sparse-checkout`. Anda dapat menggunakan notasi glob standar:

| Pola | Deskripsi |
| :--- | :--- |
| `src/backend/` | **Memuat seluruh direktori** `src/backend/` dan semua isinya. |
| `*.js` | **Memuat semua file** dengan ekstensi `.js` di root *working directory* Anda. |
| `/README.md` | **Memuat file** `README.md` di *root* repositori. |
| `!tests/` | **Mengecualikan direktori** `tests/` (apapun yang dimulai dengan tanda seru `!` akan dikecualikan, menimpa pola *include* sebelumnya). |
| `/*` | Pola yang **hanya memuat file di *root*** repositori (tidak termasuk subdirektori). |

### Contoh Alur Kerja

Bayangkan Anda hanya ingin bekerja di direktori `api` dan `docs`:

1.  **Inisialisasi *Sparse-Checkout*:**

    ```bash
    git sparse-checkout init
    ```

2.  **Tetapkan Pola yang Diinginkan:**

    ```bash
    git sparse-checkout set api/ docs/
    ```

    *(Sekarang, *working directory* Anda hanya berisi `api/` dan `docs/`.)*

3.  **Tambahkan Direktori Baru Nanti:**

    ```bash
    git sparse-checkout add config/
    ```

    *(Sekarang, Anda memiliki `api/`, `docs/`, dan `config/`.)*

`git sparse-checkout` adalah alat yang sangat berguna untuk meningkatkan performa kerja Anda pada *monorepo* tanpa perlu menggunakan *tool* eksternal.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mencari *commit* yang hilang (`git reflog`)?
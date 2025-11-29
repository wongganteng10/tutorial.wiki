Tentu, ini adalah macam-macam perintah `git switch` beserta deskripsinya.

Perintah `git switch` adalah perintah modern (diperkenalkan di Git versi 2.23) yang khusus dirancang untuk **mengubah *branch* (cabang)**. Perintah ini dibuat untuk memisahkan fungsi *context switching* dari perintah `git checkout` yang sebelumnya *overloaded* (melakukan terlalu banyak fungsi, seperti *checkout* *branch*, *checkout* file, dan membuat *branch* baru).

`git switch` **lebih aman dan lebih jelas** daripada `git checkout` karena berfokus murni pada manajemen *branch*.

-----

## 🌳 Perintah Utama `git switch`

| Perintah | Deskripsi |
| :--- | :--- |
| `git switch <branch-name>` | **Beralih (*switch*) ke *branch* yang sudah ada** (`<branch-name>`). Perintah ini hanya akan berhasil jika *working directory* Anda bersih (tidak ada perubahan *unstaged* atau *staged*) atau jika perubahan yang ada tidak akan bertabrakan dengan *branch* tujuan. |
| `git switch -c <new-branch-name>` | **Membuat *branch* baru** (`<new-branch-name>`) **dan langsung beralih** ke *branch* tersebut. Ini setara dengan `git checkout -b <new-branch-name>`. |
| `git switch -c <new-branch-name> <start-point>` | **Membuat *branch* baru** (`<new-branch-name>`) **yang didasarkan pada *commit* atau *branch* tertentu** (`<start-point>`), dan langsung beralih ke *branch* baru tersebut. |
| `git switch -` | **Beralih kembali ke *branch* sebelumnya** yang Anda *checkout*. Mirip dengan tombol *back* di *browser*. |
| `git switch -d <branch-name>` atau `git switch --detach <branch-name>` | **Beralih ke *commit* tertentu** (`<branch-name>` atau *commit ID*). Ini menempatkan Anda dalam **mode *detached HEAD***. Ini adalah fungsi yang jarang digunakan tetapi berguna untuk *testing* riwayat. |

-----

## 🛠️ Opsi Keamanan dan Konteks

`git switch` dirancang untuk mencegah Anda kehilangan pekerjaan secara tidak sengaja.

| Perintah | Deskripsi |
| :--- | :--- |
| `git switch --force-create <new-branch-name>` | **Membuat atau mengatur ulang *branch* yang sudah ada** (`<new-branch-name>`) ke *commit* saat ini (`HEAD`), bahkan jika *branch* tersebut sudah ada. |
| `git switch --orphan <new-branch-name>` | **Membuat *branch* baru yang *orphan* (yatim)**. *Branch* ini dimulai tanpa riwayat *commit* apa pun, tetapi file di *working directory* Anda tetap dipertahankan. Ini berguna untuk membuat *branch* dokumentasi proyek seperti `gh-pages`. |
| `git switch -C <new-branch-name> <start-point>` | **Kombinasi dari membuat *branch* baru atau mengatur ulang *branch* lama** (dengan `-c`) **DAN memaksa** (dengan `-f`). Ini akan membuat atau mengatur ulang *branch* ke *commit* target secara paksa. |

### 📝 Mengatasi Perubahan Lokal (Uncommitted Changes)

Jika Anda memiliki perubahan lokal yang belum di-*commit* (baik *staged* maupun *unstaged*) dan Anda mencoba beralih ke *branch* lain, `git switch` akan gagal untuk mencegah Anda kehilangan pekerjaan. Anda memiliki dua pilihan:

1.  **Stash Perubahan:**
    ```bash
    git stash
    git switch <branch-name>
    # ... pekerjaan ...
    git stash pop
    ```
2.  **Pindah Perubahan Secara Paksa (Pencampuran):**
    ```bash
    git switch --merge <branch-name>
    ```
    *Jika Git mendeteksi bahwa perubahan lokal Anda **tidak bertabrakan** dengan *branch* tujuan, Git akan melanjutkan pergantian *branch* dan membawa perubahan lokal Anda ke sana.*

`git switch` dan `git restore` adalah dua perintah baru yang membuat manajemen file dan *branch* di Git menjadi jauh lebih terstruktur dan intuitif.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mencari *commit* yang hilang (`git reflog`)?
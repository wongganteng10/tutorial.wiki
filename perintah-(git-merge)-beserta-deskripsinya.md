Tentu, ini adalah macam-macam perintah `git merge` beserta deskripsinya.

Perintah `git merge` digunakan untuk **menggabungkan perubahan dari riwayat *commit* yang berbeda** (biasanya dari satu *branch* ke *branch* lain) ke dalam *branch* Anda saat ini. `git merge` adalah cara untuk menyatukan pekerjaan yang dilakukan secara paralel.

-----

## 🌳 Perintah Utama `git merge`

| Perintah | Deskripsi |
| :--- | :--- |
| `git merge <branch-sumber>` | **Menggabungkan *branch* sumber** (`<branch-sumber>`) ke dalam *branch* Anda yang sedang aktif (`HEAD`). Jika memungkinkan, Git akan melakukan **Fast-Forward Merge**; jika tidak, ia akan melakukan **Three-Way Merge** dan membuat *merge commit*. |
| `git merge --no-ff <branch-sumber>` atau `git merge --no-ff` | **Memaksa Git untuk membuat *merge commit*** (sebuah *commit* baru dengan dua *parent*) **bahkan jika Fast-Forward Merge dimungkinkan**. Ini menjaga jejak sejarah yang jelas tentang kapan penggabungan terjadi. |
| `git merge --squash <branch-sumber>` | **Melakukan *Squash Merge***. Perintah ini mengambil semua *commit* dari `<branch-sumber>` dan **menggabungkannya menjadi SATU *commit* tunggal** di *branch* saat ini. Ini berguna untuk membersihkan riwayat *commit* yang berantakan sebelum digabungkan ke `main`. |
| `git merge --abort` | **Membatalkan operasi *merge* yang sedang berlangsung** (misalnya, jika terjadi konflik *merge* yang tidak bisa Anda selesaikan). Perintah ini akan mengembalikan repositori ke status sebelum `git merge` dimulai. |
| `git merge --ff-only <branch-sumber>` | **Memaksa Fast-Forward Merge**. Jika penggabungan tidak dapat dilakukan dengan *fast-forward* (yaitu, ada *commit* di *branch* tujuan yang belum ada di *branch* sumber), operasi *merge* akan gagal dan tidak akan membuat *merge commit* baru. |

-----

## 🔄 Strategi Penggabungan (Merge Strategies)

Saat Git tidak bisa melakukan Fast-Forward, ia akan menggunakan strategi penggabungan (secara *default* adalah **`recursive`**). Anda dapat menentukan strategi lain:

| Strategi | Perintah Tambahan | Deskripsi |
| :--- | :--- | :--- |
| **Recursive** (Default) | N/A | Strategi *default* untuk penggabungan dua kepala *tree* (dua *branch*). Cukup cerdas untuk menangani konflik sederhana. |
| **Ours** | `git merge -s ours <branch-sumber>` | Strategi yang dirancang untuk **membuang semua perubahan** yang berasal dari *branch* sumber (`<branch-sumber>`). Repositori akan mencatat *merge commit*, tetapi konten file akan **mempertahankan konten dari *branch* yang sedang aktif** (`HEAD`). |
| **Subtree** | `git merge -s subtree <branch-sumber>` | Digunakan ketika menggabungkan dua *tree* yang salah satunya adalah sub-*tree* dari yang lain (misalnya, menggabungkan repositori menjadi subdirektori repositori lain). |
| **Resolve** | `git merge -s resolve <branch-sumber>` | Strategi yang lebih tua dan lebih sederhana daripada `recursive`. Jarang digunakan karena `recursive` lebih baik. |

-----

## 💡 Konsep Penting

### 1\. Fast-Forward Merge

Terjadi ketika *branch* yang Anda gabungkan berada tepat di depan *branch* saat ini. Git hanya **memindahkan pointer** *branch* saat ini ke *commit* terbaru. **Tidak ada *merge commit*** yang dibuat, dan riwayat tetap linear.

### 2\. Three-Way Merge

Terjadi ketika kedua *branch* telah berkembang secara independen sejak *commit* yang sama (*common ancestor*). Git akan membuat *merge commit* baru untuk menyatukan kedua riwayat tersebut. Perintah `--no-ff` memaksa strategi ini.

[Image of Git branching model]

### 3\. Konflik Merge

Konflik terjadi ketika Git tidak dapat memutuskan baris kode mana yang harus dipertahankan karena **kedua *branch* memodifikasi baris yang sama** sejak *commit* bersama.

  * Ketika konflik terjadi, *merge* akan dihentikan, dan Anda harus **menyelesaikan konflik secara manual** di file-file yang bermasalah.
  * Setelah konflik diselesaikan, Anda melanjutkan proses *merge* dengan:
    ```bash
    git add .
    git commit
    ```

Perintah `git merge` adalah inti dari kolaborasi di Git, memungkinkan tim untuk menyatukan pekerjaan yang dilakukan secara terpisah menjadi satu riwayat yang kohesif.
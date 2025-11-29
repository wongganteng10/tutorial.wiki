Tentu, ini adalah macam-macam perintah `git stash` beserta deskripsinya.

Perintah `git stash` digunakan untuk **menyimpan sementara (*temporarily save*) perubahan yang belum di-*commit*** (baik yang sudah di-*stage* maupun yang belum di-*stage*) di *working directory* Anda. Ini berguna ketika Anda perlu berpindah *branch* dengan cepat untuk mengatasi *bug* atau melakukan pekerjaan mendesak lainnya, tanpa harus membuat *commit* yang belum selesai.

-----

## 💾 Perintah Utama `git stash`

| Perintah | Deskripsi |
| :--- | :--- |
| `git stash` atau `git stash push` | **Menyimpan perubahan yang belum di-*commit***. Secara *default*, ini menyimpan perubahan *unstaged* (yang ada di *working directory*) dan perubahan *staged* (yang ada di *staging area*). |
| `git stash save "<pesan>"` | **Sama dengan `git stash push`**, tetapi memungkinkan Anda untuk **menambahkan pesan deskriptif** pada *stash* tersebut, membuatnya lebih mudah diidentifikasi nanti. Contoh: `git stash save "Work in progress: login form"` |
| `git stash pop` | **Mengambil *stash* terbaru** (`stash@{0}`) **DAN menghapusnya** dari daftar *stash*. Perubahan dikembalikan ke *working directory* Anda. |
| `git stash apply` | **Mengambil *stash* terbaru** (`stash@{0}`) **TETAPI mempertahankannya** di daftar *stash*. Ini memungkinkan Anda menerapkan *stash* yang sama ke beberapa *branch* atau repositori. |
| `git stash list` | **Menampilkan daftar semua *stash*** yang ada di repositori Anda. Setiap *stash* diberi indeks seperti `stash@{0}`, `stash@{1}`, dst. |
| `git stash drop` | **Menghapus *stash* terbaru** (`stash@{0}`) dari daftar *stash* secara permanen. |
| `git stash drop <stash-id>` | **Menghapus *stash* spesifik** berdasarkan ID-nya. Contoh: `git stash drop stash@{2}`. |
| `git stash clear` | **Menghapus semua *stash*** yang ada di repositori Anda secara permanen. |

-----

## 🔍 Mengelola dan Memeriksa *Stash*

| Perintah | Deskripsi |
| :--- | :--- |
| `git stash show` | **Menampilkan ringkasan *diff* (perubahan)** dari *stash* terbaru (`stash@{0}`). |
| `git stash show -p` | **Menampilkan *diff* lengkap** (patch) dari *stash* terbaru, menunjukkan perubahan baris per baris yang disimpan. |
| `git stash show <stash-id>` | **Menampilkan ringkasan *diff* (perubahan)** dari *stash* spesifik (`<stash-id>`). Contoh: `git stash show stash@{1}`. |
| `git stash branch <nama-branch>` | **Membuat *branch* baru** (`<nama-branch>`) dari *commit* tempat *stash* dibuat, **menerapkan *stash* terbaru** ke *branch* baru tersebut, **DAN menghapus *stash*** setelah berhasil diterapkan. Ini ideal untuk menyelesaikan pekerjaan yang disimpan di *stash*. |
| `git stash push -u` atau `git stash push --include-untracked` | **Menyimpan perubahan *unstaged* dan *staged* PLUS file yang *tidak terlacak* (*untracked files*)** yang ada di *working directory* Anda. |
| `git stash push -k` atau `git stash push --keep-index` | **Menyimpan perubahan *unstaged*, tetapi *mempertahankan* perubahan yang sudah di-*stage* di *staging area***. Jadi, hanya perubahan *unstaged* yang di-*stash*. |

-----

## 📝 Contoh Penerapan

Bayangkan Anda sedang mengerjakan fitur baru, dan atasan Anda meminta perbaikan darurat:

1.  **Simpan pekerjaan Anda saat ini:**

    ```bash
    git stash push "Emergency fix pre-work"
    ```

2.  **Lakukan *checkout* ke *branch* yang relevan, lakukan perbaikan, dan *commit*:**

    ```bash
    git checkout main
    # Lakukan perbaikan...
    git commit -a -m "Fix: Critical bug #123"
    ```

3.  **Kembali ke *branch* fitur Anda dan terapkan *stash*:**

    ```bash
    git checkout fitur/baru
    git stash pop
    ```

    *Perubahan dari "Emergency fix pre-work" kini kembali ke *working directory* Anda.*

`git stash` adalah alat manajemen *context switching* yang efektif di Git, memungkinkan Anda menjaga *working directory* Anda tetap bersih saat Anda beralih tugas.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengubah *branch* secara eksplisit, seperti `git switch`?
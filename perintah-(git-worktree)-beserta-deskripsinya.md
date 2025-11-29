Tentu, ini adalah macam-macam perintah `git worktree` beserta deskripsinya.

Perintah `git worktree` adalah fitur canggih yang memungkinkan Anda untuk **memiliki beberapa *working directory* yang terpisah** yang semuanya berbagi repositori Git yang sama. Ini sangat berguna untuk **bekerja pada banyak *branch* secara bersamaan** tanpa harus terus-menerus *switch* atau *stash* pekerjaan Anda.

Setiap *worktree* baru adalah direktori kerja terpisah yang terkait dengan *branch* yang berbeda, tetapi semua data objek (seperti *commit* dan *history*) disimpan di satu direktori `.git` utama.

-----

## 🏗️ Perintah Utama `git worktree`

| Perintah | Deskripsi |
| :--- | :--- |
| `git worktree add <path> <branch>` | **Membuat *working directory* baru** di lokasi `<path>` dan menghubungkannya ke *branch* (`<branch>`) yang ditentukan. *Branch* tersebut akan di-*checkout* di *worktree* baru tersebut. |
| `git worktree add <path>` | **Membuat *working directory* baru** di lokasi `<path>` dan secara otomatis membuatnya **berada dalam mode *detached HEAD***. Anda kemudian dapat membuat *branch* baru dari sana. |
| `git worktree list` | **Menampilkan daftar semua *worktree* yang ada** yang terhubung ke repositori utama. Ini menunjukkan jalur direktori, ID *commit*, dan *branch* yang sedang di-*checkout* di setiap *worktree*. |
| `git worktree remove <path>` | **Menghapus *worktree* secara fisik** dari sistem file **DAN membersihkan data administrasinya** di repositori utama. Ini setara dengan menjalankan `git worktree prune` pada *worktree* tersebut, diikuti oleh penghapusan direktori. |
| `git worktree move <path> <new-path>` | **Memindahkan *working directory* dari satu lokasi** (`<path>`) **ke lokasi baru** (`<new-path>`) dan memperbarui metadata repositori utama. |

-----

## 🧹 Perintah Pemeliharaan `git worktree`

| Perintah | Deskripsi |
| :--- | :--- |
| `git worktree prune` | **Menghapus data administrasi *worktree*** dari repositori utama untuk semua *worktree* yang telah **dihapus secara manual** dari sistem file. Ini membantu menjaga repositori utama tetap bersih. |
| `git worktree lock <path>` | **Mengunci *worktree* spesifik** (`<path>`). Ini mencegah penghapusan *worktree* tersebut secara tidak sengaja oleh perintah `git worktree prune`. |
| `git worktree unlock <path>` | **Membuka kunci *worktree*** yang sebelumnya dikunci, memungkinkan *pruning* di masa mendatang. |

-----

## 📝 Contoh Alur Kerja

Misalnya, Anda sedang mengerjakan fitur di *branch* `fitur/login` tetapi perlu segera menguji perbaikan di *branch* `main` tanpa mengganggu pekerjaan Anda:

1.  **Buat *worktree* baru untuk perbaikan di `main`:**

    ```bash
    git worktree add ../temp-main main
    ```

    *(Sekarang, Anda memiliki direktori `temp-main` di mana `main` di-*checkout*. Anda bisa bekerja di sana.)*

2.  **Lakukan perbaikan di *worktree* baru:**

    ```bash
    cd ../temp-main
    # Lakukan perbaikan dan commit
    git push origin main
    cd ../repositori-utama
    ```

3.  **Hapus *worktree* setelah selesai:**

    ```bash
    git worktree remove ../temp-main
    ```

**Keuntungan Utama:**

  * **Pekerjaan Paralel:** Anda dapat membuka *worktree* yang berbeda di IDE yang berbeda dan bekerja pada *branch* yang sepenuhnya berbeda tanpa konflik.
  * **Menguji Cepat:** Anda dapat menjaga *branch* utama yang bersih di satu *worktree* untuk *testing* atau *deployment* sambil melanjutkan pengembangan di *worktree* lainnya.

`git worktree` adalah alat yang sempurna untuk *developer* yang sering beralih *context* atau perlu menjaga beberapa *branch* aktif secara bersamaan.
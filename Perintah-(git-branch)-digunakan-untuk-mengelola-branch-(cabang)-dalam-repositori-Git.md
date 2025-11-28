Tentu, ini adalah macam-macam perintah `git branch` beserta deskripsinya.

Perintah `git branch` digunakan untuk **mengelola branch** (cabang) dalam repositori Git Anda. Branch adalah fitur fundamental yang memungkinkan Anda bekerja di lingkungan yang terisolasi tanpa memengaruhi kode utama (biasanya `main` atau `master`).

[Image of Git branching model]

-----

## 🌳 Macam-Macam Perintah `git branch`

| Perintah | Deskripsi |
| :--- | :--- |
| `git branch` | **Mencantumkan semua *branch* lokal** di repositori. *Branch* yang sedang aktif (tempat Anda berada saat ini) akan ditandai dengan tanda bintang (`*`). |
| `git branch -r` | **Mencantumkan semua *branch* remote** (yang ada di server seperti GitHub/GitLab). |
| `git branch -a` | **Mencantumkan semua *branch* lokal dan remote.** |
| `git branch <nama-branch-baru>` | **Membuat *branch* baru** dengan nama yang Anda tentukan, **tanpa** langsung berpindah ke *branch* tersebut. |
| `git checkout -b <nama-branch-baru>` atau `git switch -c <nama-branch-baru>` | **Membuat *branch* baru dan langsung berpindah (switch) ke *branch* tersebut.** Ini adalah cara cepat yang paling umum digunakan untuk memulai pekerjaan baru. |
| `git branch -d <nama-branch>` | **Menghapus *branch* lokal.** Penghapusan hanya berhasil jika *branch* yang akan dihapus sudah **di-*merge*** (digabungkan) ke *branch* saat ini. |
| `git branch -D <nama-branch>` | **Menghapus *branch* lokal secara paksa.** Perintah ini akan menghapus *branch* meskipun perubahan di dalamnya **belum di-*merge***. Gunakan dengan hati-hati\! |
| `git branch -m <nama-lama> <nama-baru>` | **Mengganti nama *branch* lokal** dari `<nama-lama>` menjadi `<nama-baru>`. |
| `git push origin --delete <nama-branch-remote>` | **Menghapus *branch* di repositori remote** (di server). Perintah ini sering digunakan setelah *branch* lokal berhasil di-*merge* dan dihapus. |

-----

## 🎯 Alur Kerja Branching Dasar

Berikut adalah alur langkah-demi-langkah yang umum:

1.  **Cek posisi Anda:**
    ```bash
    git branch
    ```
2.  **Buat dan pindah ke *branch* baru (misalnya, `fitur-login`):**
    ```bash
    git checkout -b fitur-login
    ```
3.  **Lakukan pekerjaan dan *commit* di *branch* baru tersebut.**
4.  **Setelah selesai dan di-*merge* (misalnya ke `main`), Anda bisa menghapusnya:**
    ```bash
    git switch main # Pindah kembali ke branch utama
    git branch -d fitur-login # Hapus branch lokal
    git push origin --delete fitur-login # Hapus branch di server (remote)
    ```

Apakah Anda ingin tahu lebih banyak tentang bagaimana cara menggabungkan (merging) *branch* dengan menggunakan perintah `git merge` atau `git rebase`?
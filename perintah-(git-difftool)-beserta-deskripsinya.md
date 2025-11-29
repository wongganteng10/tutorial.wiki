Tentu, ini adalah macam-macam perintah `git difftool` beserta deskripsinya.

Perintah `git difftool` digunakan untuk **meluncurkan alat pembanding visual eksternal** (*external visual diff tool*) seperti Meld, Beyond Compare, KDiff3, atau Visual Studio Code, untuk menampilkan perbedaan (*diff*) antara dua *tree* Git. Ini jauh lebih mudah dibaca daripada *output* `git diff` standar di terminal.

-----

## 🖼️ Perintah Utama `git difftool`

| Perintah | Deskripsi |
| :--- | :--- |
| `git difftool` | **Meluncurkan alat *diff* visual** untuk semua file yang diubah (baik yang di-*stage* maupun yang belum di-*stage*). Perintah ini akan membuka *diff* secara berurutan, satu file per satu, dan meminta konfirmasi sebelum membuka setiap file berikutnya. |
| `git difftool <file>` | **Meluncurkan alat *diff* visual** hanya untuk file spesifik yang ditentukan. |
| `git difftool --staged` | **Meluncurkan alat *diff* visual** untuk semua perubahan yang telah **di-*stage*** (perbedaan antara *staging area* dan *commit* terakhir/HEAD). |
| `git difftool <branch-1> <branch-2>` | **Meluncurkan alat *diff* visual** untuk membandingkan semua file yang berbeda antara *branch* `<branch-1>` dan *branch* `<branch-2>`. |
| `git difftool <commit-id-1> <commit-id-2>` | **Meluncurkan alat *diff* visual** untuk membandingkan konten file antara dua *commit* spesifik. |

-----

## ⚙️ Opsi Penyesuaian `git difftool`

Opsi-opsi ini membantu Anda mengontrol bagaimana alat visual diluncurkan.

| Opsi | Deskripsi |
| :--- | :--- |
| `git difftool --tool=<nama-tool>` | **Menentukan alat *diff* visual tertentu** yang akan digunakan untuk sesi ini. Ini menimpa pengaturan *default* yang ada di konfigurasi Git Anda. Contoh: `git difftool --tool=meld` |
| `git difftool --dir-diff` | **Membandingkan seluruh direktori** (folder) antara dua *tree* Git sekaligus, bukan file satu per satu. Opsi ini hanya bekerja jika alat *diff* visual yang Anda gunakan mendukung perbandingan direktori. |
| `git difftool --no-prompt` | **Meluncurkan alat *diff* secara otomatis** untuk semua file yang berubah, tanpa meminta konfirmasi (`Press ENTER to view next diff...`) sebelum membuka setiap file. |
| `git difftool -y` | **Sama dengan `--no-prompt`**. Opsi singkat untuk menjalankan *difftool* secara otomatis tanpa jeda interaktif. |

-----

## 🛠️ Konfigurasi Penting

Agar `git difftool` berfungsi dengan baik, Anda harus menentukan alat *diff* visual yang Anda inginkan di konfigurasi Git Anda, biasanya pada tingkat global:

1.  **Mengatur Alat *Diff* (Contoh menggunakan Meld):**

    ```bash
    git config --global diff.tool meld
    ```

2.  **Mengatur Perintah Eksekusi (Jika Git tidak mengenali alat tersebut secara *default*):**
    Jika Anda menggunakan alat yang kurang umum atau versi portabel, Anda mungkin perlu mengaturnya secara eksplisit.

    ```bash
    git config --global difftool.mytool.cmd "path/to/mytool \$LOCAL \$REMOTE"
    ```

    *Catatan: `\$LOCAL` dan `\$REMOTE` adalah *placeholder* yang digunakan Git untuk jalur file yang akan dibandingkan.*

Dengan `git difftool`, proses peninjauan kode menjadi lebih mudah dan efisien karena memanfaatkan antarmuka grafis yang ramah pengguna.

Apakah Anda ingin tahu tentang perintah `git mergetool`, yang merupakan alat serupa untuk membantu menyelesaikan konflik *merge* secara visual?
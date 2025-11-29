Tentu, ini adalah macam-macam perintah `git citool` beserta deskripsinya.

Perintah `git citool` sendiri **bukanlah perintah Git yang umum** atau standar yang Anda gunakan dalam *command line* sehari-hari.

Sebenarnya, `git citool` hanyalah **alias (nama panggilan)** untuk perintah `git commit` yang dipanggil bersama dengan opsi untuk **meluncurkan *Graphical User Interface* (GUI) editor *commit*** bawaan Git.

Fungsi utama dari `git citool` (atau nama modernnya, `git commit` dengan opsi GUI) adalah untuk:

1.  **Memilih secara visual** file mana yang akan di-*stage* dan di-*unstage*.
2.  **Menulis *commit message*** dalam jendela terpisah yang lebih besar dan interaktif.

-----

## 🖼️ Perintah Setara `git citool` dan Deskripsinya

Perintah `git citool` secara historis setara dengan menjalankan `git commit --interactive` atau, yang lebih spesifik, `git commit --only` atau `git commit --verbose` dengan opsi konfigurasi GUI.

Namun, di Git modern, fungsionalitas visual ini umumnya diakses melalui perintah-perintah berikut:

| Perintah | Deskripsi |
| :--- | :--- |
| `git commit` | **Perintah *commit* standar** yang akan membuka editor teks yang dikonfigurasi Git (misalnya, Vim, Nano) di terminal Anda untuk menulis *commit message*. |
| `git commit --amend` | **Mengubah *commit* terakhir.** Perintah ini membuka editor untuk mengubah *commit message* dari *commit* terbaru. Anda juga dapat menggunakan opsi GUI di sini. |
| `git gui` | **Meluncurkan *Graphical User Interface* (GUI)** bawaan Git untuk seluruh repositori. Di dalam GUI ini, Anda dapat memilih (men-*stage*) file, menulis *commit message*, dan melakukan *commit*. Inilah yang paling mendekati fungsi visual yang biasanya diasosiasikan dengan "ci-tool".  |
| `git add -i` atau `git add --interactive` | **Meluncurkan antarmuka interaktif** di terminal yang memungkinkan Anda memilih dan men-*stage* (menambahkan ke indeks) file secara terpisah atau bahkan baris per baris. Ini adalah alat bantu *staging* interaktif yang sering digunakan sebelum `git commit`. |

-----

## 📝 Penggunaan `git gui` (Setara Modern)

Jika yang Anda maksud adalah **alat visual untuk melakukan *commit***, `git gui` adalah perintah utama yang harus Anda gunakan:

1.  **Membuka GUI Commit:**
    ```bash
    git gui
    ```
2.  **Di dalam GUI:**
      * Anda akan melihat daftar file *Unstaged Changes* (perubahan yang belum di-*stage*).
      * Anda dapat mengklik file untuk melihat perbedaannya (diff).
      * Anda dapat memindahkan file ke *Staged Changes* (perubahan yang sudah di-*stage*) dengan mengklik ikon panah.
      * Setelah file di-*stage*, Anda dapat menulis *Commit Message* di bagian bawah dan menekan tombol **Commit**.

Apakah Anda ingin tahu tentang perintah `gitk`, yang merupakan alat GUI lain dari Git untuk **melihat riwayat *commit* secara visual**?
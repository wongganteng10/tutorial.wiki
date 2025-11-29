Tentu, ini adalah macam-macam perintah `git bisect` beserta deskripsinya.

Perintah `git bisect` adalah alat yang sangat kuat di Git, dirancang khusus untuk **menemukan *commit* pertama yang memperkenalkan *bug*** (kesalahan) melalui pencarian biner (binary search) secara otomatis.

Anda hanya perlu memberi tahu Git *commit* mana yang "baik" (bekerja tanpa *bug*) dan *commit* mana yang "buruk" (memiliki *bug*), dan Git akan membagi riwayat *commit* menjadi dua, memungkinkan Anda untuk menguji setiap setengahnya hingga *bug* ditemukan.

-----

## 🔍 Perintah Utama `git bisect`

Perintah ini umumnya dijalankan dalam urutan tertentu untuk memulai dan mengakhiri proses pencarian.

| Perintah | Deskripsi |
| :--- | :--- |
| `git bisect start` | **Memulai sesi pencarian biner.** Ini adalah langkah pertama sebelum Anda menentukan batas "baik" dan "buruk". |
| `git bisect bad` atau `git bisect bad <commit-id>` | **Menandai *commit* saat ini** (jika tidak ada *commit-id*) **atau *commit* spesifik** sebagai **"buruk"** (mengandung *bug*). Ini biasanya merupakan *commit* terbaru. |
| `git bisect good` atau `git bisect good <commit-id>` | **Menandai *commit* saat ini** (jika tidak ada *commit-id*) **atau *commit* spesifik** sebagai **"baik"** (tidak mengandung *bug*). Ini haruslah *commit* yang lebih tua dari *commit* yang buruk. |
| `git bisect reset` | **Mengakhiri sesi `git bisect`** dan mengembalikan *branch* Anda ke *branch* dan *commit* tempat Anda memulai sesi. Selalu gunakan ini setelah Anda selesai mencari *bug*. |
| `git bisect log` | **Menampilkan riwayat operasi `git bisect`** yang telah Anda lakukan selama sesi saat ini (daftar *commit* yang ditandai sebagai *good* atau *bad*). |

-----

## 💡 Alur Kerja Dasar `git bisect`

1.  **Mulai Sesi:**
    ```bash
    git bisect start
    ```
2.  **Tandai *Commit* "Buruk" (Contoh: *commit* HEAD/terbaru):**
    ```bash
    git bisect bad HEAD
    ```
3.  **Tandai *Commit* "Baik" (Contoh: *commit* dari minggu lalu):**
    ```bash
    git bisect good a1b2c3d4 # Ganti dengan ID commit yang diketahui baik
    ```
4.  **Uji:** Git akan otomatis berpindah ke *commit* tengah. Anda menguji kode.
      * Jika *bug* masih ada:
        ```bash
        git bisect bad
        ```
      * Jika *bug* hilang:
        ```bash
        git bisect good
        ```
5.  **Hasil:** Proses ini diulang hingga Git menemukan *commit* tunggal. Git akan mengumumkan *commit* yang menjadi penyebab *bug*.
6.  **Selesai:**
    ```bash
    git bisect reset
    ```

-----

## 🤖 Opsi Otomatisasi `git bisect`

Git memungkinkan Anda mengotomatisasi pengujian dengan skrip, menghilangkan langkah manual:

| Perintah | Deskripsi |
| :--- | :--- |
| `git bisect run <perintah/skrip>` | **Menjalankan skrip pengujian otomatis** untuk setiap *commit* yang dipilih oleh Git. Skrip ini harus mengembalikan kode keluar tertentu: **0** jika *commit* **baik**, **1-127** (selain 125) jika *commit* **buruk**, dan **125** jika *commit* harus **dilewati** (misalnya, jika *commit* tidak dapat dikompilasi). |
| `git bisect skip <commit-id>` | **Melewatkan *commit* yang tidak dapat diuji** (misalnya, karena *commit* tersebut tidak dapat dikompilasi atau menghasilkan kondisi pengujian yang ambigu) dan meminta Git untuk memilih *commit* berikutnya yang akan diuji. |

Apakah ada perintah Git lain yang ingin Anda pelajari, seperti perintah untuk mengelola riwayat seperti `git rebase`?
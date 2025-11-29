Tentu, ini adalah macam-macam perintah `git mv` beserta deskripsinya.

Perintah `git mv` (singkatan dari **move**) digunakan untuk **memindahkan atau mengganti nama file atau direktori yang dilacak oleh Git**. Perintah ini pada dasarnya adalah kombinasi dari tiga operasi Git:

1.  Mengganti nama file di sistem file.
2.  Menghapus file lama dari indeks (`git rm`).
3.  Menambahkan file baru ke indeks (`git add`).

Menggunakan `git mv` lebih disukai daripada mengganti nama file secara manual, karena `git mv` memastikan bahwa Git **secara otomatis mencatat perubahan nama** di indeks (*staging area*), sehingga riwayat file dapat dilacak dengan benar.

-----

## 🚚 Perintah Utama `git mv`

| Perintah | Deskripsi |
| :--- | :--- |
| `git mv <file-lama> <file-baru>` | **Mengganti nama file** (`<file-lama>`) menjadi nama baru (`<file-baru>`) di dalam direktori kerja dan **mencatat perubahan nama** tersebut ke *staging area*, siap untuk di-*commit*. |
| `git mv <file> <direktori-baru>/` | **Memindahkan file** ke direktori yang sudah ada (`<direktori-baru>`). Anda harus menyertakan garis miring (`/`) di akhir direktori tujuan untuk menunjukkan bahwa itu adalah direktori. |
| `git mv <direktori-lama> <direktori-baru>` | **Mengganti nama direktori** (`<direktori-lama>`) yang sudah dilacak oleh Git. Semua file di dalamnya akan tetap dilacak. |
| `git mv -k <file-lama> <file-baru>` | **Memindahkan atau mengganti nama file hanya jika tujuan tidak ada.** Jika `<file-baru>` sudah ada, perintah akan gagal secara diam-diam. Opsi ini berguna dalam skrip yang mencoba memindahkan file tanpa menimpa file yang sudah ada. |
| `git mv -f <file-lama> <file-baru>` atau `git mv --force` | **Memaksa pemindahan atau penggantian nama**, bahkan jika file tujuan (`<file-baru>`) sudah ada. Perintah ini akan menimpa file tujuan. |

-----

## 📝 Alur Kerja Setelah `git mv`

Setelah Anda menjalankan `git mv`, Anda tidak perlu menjalankan `git rm` atau `git add` secara terpisah. Git telah mencatat perubahan nama di indeks, dan Anda hanya perlu membuat *commit* untuk menyimpan perubahan tersebut ke riwayat:

1.  **Ganti Nama File:**

    ```bash
    git mv konfigurasi.txt config.json
    ```

2.  **Cek Status (Status akan menunjukkan perubahan nama):**

    ```bash
    git status
    ```

    *Output:* `renamed: konfigurasi.txt -> config.json`

3.  **Commit Perubahan:**

    ```bash
    git commit -m "Rename konfigurasi.txt ke config.json"
    ```

### Catatan Penting: Deteksi Otomatis

Jika Anda **tidak** menggunakan `git mv` dan hanya mengganti nama file secara manual (misalnya menggunakan perintah `mv` di terminal atau File Explorer), Git akan melihatnya sebagai **dua perubahan**:

1.  **File lama dihapus** (`git rm`).
2.  **File baru yang tidak terlacak** ditambahkan (`git add`).

Namun, saat Anda melakukan `git commit`, Git cukup cerdas untuk **secara otomatis mendeteksi** bahwa file lama dihapus dan file baru dengan konten yang sangat mirip ditambahkan, dan menginterpretasikannya sebagai **perubahan nama (*rename*)**.

Meskipun demikian, menggunakan `git mv` adalah cara yang **paling eksplisit dan direkomendasikan** untuk memastikan semua klien dan alat Git tahu bahwa perubahan yang terjadi adalah penggantian nama.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk membandingkan riwayat, seperti `git revert`?
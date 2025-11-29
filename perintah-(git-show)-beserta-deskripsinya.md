Tentu, ini adalah macam-macam perintah `git show` beserta deskripsinya.

Perintah `git show` digunakan untuk **menampilkan berbagai objek Git** (seperti *commit*, *tag*, *tree*, atau *blob*) dalam format yang mudah dibaca oleh manusia. Fungsi yang paling umum adalah untuk **menampilkan detail *commit***, termasuk pesan *commit* dan *diff* (perbedaan kode) yang diperkenalkannya.

-----

## 📜 Perintah Utama `git show`

| Perintah | Deskripsi |
| :--- | :--- |
| `git show` | **Menampilkan detail dari *commit* terakhir** (`HEAD`) *branch* saat ini. Ini mencakup pesan *commit* dan *diff* kode yang dibuat oleh *commit* tersebut. |
| `git show <commit-id>` | **Menampilkan detail dari *commit* spesifik** yang diidentifikasi oleh *hash* atau ID *commit* (`<commit-id>`). |
| `git show <tag-name>` | **Menampilkan detail *tag* spesifik** (`<tag-name>`). Untuk *tag* beranotasi, ini juga menampilkan metadata *tag* dan *commit* yang ditunjuknya. |
| `git show <commit-id>:<file-path>` | **Menampilkan konten file** (`<file-path>`) **pada *commit* tertentu**. Ini berguna untuk melihat versi file lama tanpa perlu *checkout*. Contoh: `git show HEAD~1:src/main.js` |
| `git show <branch-name>` | **Menampilkan detail dari *commit* terbaru** pada *branch* spesifik (`<branch-name>`). |
| `git show <branch-a>..<branch-b>` | **Menampilkan *diff* gabungan** yang menunjukkan semua perubahan yang dibawa oleh *commit* unik di *branch-b* sejak ia bercabang dari *branch-a*. |

-----

## ⚙️ Opsi Pemformatan `git show`

Opsi-opsi ini memodifikasi tampilan *output* `git show`:

| Opsi | Deskripsi |
| :--- | :--- |
| `git show --oneline` | **Menampilkan *commit* dalam satu baris** (mirip dengan `git log --oneline`). Ini merangkum *commit* dengan *hash* yang disingkat dan pesan *commit* baris pertama. |
| `git show --name-only` | **Hanya menampilkan daftar file** yang dimodifikasi oleh *commit* tersebut, tanpa menampilkan *diff* baris per baris. |
| `git show --stat` | **Menampilkan statistik ringkasan** perubahan (jumlah baris ditambahkan/dihapus) untuk file-file yang dimodifikasi oleh *commit*, diikuti dengan *diff*. |
| `git show --pretty=format:"<format>"` | **Menggunakan format *output* kustom** (sama dengan yang digunakan di `git log`), memungkinkan Anda untuk mengambil hanya bagian tertentu dari metadata *commit* (misalnya, hanya penulis dan tanggal). |
| `git show --color-words` | **Menyoroti kata-kata** yang berubah di dalam baris *diff*, bukan hanya seluruh baris yang dimodifikasi. Ini sangat membantu untuk melihat perbedaan kecil dalam paragraf. |
| `git show --name-status` | Menampilkan **status perubahan file** (`A` untuk ditambahkan, `D` untuk dihapus, `M` untuk dimodifikasi) selain nama file. |

-----

## 📝 Contoh Penerapan

1.  **Lihat *diff* dan detail dari *commit* sebelum yang terakhir:**

    ```bash
    git show HEAD~1
    ```

2.  **Lihat konten file `config.yaml` pada *commit* dengan ID `e3b5a9f`:**

    ```bash
    git show e3b5a9f:config/config.yaml
    ```

3.  **Hanya tampilkan ringkasan file yang berubah di *commit* terakhir:**

    ```bash
    git show --name-only
    ```

`git show` adalah alat serbaguna untuk pemeriksaan riwayat yang cepat, memungkinkan Anda untuk langsung melihat isi objek Git apa pun hanya dengan mengetahui *hash* atau referensinya.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mencari *commit* yang hilang (`git reflog`)?
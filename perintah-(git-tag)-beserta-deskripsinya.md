Tentu, ini adalah macam-macam perintah `git tag` beserta deskripsinya.

Perintah `git tag` digunakan untuk **memberi label pada *commit* penting** di riwayat Git Anda, seperti titik rilis (release points) suatu perangkat lunak. *Tag* bertindak seperti penanda statis dan tidak berubah.

Git memiliki dua jenis *tag* utama:

1.  **Annotated Tags (Tag Beranotasi):** Disimpan sebagai objek penuh di *database* Git. Mereka mengandung nama pembuat *tag*, email, tanggal, dan pesan *tag* yang dapat diverifikasi (menggunakan GPG). **Disarankan untuk rilis publik.**
2.  **Lightweight Tags (Tag Ringan):** Hanya berupa *pointer* ke *commit* tertentu. Mereka tidak menyimpan informasi tambahan dan mirip dengan *branch* yang tidak pernah bergerak.

-----

## 🏷️ Perintah Utama `git tag`

| Perintah | Deskripsi |
| :--- | :--- |
| `git tag` | **Menampilkan daftar semua *tag*** yang ada di repositori lokal Anda. |
| `git tag -l "<pola>"` | **Menampilkan daftar *tag*** yang cocok dengan pola yang ditentukan. Contoh: `git tag -l "v1.0.*"`. |
| `git tag <tag-name>` | **Membuat Lightweight Tag** pada *commit* saat ini (`HEAD`). |
| `git tag -a <tag-name> -m "<pesan>"` | **Membuat Annotated Tag.** Opsi `-a` (annotated) dan `-m` (message) sangat penting. Jika `-m` dihilangkan, Git akan membuka editor untuk pesan *tag*. |
| `git tag <tag-name> <commit-id>` | **Membuat *tag* (ringan atau beranotasi)** pada *commit* spesifik (`<commit-id>`) alih-alih pada `HEAD`. Ini berguna untuk menandai *commit* di masa lalu. |
| `git tag -d <tag-name>` | **Menghapus *tag*** dari repositori lokal Anda. |
| `git tag -f <tag-name> <commit-id>` | **Memaksa untuk memindahkan *tag* yang sudah ada** (`<tag-name>`) ke *commit* yang berbeda (`<commit-id>`). |

-----

## 🔄 Mengelola *Tag* di Repositori *Remote*

*Tag* tidak didorong secara otomatis ketika Anda menjalankan `git push`. Anda harus mendorongnya secara eksplisit:

| Perintah | Deskripsi |
| :--- | :--- |
| `git push <remote-name> <tag-name>` | **Mendorong *tag* spesifik** (`<tag-name>`) ke repositori *remote* (misalnya, `origin`). |
| `git push <remote-name> --tags` | **Mendorong SEMUA *tag*** lokal yang belum ada di *remote* ke repositori *remote*. |
| `git push <remote-name> :refs/tags/<tag-name>` | **Menghapus *tag* dari repositori *remote***. |

-----

## 🔎 Melihat Detail *Tag*

| Perintah | Deskripsi |
| :--- | :--- |
| `git show <tag-name>` | **Menampilkan informasi tentang *tag***. Untuk Annotated Tag, ini akan menampilkan metadata *tag* dan *commit* yang ditunjuknya. Untuk Lightweight Tag, ia hanya menampilkan *commit* yang ditunjuknya. |
| `git show <tag-name>^{}` | **Menampilkan detail *commit* yang ditunjuk oleh *tag***, mengabaikan metadata *tag* itu sendiri. |

### 📝 Contoh Penerapan

1.  **Buat Tag Rilis Utama (Annotated):**

    ```bash
    git tag -a v1.0.0 -m "Versi 1.0.0, rilis stabil"
    ```

2.  **Dorong *Tag* Rilis ke *Remote*:**

    ```bash
    git push origin v1.0.0
    ```

3.  **Hapus *Tag* Lokal dan Remote (jika salah):**

    ```bash
    git tag -d v1.0.0                 # Hapus lokal
    git push origin :refs/tags/v1.0.0 # Hapus remote
    ```

`git tag` adalah cara standar untuk mengidentifikasi *milestone* penting di riwayat proyek Anda.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengubah *branch* secara eksplisit, seperti `git switch`?
Tentu, ini adalah macam-macam perintah `git archive` beserta deskripsinya.

Perintah `git archive` digunakan untuk **membuat arsip (file terkompresi seperti ZIP atau TAR) dari seluruh pohon *commit***, *branch*, atau *tag* tertentu dalam repositori Git Anda. Perintah ini sangat berguna untuk membuat **rilis (release)** dari kode sumber proyek, karena arsip yang dihasilkan hanya berisi file-file yang dilacak oleh Git dan tidak mencakup metadata Git (*.git* folder).

-----

## 📦 Perintah Utama `git archive`

| Perintah | Deskripsi |
| :--- | :--- |
| `git archive --format=zip HEAD -o <nama-file>.zip` | **Membuat arsip ZIP** dari *commit* yang sedang aktif (**HEAD**) dan menyimpannya sebagai `<nama-file>.zip`. Anda bisa mengganti `HEAD` dengan nama *branch*, *tag*, atau *commit ID* tertentu. |
| `git archive --format=tar main > <nama-file>.tar` | **Membuat arsip TAR** dari *branch* **`main`** dan mengarahkan *output* ke `<nama-file>.tar`. |
| `git archive --format=tar --prefix=project-v1.0/ v1.0 | gzip > project-v1.0.tar.gz` | **Membuat arsip TAR GZ** (terkompresi gzip) dari *tag* **`v1.0`**. Opsi `--prefix` memastikan semua file dalam arsip berada di dalam direktori `project-v1.0/` setelah diekstrak, yang merupakan praktik baik untuk rilis. |
| `git archive <commit-id> --output=<nama-file>.zip` | **Membuat arsip dari *commit* spesifik** (`<commit-id>`). Ini berguna jika Anda ingin membuat rilis dari versi tertentu di masa lalu. |
| `git archive --remote=<url-repo> HEAD --output=<file.zip>` | **Membuat arsip dari repositori remote** tanpa perlu mengkloning seluruh repositori terlebih dahulu. Berguna untuk mengambil *snapshot* cepat dari repositori jarak jauh. |

-----

## ⚙️ Opsi Penyesuaian `git archive`

| Opsi | Deskripsi |
| :--- | :--- |
| `--prefix=<path>` | Menambahkan awalan direktori (`<path>`) ke semua file di dalam arsip. Ini sangat disarankan agar saat arsip diekstrak, semua file tidak berserakan tetapi berada di dalam satu folder. |
| `--worktree-attributes` | Jika ditentukan, ia akan menggunakan atribut *export-ignore* dan *export-subst* yang didefinisikan dalam file `.gitattributes` di *working tree* Anda, bukan dari *tree* yang akan diarsip. |
| `--exec=<perintah-server>` | Menentukan perintah yang akan dijalankan di server remote. *Default*-nya adalah `git archive-server`. Hanya digunakan bersama dengan `--remote`. |
| `--format=<format-arsip>` | Menentukan format arsip yang diinginkan. Pilihan yang umum adalah **`zip`** dan **`tar`**. |

### 📝 Contoh Penerapan Umum

Jika Anda ingin membuat paket rilis resmi untuk versi yang sudah Anda *tag* sebagai `v2.5`, Anda akan melakukannya seperti ini:

```bash
git archive --format=zip --prefix=aplikasi-v2.5/ v2.5 -o aplikasi-v2.5.zip
```

Perintah ini akan menghasilkan file `aplikasi-v2.5.zip` yang berisi kode sumber dari *tag* `v2.5`, dan saat diekstrak, semua file akan berada di dalam folder bernama `aplikasi-v2.5`.

Apakah Anda ingin tahu tentang perintah Git yang digunakan untuk membuat dan mengelola *tag* (seperti `git tag`)?
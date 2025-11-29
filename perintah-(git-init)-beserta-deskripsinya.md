Tentu, ini adalah macam-macam perintah `git init` beserta deskripsinya.

Perintah `git init` (singkatan dari **initialize**) adalah perintah pertama yang Anda gunakan di repositori lokal baru. Fungsi utamanya adalah untuk **membuat repositori Git yang baru** di dalam direktori kerja Anda saat ini. Ini menciptakan subdirektori `.git` yang berisi semua metadata, objek, dan konfigurasi yang diperlukan Git untuk melacak proyek.

-----

## 🛠️ Perintah Utama `git init`

| Perintah | Deskripsi |
| :--- | :--- |
| `git init` | **Menginisialisasi repositori Git** di direktori kerja saat ini. Perintah ini membuat folder tersembunyi **`.git`** yang merupakan *database* Git. Direktori saat ini menjadi *working directory* untuk repositori baru. |
| `git init <direktori>` | **Membuat repositori Git di direktori baru** yang ditentukan (`<direktori>`). Perintah ini akan membuat folder baru dan menginisialisasi repositori di dalamnya. Setelah dijalankan, Anda harus berpindah ke direktori tersebut (`cd <direktori>`) untuk mulai bekerja. |
| `git init --bare` | **Membuat repositori *bare* (kosong)**. Repositori *bare* hanya berisi folder `.git` (metadata dan riwayat), **tanpa** *working directory* yang dapat diedit. Repositori jenis ini **wajib** digunakan ketika membuat **repositori pusat (remote)** di server, karena pengguna tidak akan bekerja langsung di dalamnya. |
| `git init --initial-branch=<nama-branch>` | **Menginisialisasi repositori dan menentukan nama *branch* awal** (`<nama-branch>`). Secara *default*, Git saat ini menggunakan `main`. Anda dapat mengubahnya, misalnya menjadi `git init --initial-branch=utama`. |
| `git init --template=<direktori-template>` | **Menginisialisasi repositori menggunakan *template* kustom.** Perintah ini menyalin konten dari `<direktori-template>` (yang dapat berisi skrip kait/hooks, file `.gitignore` standar, dll.) ke dalam direktori `.git/` yang baru. |

-----

## 📝 Perbedaan Repositori Biasa vs. *Bare*

Memahami perbedaan antara inisialisasi normal dan *bare* sangat penting untuk alur kerja Git:

| Jenis Repositori | Perintah | Tujuan Penggunaan |
| :--- | :--- | :--- |
| **Normal** | `git init` | Digunakan oleh **pengembang** untuk menulis, memodifikasi, dan membuat *commit* kode. Memiliki *working directory* dan folder `.git`. |
| **Bare** | `git init --bare` | Digunakan untuk **repositori pusat** yang di-*host* di server. Tidak memiliki *working directory* dan digunakan sebagai titik sinkronisasi (pusat *push* dan *pull*). |

### Contoh Alur Kerja Inisialisasi

1.  **Membuat Repositori Lokal untuk Proyek Baru:**

    ```bash
    mkdir my-new-project
    cd my-new-project
    git init
    ```

    *(Sekarang Anda dapat mulai menambahkan file dan membuat *commit*.)*

2.  **Membuat Repositori Pusat di Server:**

    ```bash
    mkdir repo-pusat.git
    cd repo-pusat.git
    git init --bare
    ```

    *(Repositori ini siap menerima `git push` dari repositori pengembang.)*

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk menghubungkan repositori lokal Anda ke repositori *remote* (pusat), seperti `git remote`?
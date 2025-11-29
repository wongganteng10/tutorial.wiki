Tentu, ini adalah macam-macam perintah `git help` beserta deskripsinya.

Perintah `git help` adalah cara utama untuk mendapatkan dokumentasi dan bantuan mengenai fungsionalitas Git dari *command line* Anda. Ini sangat berguna ketika Anda lupa sintaks atau fungsi dari perintah Git tertentu.

-----

## 📚 Perintah Utama `git help`

| Perintah | Deskripsi |
| :--- | :--- |
| `git help <perintah>` | **Membuka halaman manual (*man page*)** untuk perintah Git spesifik yang Anda sebutkan (`<perintah>`). Contoh: `git help commit` akan menampilkan dokumentasi lengkap untuk `git commit`. |
| `git <perintah> --help` | **Sama dengan `git help <perintah>`**. Ini adalah sintaks alternatif yang juga sangat umum digunakan untuk mendapatkan halaman manual. Contoh: `git branch --help`. |
| `git help -w <perintah>` atau `git help --web <perintah>` | **Membuka halaman dokumentasi HTML** untuk perintah spesifik di *browser* web *default* Anda. Ini seringkali lebih mudah dibaca dan dinavigasi daripada *man page* di terminal. |
| `git help -g` atau `git help --guides` | **Menampilkan daftar panduan dan tutorial konsep Git** yang tersedia (seperti `git help tutorial` atau `git help workflows`). Ini adalah cara yang baik untuk mempelajari konsep Git yang lebih luas. |
| `git help -a` atau `git help --all` | **Menampilkan daftar lengkap semua perintah Git** bawaan yang tersedia. Daftar ini sangat panjang dan mencakup perintah yang jarang digunakan. |
| `git help -c` atau `git help --config` | **Menampilkan daftar semua variabel konfigurasi** Git yang dapat diatur menggunakan `git config`. |

-----

## 💡 Perbedaan Mode *Help*

Git menyediakan tiga mode *help* yang berbeda, yang dapat diatur melalui konfigurasi `help.format`:

| Mode | Perintah | Deskripsi |
| :--- | :--- | :--- |
| **Man Page** (*Default*) | `git help <perintah>` | Membuka dokumentasi di terminal Anda menggunakan *man pager* (biasanya **`less`**). Ini adalah cara tercepat dan paling umum. |
| **Web** | `git help -w <perintah>` | Membuka dokumentasi di **browser web**, menyediakan format HTML yang lebih kaya dan visual. |
| **Info** | `git help -i <perintah>` | Membuka dokumentasi menggunakan format **GNU info**. Mode ini jarang digunakan. |

### 📝 Contoh Penerapan

1.  **Mencari tahu tentang perintah *log*:**

    ```bash
    git help log
    # atau
    git log --help
    ```

2.  **Mencari panduan alur kerja (*workflow*) yang tersedia:**

    ```bash
    git help -g
    ```

Perintah `git help` memastikan bahwa Anda selalu memiliki dokumentasi yang lengkap dan terperbarui langsung di ujung jari Anda tanpa perlu koneksi internet.

Apakah ada perintah Git lain yang ingin Anda pelajari, seperti `git init` atau `git remote`?
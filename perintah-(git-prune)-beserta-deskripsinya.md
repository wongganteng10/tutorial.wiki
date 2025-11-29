Tentu, ini adalah macam-macam perintah `git prune` beserta deskripsinya.

Perintah `git prune` digunakan untuk **menghapus objek yang tidak dapat dijangkau (*unreachable*) dari *database* lokal Git Anda**. Ini adalah perintah *maintenance* (pemeliharaan) tingkat rendah yang biasanya dipanggil secara otomatis oleh `git gc` (Garbage Collection).

Objek *unreachable* atau **dangling** adalah objek yang tidak dirujuk oleh *commit*, *branch*, *tag*, atau *reflog* mana pun, sehingga dianggap sampah yang dapat dibersihkan untuk menghemat ruang disk.

---

## 🗑️ Perintah Utama `git prune`

| Perintah | Deskripsi |
| :--- | :--- |
| `git prune` | **Menghapus semua objek yang tidak terjangkau** yang sudah melewati periode kedaluwarsa (*expiry period*). Secara *default*, Git mempertahankan objek *unreachable* selama **2 minggu** untuk berjaga-jaga jika Anda perlu memulihkannya. Perintah ini biasanya tidak perlu dipanggil secara manual, karena `git gc` menanganinya secara otomatis. |
| `git prune --expire <waktu>` | **Menghapus objek yang tidak terjangkau yang lebih tua dari waktu yang ditentukan** (`<waktu>`). Anda dapat menimpa periode kedaluwarsa *default* (2 minggu). Contoh: `git prune --expire "1 hour ago"` akan menghapus semua objek *unreachable* yang lebih tua dari satu jam. |
| `git prune --expire now` | **Memaksa penghapusan segera** dari semua objek yang tidak terjangkau, tanpa menunggu periode kedaluwarsa *default*. Gunakan ini dengan hati-hati. |
| `git prune --verbose` atau `git prune -v` | **Menampilkan daftar lengkap** dari semua objek yang sedang dihapus. |
| `git prune --dry-run` atau `git prune -n` | **Menampilkan objek yang akan dihapus tanpa benar-benar menghapusnya.** Ini adalah praktik yang baik untuk dijalankan sebelum eksekusi nyata untuk memverifikasi apa yang akan hilang. |

---

## 🌳 Perintah `git remote prune` (Lebih Umum Digunakan)

Meskipun `git prune` berurusan dengan objek di *database* lokal, perintah `git **remote** prune` jauh lebih sering digunakan oleh pengguna sehari-hari.

`git remote prune` digunakan untuk **membersihkan *remote-tracking branches*** lokal yang sudah dihapus di repositori *remote* (server).

| Perintah | Deskripsi |
| :--- | :--- |
| `git remote prune <remote-name>` | **Menghapus *remote-tracking branches* lokal** (misalnya, `origin/feature-x`) yang sudah tidak ada lagi di repositori *remote* (`<remote-name>`). Contoh: `git remote prune origin`. |
| `git remote prune <remote-name> --dry-run` | **Menampilkan daftar *remote-tracking branches* yang akan dihapus** tanpa benar-benar menghapusnya. Contoh: `git remote prune origin --dry-run`. |

### 📝 Perbandingan `git fetch --prune`

Cara paling umum untuk menjalankan pembersihan *remote* adalah dengan menggunakan opsi *prune* saat melakukan *fetch*:

| Perintah | Deskripsi |
| :--- | :--- |
| `git fetch --prune <remote-name>` atau `git fetch -p <remote-name>` | **Mengunduh *commit* baru DAN menghapus** *remote-tracking branches* yang sudah tidak ada di *remote* dalam satu langkah. Ini adalah metode yang paling direkomendasikan. |

Intinya, `git prune` adalah perintah *database* tingkat rendah, sedangkan **`git remote prune`** atau **`git fetch -p`** adalah perintah yang lebih relevan untuk alur kerja kolaboratif Anda.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengambil pembaruan dari *remote*, seperti `git pull`?
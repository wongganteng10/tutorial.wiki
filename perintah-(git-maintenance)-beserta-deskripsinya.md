Tentu, ini adalah macam-macam perintah `git maintenance` beserta deskripsinya.

Perintah `git maintenance` adalah perintah yang relatif baru (diperkenalkan di Git versi 2.30) yang digunakan untuk **mengelola dan menjalankan operasi pemeliharaan repositori di latar belakang (background)** secara otomatis dan berkala. Tujuannya adalah untuk menjaga repositori tetap efisien, cepat, dan terorganisir tanpa mengganggu alur kerja pengguna.

Perintah ini umumnya **mengotomatiskan** fungsi dari perintah-perintah lama seperti `git gc` (Garbage Collection) dan `git repack`.

-----

## 🛠️ Perintah Utama `git maintenance`

| Perintah | Deskripsi |
| :--- | :--- |
| `git maintenance start` | **Memulai semua tugas pemeliharaan otomatis di latar belakang** (background). Tugas-tugas ini akan berjalan secara berkala (misalnya, setiap jam) tanpa intervensi pengguna. Ini adalah cara yang direkomendasikan untuk menjaga kesehatan repositori. |
| `git maintenance stop` | **Menghentikan semua proses pemeliharaan otomatis** yang sedang berjalan atau dijadwalkan. |
| `git maintenance run` | **Menjalankan semua tugas pemeliharaan** yang dikonfigurasi **satu kali secara instan** di latar depan (*foreground*). Setelah selesai, prosesnya akan keluar. Ini berguna untuk pembersihan segera. |
| `git maintenance run --scheduled` | **Menjalankan semua tugas pemeliharaan** yang diatur untuk berjalan secara terjadwal. Ini mirip dengan `git maintenance run`, tetapi hanya menjalankan tugas yang memang ditujukan untuk jadwal otomatis. |
| `git maintenance register` | **Mendaftarkan repositori saat ini** agar dimasukkan ke dalam daftar yang akan dipelihara oleh skrip pemeliharaan yang berjalan di sistem Anda. Ini diperlukan jika Anda ingin repositori ini dipelihara secara otomatis. |
| `git maintenance unregister` | **Menghapus repositori saat ini** dari daftar yang dipelihara secara otomatis. |

-----

## ⚙️ Tugas Pemeliharaan yang Dijalankan

Saat Anda menjalankan `git maintenance start`, Git akan mengaktifkan skema pemeliharaan yang meliputi beberapa tugas rutin. Tugas-tugas ini biasanya mencakup (tetapi tidak terbatas pada):

| Tugas Pemeliharaan | Fungsi yang Dijalankan | Tujuan |
| :--- | :--- | :--- |
| **`commit-graph`** | Memperbarui *commit-graph* file. | **Mempercepat pencarian riwayat** dan operasi *log* dengan menyediakan indeks cepat untuk struktur *commit*. |
| **`prefetch`** | Mengambil objek dari *remote* (jika dikonfigurasi). | **Mengunduh *commit* baru** dari *remote* di latar belakang, mengurangi latensi `git fetch` atau `git pull` berikutnya. |
| **`gc` (Garbage Collection)** | Menjalankan pembersihan objek. | **Menghapus objek *dangling* (tidak terjangkau)** yang sudah kedaluwarsa, mengurangi ukuran repositori. |
| **`pack-refs`** | Memadatkan file referensi (*branch* dan *tag*). | **Mempercepat akses** ke *branch* dan *tag* dengan menggabungkan *ref* yang terpisah menjadi satu file `packed-refs`. |

-----

## 📝 Konfigurasi Tambahan

Anda dapat mengontrol frekuensi dan perilaku tugas pemeliharaan melalui konfigurasi Git Anda, misalnya:

  * **Mengatur Jadwal Fetch (Prefetch):**

    ```bash
    git config maintenance.commit-graph.schedule hourly
    ```

    *Mengatur pembaruan *commit-graph* agar berjalan setiap jam.*

  * **Mengatur Frekuensi Pruning (Penghapusan objek lama):**

    ```bash
    git config maintenance.gc.logExpiry 1.day
    ```

    *Mengatur objek yang kedaluwarsa agar dihapus lebih sering.*

`git maintenance` adalah perintah modern yang sangat berguna untuk menjaga kesehatan repositori, terutama untuk repositori yang besar atau sering diperbarui, tanpa memerlukan intervensi manual oleh pengguna.

Apakah ada perintah Git lain yang ingin Anda pelajari, seperti yang berkaitan dengan *submodule*?
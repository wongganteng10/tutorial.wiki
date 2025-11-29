Tentu, ini adalah macam-macam perintah `git instaweb` beserta deskripsinya.

Perintah `git instaweb` adalah perintah praktis yang digunakan untuk **secara otomatis menyiapkan dan meluncurkan *web browser* Anda** untuk melihat antarmuka web repositori Git lokal Anda. Perintah ini memungkinkan Anda menelusuri riwayat *commit*, file, *branch*, dan konten repositori secara visual melalui *browser* lokal Anda, tanpa perlu menginstal server web terpisah secara manual.

-----

## 🌐 Perintah Utama `git instaweb`

| Perintah | Deskripsi |
| :--- | :--- |
| `git instaweb` | **Meluncurkan server web lokal** (*default*nya biasanya Lighttpd, Webrick, atau Python SimpleHTTPServer) dan **membuka *web browser*** Anda untuk menampilkan antarmuka web repositori Git Anda. |
| `git instaweb -d <server>` atau `git instaweb --httpd=<server>` | **Menentukan program server web** yang akan digunakan. Misalnya, `git instaweb -d webrick` atau `git instaweb -d python` (jika tersedia di sistem Anda). |
| `git instaweb --port=<nomor-port>` | **Menjalankan server web pada port TCP tertentu** (`<nomor-port>`), bukan menggunakan port *default*-nya. Berguna jika port *default* sudah digunakan. |
| `git instaweb --start` | **Memulai server web** tanpa secara otomatis membuka *web browser* Anda. |
| `git instaweb --stop` | **Menghentikan server web** yang sedang berjalan yang diluncurkan oleh `git instaweb`. |
| `git instaweb --browse` | **Hanya membuka *web browser*** ke URL repositori tanpa memulai server web. Ini berguna jika server sudah dimulai dengan opsi `--start`. |
| `git instaweb --local` | **Hanya mengizinkan koneksi dari `localhost`** (komputer lokal Anda). Ini adalah *default* untuk alasan keamanan. |

-----

## 🛠️ Konfigurasi dan Prasyarat

Agar `git instaweb` berfungsi, Anda harus memiliki setidaknya satu program server web yang dikenali oleh Git terinstal di sistem Anda (misalnya, Python, Lighttpd, Apache, atau Webrick).

### 1\. Mengatur Server Web Default

Anda dapat mengatur server web pilihan Anda secara global menggunakan `git config`:

```bash
git config --global instaweb.httpd python -m SimpleHTTPServer
```

*(Contoh ini menginstruksikan Git untuk menggunakan Python SimpleHTTPServer sebagai server web.)*

### 2\. Mengatur URL Browser Default

Jika Anda ingin *browser* tertentu yang diluncurkan, Anda dapat mengaturnya (ini juga berlaku untuk `git web`):

```bash
git config --global web.browser firefox
```

*(Contoh ini akan meluncurkan Firefox saat Anda menjalankan `git instaweb`.)*

### 📝 Contoh Penerapan

1.  **Meluncurkan Antarmuka Web Menggunakan Server Python di Port 8000:**

    ```bash
    git instaweb -d python --port=8000
    ```

    *Git akan memulai server dan membuka `http://localhost:8000` di *browser* Anda.*

2.  **Menghentikan Server:**

    ```bash
    git instaweb --stop
    ```

`git instaweb` adalah cara yang sangat cepat bagi pengembang untuk meninjau status dan riwayat repositori mereka tanpa perlu mengandalkan platform *remote* (seperti GitHub) atau alat GUI yang lebih berat.
Tentu, ini adalah macam-macam perintah `git shortlog` beserta deskripsinya.

Perintah `git shortlog` adalah *wrapper* di atas perintah `git log` yang digunakan untuk **meringkas riwayat *commit***. Perintah ini mengelompokkan setiap *commit* berdasarkan **penulis** dan menampilkan *commit message* singkat (baris pertama) di bawah nama mereka.

`git shortlog` sangat berguna untuk membuat log rilis cepat, ringkasan kontributor, atau *changelog* yang mudah dibaca.

-----

## 📝 Perintah Utama `git shortlog`

| Perintah | Deskripsi |
| :--- | :--- |
| `git shortlog` | **Menampilkan ringkasan riwayat** dari *branch* saat ini. *Commit* diurutkan berdasarkan **penulis** dan *commit message* ditampilkan di bawahnya. Secara *default*, *output* diurutkan berdasarkan jumlah *commit* per penulis (terbanyak ke sedikit). |
| `git shortlog -n` atau `git shortlog --numbered` | **Mengurutkan *output* berdasarkan jumlah *commit*** yang dibuat oleh setiap penulis (dari tertinggi ke terendah). Ini adalah perilaku *default* dalam banyak konfigurasi. |
| `git shortlog -s` atau `git shortlog --summary` | **Hanya menampilkan ringkasan penulis dan jumlah *commit*** yang mereka buat, tanpa menampilkan detail *commit message* individu. Ini bagus untuk melihat daftar kontributor teratas. |
| `git shortlog -e` atau `git shortlog --email` | **Menyertakan alamat email** penulis di samping nama mereka dalam *output* ringkasan. |
| `git shortlog -w<lebar>` atau `git shortlog --wrap=<lebar>` | **Mengatur lebar *output* dan baris *commit message*** (misalnya, `git shortlog -w72`). Ini berguna untuk memformat *output* agar pas di terminal atau email. |

-----

## 🔍 Opsi Pemfilteran `git shortlog`

Anda dapat menggunakan sebagian besar opsi pemfilteran yang tersedia di `git log` dengan `git shortlog` untuk membatasi *commit* yang disertakan dalam ringkasan:

| Perintah | Deskripsi |
| :--- | :--- |
| `git shortlog <branch-name>` | **Meringkas *commit* yang dapat dijangkau** dari *branch* spesifik (`<branch-name>`). |
| `git shortlog --all` | **Meringkas *commit* dari semua *branch*, *remote*, dan *tag*** yang ada di repositori Anda. |
| `git shortlog --since="3 days ago"` | **Membatasi ringkasan** hanya pada *commit* yang dibuat sejak waktu yang ditentukan. |
| `git shortlog --after="2025-01-01"` | **Membatasi ringkasan** hanya pada *commit* yang dibuat setelah tanggal yang ditentukan. |
| `git shortlog --no-merges` | **Mengabaikan *merge commit*** saat membuat ringkasan, hanya menampilkan *commit* fitur atau perbaikan bug yang sebenarnya. |
| `git shortlog <commit-awal>..<commit-akhir>` | **Meringkas *commit* yang berada di antara dua titik** dalam riwayat. Ini umum digunakan untuk membuat *changelog* untuk rilis spesifik. |

-----

## 📝 Contoh Penerapan

Bayangkan Anda ingin membuat ringkasan kontribusi untuk rilis mendatang, yang mencakup semua *commit* antara *tag* `v1.0` dan *tag* `v2.0`:

1.  **Hanya tampilkan ringkasan jumlah *commit* per penulis:**

    ```bash
    git shortlog -s
    # Output:
    #     25  Budi Santoso
    #     12  Siti Aminah
    #      5  Joko Susanto
    ```

2.  **Tampilkan *changelog* antara dua versi:**

    ```bash
    git shortlog v1.0..v2.0
    # Output:
    # Budi Santoso (10):
    #       - Fix: Error handling on user input
    #       - Feat: Add new API endpoint for reporting
    #       - Refactor: Clean up unused code
    # Siti Aminah (5):
    #       - Docs: Update README with new installation steps
    #       - Feat: Implement dark mode toggle
    ```

`git shortlog` mengubah *output* log yang panjang dan detail menjadi ringkasan yang fokus pada kontributor, menjadikannya alat yang sangat baik untuk komunikasi dan dokumentasi rilis.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mencari *commit* yang hilang (`git reflog`)?
Tentu, ini adalah macam-macam perintah `git request-pull` beserta deskripsinya.

Perintah `git request-pull` digunakan untuk **membuat ringkasan perubahan yang siap dikirimkan melalui email** kepada pengelola proyek (*project maintainer*). Perintah ini menghasilkan teks yang merangkum *commit* yang tersedia di *branch* lokal Anda dan belum ada di repositori pengelola, serta menyediakan instruksi tentang cara pengelola dapat mengambil (*pull*) perubahan tersebut.

Ini adalah alat bantu yang umum digunakan di proyek-proyek yang mengandalkan **daftar surat (*mailing list*)** atau komunikasi email untuk menerima kontribusi, seperti Kernel Linux.

-----

## 📧 Perintah Utama `git request-pull`

| Perintah | Deskripsi |
| :--- | :--- |
| `git request-pull <branch-basis> <url-remote> <branch-sumber>` | **Sintaks paling umum.** Menghasilkan ringkasan perubahan dari *branch-sumber* (`<branch-sumber>`) yang tidak ada di *branch-basis* (`<branch-basis>`), dan memberitahu pengelola untuk mengambilnya dari URL *remote* yang ditentukan (`<url-remote>`). |
| `git request-pull <branch-basis> <path-lokal> <branch-sumber>` | **Sama seperti di atas**, tetapi alih-alih URL *remote*, ia menentukan jalur repositori lokal (`<path-lokal>`). Pengelola dapat mengambil (*pull*) dari jalur lokal tersebut jika mereka memiliki akses file. |
| `git request-pull @{u} HEAD` | **Membuat permintaan *pull* untuk *commit* lokal unik** yang ada di *branch* saat ini (`HEAD`) dibandingkan dengan *branch upstream*-nya (`@{u}`). URL harus ditentukan secara terpisah dalam pesan email jika menggunakan sintaks ini. |
| `git request-pull --no-signoff` | **Menghapus baris "Signed-off-by"** dari *commit message* dalam ringkasan yang dihasilkan. |
| `git request-pull --ignore-if-in-upstream` | **Mengabaikan *commit* dari *branch-sumber* yang sudah ada** di *branch-basis*, bahkan jika *commit* tersebut telah diubah secara dangkal (*tweak*). |

-----

## 📝 Komponen *Output*

*Output* dari `git request-pull` adalah teks yang terstruktur, biasanya mencakup:

1.  **Instruksi `git pull`:** Baris perintah yang dapat disalin langsung oleh pengelola untuk mengambil perubahan dari repositori *remote* Anda.
    ```
    Please pull from:
            <url-remote> <branch-sumber>
    ```
2.  **Ringkasan Perubahan:** Daftar ringkasan *commit* yang akan diambil.
3.  **Statistik:** Statistik perubahan file (*diffstat*) yang disebabkan oleh *commit* tersebut.

### Contoh Alur Kerja

Misalnya, Anda memiliki *branch* `fitur/login` di repositori *fork* Anda, dan Anda ingin pengelola proyek (`origin`) mengambilnya, yang didasarkan pada *branch* `main` mereka:

1.  **Dorong *branch* Anda ke *fork* Anda (agar pengelola bisa mengambilnya):**

    ```bash
    git push origin fitur/login
    ```

2.  **Hasilkan teks permintaan *pull*:**

    ```bash
    git request-pull main https://github.com/akun-anda/proyek.git fitur/login
    ```

3.  **Salin *output* yang dihasilkan** dan kirimkan melalui email kepada pengelola proyek.

Perintah ini adalah antarmuka berbasis terminal untuk menghasilkan permintaan *pull* (mirip dengan yang dibuat di GitHub atau GitLab) tetapi diformat khusus untuk lingkungan komunikasi email.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengubah riwayat, seperti `git revert`?
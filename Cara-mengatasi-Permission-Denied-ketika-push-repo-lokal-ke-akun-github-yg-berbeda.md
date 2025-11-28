# Cara mengatasi Permission Denied ketika push repo lokal ke akun github yg berbeda

Tentu, ini adalah langkah-langkah (step-by-step) yang lebih ringkas dan fokus pada tindakan untuk mengatasi masalah *Permission Denied* saat menggunakan dua akun GitHub yang berbeda pada satu mesin `Windows `atau `linux`:

## 🛠️ Langkah-Langkah Mengatasi Permission Denied GitHub

Asumsi: Anda sudah memiliki repositori lokal dan dua akun GitHub yang ingin digunakan.

### 1\. Replikasi dan Verifikasi Masalah (Contoh)

Pada tahap ini, Anda akan mengalami error *Permission Denied*.

1.  **Inisialisasi dan Commit** (Jika belum)

    ```bash
    git init
    git add .
    git commit -m "Initial commit"
    ```

2.  **Tambahkan Remote Akun Pertama**

    ```bash
    git remote add akun-satu https://github.com/UserSatu/repo-akun-satu.git
    ```

3.  **Push ke Akun Pertama (Berhasil)**

    ```bash
    git push -u akun-satu master
    ```

    *Anda akan diminta login dan kredensial Akun 1 akan tersimpan.*

4.  **Tambahkan Remote Akun Kedua**

    ```bash
    git remote add akun-dua https://github.com/UserDua/repo-akun-dua.git
    ```

5.  **Coba Push ke Akun Kedua (Gagal)**

    ```bash
    git push -u akun-dua master
    ```

    *Ini akan menghasilkan error **Permission Denied** karena Git mencoba menggunakan kredensial Akun 1.*

-----

### 2\. Terapkan Solusi Permanen

Ini adalah langkah krusial untuk mengizinkan Git menyimpan kredensial berdasarkan URL repositori, bukan hanya domain `github.com`.

1.  **Jalankan Perintah Konfigurasi Global**
    Buka terminal atau Git Bash, lalu ketik perintah berikut:
    ```bash
    git config --global credential.useHttpPath true
    ```
    Atau 
    ```bash
    git config --global credential.https://github.com.useHttpPath true
    ```


    Perintah ini mengaktifkan *credential helper* untuk menggunakan *path* (jalur) URL repositori (misalnya, `/UserDua/repo-akun-dua`) saat menyimpan kredensial.

-----

### 3\. Uji Coba dan Penyimpanan Kredensial Baru

Sekarang, Anda akan *push* lagi, dan Git akan meminta Anda untuk *login* dengan kredensial yang benar.

1.  **Push Kembali ke Akun Kedua**

    ```bash
    git push -u akun-dua master
    ```

    *Anda akan diminta untuk **Login** lagi. Kali ini, masukkan **kredensial untuk Akun 2**. Setelah berhasil, kredensial Akun 2 yang unik akan tersimpan.*

2.  **Push Kembali ke Akun Pertama** (Ubah file dan commit dulu)

    ```bash
    # Lakukan perubahan pada file
    git add .
    git commit -m "Update for Akun 1"
    git push akun-satu master
    ```

    *Anda akan diminta untuk **Login** lagi. Masukkan **kredensial untuk Akun 1**. Setelah berhasil, kredensial Akun 1 yang unik akan tersimpan.*

**Hasil:** Setelah langkah-langkah ini, Anda dapat *push* ke kedua akun tersebut tanpa lagi mengalami error *Permission Denied*, karena sistem kredensial Anda kini mampu membedakan kedua akun tersebut.

## ini adalah Video youtube nya, jika anda ingin melihat lebih detail

* [Video : Cara mengatasi Permission Denied ketika push repo lokal ke akun github yg berbeda](https://www.youtube.com/watch?v=HSc2FNiel7I)

Atau

* [Video : Cara mengatasi Permission Denied ketika push repo lokal ke akun github yg berbeda](https://youtu.be/HSc2FNiel7I?si=sYgzsH-Da7oRWNjX)
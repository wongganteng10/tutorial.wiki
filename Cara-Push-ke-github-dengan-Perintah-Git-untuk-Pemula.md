# 💡 Cara Push ke github dengan Perintah Git untuk Pemula
---

```bash
# 1. Inisialisasi Repositori Lokal
git init

# 2. Pengaturan Identitas Global
git config --global user.name "akun-github"
git config --global user.email "akun-github@contoh.com"

# 3. Pemeriksaan Status
git status

# 4. Menyiapkan dan Mencatat Perubahan
git add .
git commit -m "catat perubahan"

# Melihat Status
git status

# 5. Penggantian Nama Branch
# Ganti Nama Branch (Opsional, tapi Direkomendasikan)
git branch -M main

# 6. Menghubungkan ke Repositori Online (Remote)
git remote add origin https://github.com/akun-github/repo-github.git
# Atau
git remote add akun-github https://github.com/akun-github/repo-akun-github.git

# 7. Mengirim Perubahan ke GitHub
git push -u akun-github main
```



## 💡Tips Tambahan: Menyimpan Kredensial
### 1. Perintah untuk Menyimpan Kredensial
```bash 
git config --global credential.helper store
```

***

### 2. Perintah Tambahan untuk Penggunaan Multi-Akun (Opsional)
```bash
# Semua host HTTP/HTTPS
git config --global credential.useHttpPath true

# Atau yang ini menyertakan jalur repositori (path) hanya untuk hostname https://github.com.
git config --global credential.https://github.com.useHttpPath true
```
[[Cara mengatasi Permission Denied ketika push repo lokal ke akun github yg berbeda]]

[Video : Cara mengatasi Permission Denied ketika push repo lokal ke akun github yg berbeda](https://www.youtube.com/watch?v=HSc2FNiel7I)

[Video : Cara mengatasi Permission Denied ketika push repo lokal ke akun github yg berbeda](https://youtu.be/HSc2FNiel7I?si=yixHqPpBrJVHQtKX)

Sumber Video dari youtube [@samzuhalsetiawan](https://www.youtube.com/@samzuhalsetiawan)

Video di Upload (28/08/2021) 



***
***
***

---
# Berikut adalah format penjelasan untuk setiap perintah _**`Git`**_:
---

## 💡 Penjelasan Perintah Git untuk Pemula

### 1. Inisialisasi Repositori Lokal

* **`git init`**
    * **Penjelasan:** Perintah ini membuat folder yang sedang Anda gunakan menjadi **repositori Git** yang baru. Ini adalah langkah pertama untuk memberitahu Git agar mulai melacak semua perubahan di dalam folder tersebut.

### 2. Pengaturan Identitas Global

* **`git config --global user.name "akun1"`**
    * **Penjelasan:** Mengatur **Nama Pengguna** yang akan dicatat untuk semua *commit* (catatan perubahan) yang Anda buat di komputer ini.
* **`git config --global user.email "akun1@contoh.com"`**
    * **Penjelasan:** Mengatur **Alamat Email** yang akan dicatat bersama nama pengguna Anda pada setiap *commit*.

### 3. Pemeriksaan Status

* **`git status`**
    * **Penjelasan:** Perintah penting untuk **melihat status proyek Anda saat ini**. Ia memberitahu Anda: file mana yang sudah diubah, file mana yang sudah siap dicatat (**staged**), dan apakah ada perubahan yang perlu Anda kirim ke GitHub.

### 4. Menyiapkan dan Mencatat Perubahan

* **`git add .`**
    * **Penjelasan:** Menyiapkan **semua perubahan** (semua file yang baru atau yang dimodifikasi) untuk dicatat (*commit*). Perubahan ini dipindahkan ke **Staging Area** (area persiapan).
* **`git commit -m "catat perubahan"`**
    * **Penjelasan:** Menyimpan perubahan yang sudah disiapkan (**staged**) secara permanen sebagai **satu versi** dalam riwayat lokal proyek Anda. Teks di dalam tanda kutip adalah **pesan** yang menjelaskan perubahan tersebut.

### 5. Penggantian Nama Branch

* **`git branch -M main`**
    * **Penjelasan:** Mengganti nama *branch* utama di lokal Anda dari `master` (nama lama yang umum) menjadi **`main`** (nama baru yang direkomendasikan).

### 6. Menghubungkan ke Repositori Online (Remote)

* **`git remote add origin https://github.com/akun1/akun1.git`**
    * **Penjelasan:** Menghubungkan repositori lokal Anda dengan salinan online-nya di GitHub. **`origin`** adalah nama alias standar yang diberikan untuk URL tersebut.
* **`git remote add akun1 https://github.com/akun1/akun1.git`**
    * **Penjelasan:** Sama seperti di atas, tetapi menggunakan nama alias **`akun1`** untuk koneksi jarak jauh (remote).

### 7. Mengirim Perubahan ke GitHub

* **`git push -u akun1 main`**
    * **Penjelasan:** **Mengirim** (mendorong) semua *commit* yang Anda buat secara lokal ke *remote* bernama **`akun1`**, di *branch* **`main`**. Opsi `-u` (`--set-upstream`) akan mengatur koneksi agar di masa depan Anda cukup menggunakan `git push`.

---
---

## 🔒 Konfigurasi Kredensial Git (Agar Tidak Perlu Ketik Password Berulang)
Tentu, ini adalah penjelasan untuk setiap perintah konfigurasi kredensial Git, disajikan dengan fokus pada pemahaman bagi pemula. 🔑

### 1. Perintah untuk Menyimpan Kredensial

* **`git config --global credential.helper store`**
    * **Penjelasan:** Perintah ini memberitahu Git untuk menggunakan **`store`** sebagai "pembantu kredensial" (*credential helper*).
    * **Maksudnya untuk Pemula:** Ini seperti memberitahu Git, "Untuk akun dan *password* GitHub saya, **simpan saja di file teks sederhana** di komputer saya."
    * **Efek:** Setelah Anda memasukkan *username* dan *password* (atau *Personal Access Token*) **untuk pertama kalinya** saat melakukan `git push` atau `git pull`, Git akan mengingatnya dan tidak akan memintanya lagi di masa depan.
    * **Catatan Keamanan:** Metode ini **kurang aman** karena *password* disimpan dalam bentuk teks biasa (tidak terenkripsi) di *hard drive* Anda. Dianjurkan hanya jika Anda sudah mengerti risikonya, atau gunakan *helper* yang lebih aman seperti **`manager`** atau **`osxkeychain`** jika tersedia di sistem operasi Anda.

---

### 2. Perintah Tambahan untuk Penggunaan Multi-Akun (Opsional)

Perintah-perintah di bawah ini biasanya digunakan untuk menangani skenario di mana Anda menggunakan lebih dari satu akun GitHub atau ingin Git mengingat kredensial berdasarkan URL penuh.

* **`git config --global credential.useHttpPath true`**
    * **Penjelasan:** Memberitahu Git untuk menyertakan **jalur repositori (path)** saat menyimpan atau mencari kredensial yang disimpan.
    * **Maksudnya untuk Pemula:** Secara *default*, Git hanya menyimpan *password* untuk *hostname* (misalnya, `github.com`). Jika Anda memiliki dua akun berbeda (Akun A dan Akun B) yang mengakses dua repositori berbeda (Repo A dan Repo B) **di *hostname* yang sama**, Git mungkin bingung. Perintah ini membuat Git lebih spesifik, sehingga ia dapat membedakan kredensial untuk `github.com/akunA/repoA` dan `github.com/akunB/repoB`.

* **`git config --global credential.https://github.com.useHttpPath true`**
    * **Penjelasan:** Ini adalah versi yang **lebih spesifik** dari perintah sebelumnya. Ia hanya menerapkan aturan untuk menyertakan **jalur repositori (path)** *hanya* untuk *hostname* **`https://github.com`**.
    * **Maksudnya untuk Pemula:** Sama seperti di atas, tetapi Anda membatasi perubahan perilaku ini hanya pada GitHub, dan tidak pada server Git lain yang mungkin Anda gunakan. Ini membantu menghindari konflik jika Anda memiliki pengaturan *remote* yang berbeda-beda.

---

**Singkatnya:** Jika Anda seorang pemula, yang paling sering Anda butuhkan adalah **`git config --global credential.helper store`** agar Anda tidak perlu mengetik *password* atau *token* setiap saat. 

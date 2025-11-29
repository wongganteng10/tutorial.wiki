Tentu, ini adalah macam-macam perintah `git submodule` beserta deskripsinya.

Perintah `git submodule` digunakan untuk **mengelola repositori Git lainnya di dalam repositori Anda** sebagai subdirektori. *Submodule* memungkinkan Anda menyertakan proyek eksternal dan melacaknya pada *commit* spesifik, menjadikannya fitur yang sangat berguna untuk mengelola dependensi atau kode pihak ketiga.

-----

## 🏗️ Perintah Utama `git submodule`

| Perintah | Deskripsi |
| :--- | :--- |
| `git submodule add <url-repo> <path>` | **Menambahkan *submodule* baru.** Perintah ini mengkloning repositori dari `<url-repo>` ke `<path>` di direktori kerja Anda, menambahkan konfigurasi ke file `.gitmodules`, dan men-*stage* perubahan tersebut. |
| `git submodule init` | **Menginisialisasi *submodule*** yang dikonfigurasi dalam file `.gitmodules`. Perintah ini menyalin informasi *remote* URL dari `.gitmodules` ke konfigurasi Git lokal (`.git/config`). |
| `git submodule update` | **Mengambil *commit* yang dilacak** untuk *submodule* tersebut dan melakukan *checkout* repositori *submodule* ke *commit* spesifik tersebut. Ini sering dijalankan setelah `git submodule init`. |
| `git submodule update --remote` | **Memperbarui *submodule* ke *commit* terbaru** yang ada di *remote tracking branch* *submodule* tersebut (biasanya `main` atau `master`). Ini memungkinkan Anda untuk maju ke versi terbaru *submodule*. |
| `git submodule status` | **Menampilkan status saat ini** dari semua *submodule*, termasuk *hash* *commit* yang dilacak dan apakah *submodule* tersebut memiliki perubahan lokal yang belum di-*commit*. |
| `git submodule foreach <perintah>` | **Menjalankan perintah Git arbitrer** (`<perintah>`) di dalam setiap *submodule* secara berurutan. Contoh: `git submodule foreach git pull` (untuk menarik semua *submodule*). |
| `git submodule deinit <path>` | **Menghapus *submodule* dari konfigurasi lokal** (menghapus entri dari `.git/config`). Ini adalah langkah pertama dalam proses penghapusan. |

-----

## 🧱 Alur Kerja Dasar *Submodule*

### 1\. Kloning Repositori dengan *Submodule*

Ketika Anda mengkloning repositori yang berisi *submodule*, *submodule* tersebut **tidak akan diunduh secara otomatis**. Anda perlu menjalankannya secara terpisah:

| Perintah | Deskripsi |
| :--- | :--- |
| `git clone --recurse-submodules <url-repo>` | **Mengkloning repositori utama DAN secara otomatis menginisialisasi serta memperbarui semua *submodule*** dalam satu perintah. Ini adalah cara yang direkomendasikan. |
| `git submodule update --init --recursive` | **Menginisialisasi semua *submodule* yang hilang DAN memperbarui *submodule* beserta *submodule* di dalamnya** (bersifat rekursif). Ini sering dijalankan setelah kloning jika Anda lupa menggunakan `--recurse-submodules`. |

### 2\. Memperbarui *Submodule*

Ketika ada *commit* baru di *submodule* yang ingin Anda masukkan ke repositori utama Anda:

1.  **Masuk ke direktori *submodule* dan *pull* perubahan:**
    ```bash
    cd <path-submodule>
    git pull origin main
    ```
2.  **Keluar dan catat perubahan *commit* di repositori utama:**
    ```bash
    cd ..
    git add <path-submodule>
    git commit -m "Update submodule ke commit terbaru"
    ```
    *(Repositori utama sekarang melacak *commit ID* baru dari *submodule*.)*

-----

## 🗑️ Menghapus *Submodule*

Menghapus *submodule* memerlukan beberapa langkah manual karena melibatkan modifikasi pada file konfigurasi:

1.  **Non-inisialisasi *Submodule*:**

    ```bash
    git submodule deinit <path-submodule>
    ```

2.  **Hapus Entri dari Konfigurasi:**
    Hapus baris yang relevan di file **`.gitmodules`** dan **`.git/config`** (jika `deinit` gagal).

3.  **Hapus Direktori *Submodule* dari Indeks:**

    ```bash
    git rm <path-submodule>
    ```

4.  **Hapus direktori fisiknya:**

    ```bash
    rm -rf .git/modules/<path-submodule>
    ```

5.  **Commit Perubahan:**

    ```bash
    git commit -m "Remove submodule <path-submodule>"
    ```

Perintah `git submodule` memberikan kontrol yang tepat atas dependensi, memastikan repositori utama Anda selalu mengunci versi *commit* yang spesifik dari proyek eksternal.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengubah *branch* secara eksplisit, seperti `git switch`?
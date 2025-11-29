Tentu, ini adalah macam-macam perintah `git apply` beserta deskripsinya.

Perintah `git apply` digunakan untuk **menerapkan *patch* atau *diff*** (perbedaan kode) ke file-file di *working directory* Anda. Berbeda dengan `git am` yang berurusan dengan *mailbox* dan membuat *commit*, `git apply` hanya berfokus pada **menerapkan perubahan baris per baris** tanpa menyentuh *staging area* atau membuat *commit* baru secara otomatis.

Ini sangat berguna untuk menguji atau menerapkan perubahan kecil yang dikirimkan dalam format *diff* sederhana.

-----

## 🩹 Perintah Utama `git apply`

| Perintah | Deskripsi |
| :--- | :--- |
| `git apply <file.patch>` | **Menerapkan perubahan** yang terkandung dalam file *patch* (`.diff` atau `.patch`) ke *working directory* Anda. File akan dimodifikasi, tetapi perubahan **belum di-*stage***. |
| `git apply --stat <file.patch>` | **Menampilkan statistik ringkasan** tentang perubahan yang akan diterapkan (berapa banyak file yang diubah, berapa banyak baris ditambahkan/dihapus), **tanpa benar-benar menerapkannya**. |
| `git apply --check <file.patch>` | **Memeriksa apakah *patch* dapat diterapkan** tanpa masalah (konflik). Ini adalah tes keamanan yang baik sebelum Anda menerapkan *patch* secara permanen. Jika ada masalah, Git akan memberikan pesan kesalahan. |
| `git apply -R <file.patch>` atau `git apply --reverse <file.patch>` | **Menerapkan *patch* secara terbalik (reverse)**. Ini berarti membatalkan atau mengembalikan perubahan yang terkandung dalam *patch* tersebut. |
| `git apply --index <file.patch>` | **Menerapkan perubahan dan juga men-*stage* (memasukkannya ke indeks)**. Ini adalah jalan tengah antara `git apply` dasar dan `git am`. Perubahan diterapkan ke *working directory* **dan** langsung masuk ke *staging area*, siap untuk di-*commit*. |

-----

## 🗺️ Opsi Penanganan Lokasi File

Ketika Anda menerapkan *patch*, terkadang jalur file dalam *patch* tidak sesuai dengan struktur direktori Anda. Opsi berikut membantu menangani perbedaan jalur:

| Perintah | Deskripsi |
| :--- | :--- |
| `git apply -p0 <file.patch>` | **Tidak memotong (strip) komponen jalur** file. Digunakan jika jalur dalam *patch* sama persis dengan jalur di *working directory* Anda. (Ini adalah *default* jika *patch* dibuat dengan `git diff`). |
| `git apply -p1 <file.patch>` | **Memotong satu komponen jalur** awal dari file yang disebutkan dalam *patch*. Ini umum digunakan jika *patch* dibuat dari *root* direktori proyek, tetapi Anda berada di *sub-direktori*. |
| `git apply -p2 <file.patch>` | **Memotong dua komponen jalur** awal dari file. Digunakan untuk menyesuaikan jalur file jika ada ketidaksesuaian yang lebih dalam. |

### Contoh Penggunaan

Misalnya, Anda menerima file `bugfix.patch`:

1.  **Cek apakah *patch* bisa diterapkan dengan aman:**
    ```bash
    git apply --check bugfix.patch
    ```
2.  **Terapkan *patch* ke *working directory*:**
    ```bash
    git apply bugfix.patch
    ```
3.  **Setelah diterapkan, Anda harus *commit* secara manual:**
    ```bash
    git add .
    git commit -m "Terapkan perbaikan bug dari patch"
    ```

Apakah Anda ingin tahu tentang perintah `git diff` yang digunakan untuk membuat file *patch* yang dapat diproses oleh `git apply`?
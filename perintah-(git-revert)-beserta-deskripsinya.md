Tentu, ini adalah macam-macam perintah `git revert` beserta deskripsinya.

Perintah `git revert` digunakan untuk **membatalkan perubahan yang diperkenalkan oleh satu atau lebih *commit* yang sudah ada**. Berbeda dengan `git reset` yang menghapus *commit* dari riwayat, `git revert` **membuat *commit* baru** (disebut *revert commit*) yang menerapkan kebalikan dari perubahan *commit* yang Anda batalkan.

Ini menjadikannya perintah yang **sangat aman** untuk membatalkan perubahan, terutama pada *branch* yang sudah dibagikan (*shared branch*), karena ia **tidak menulis ulang riwayat**.

-----

## ↩️ Perintah Utama `git revert`

| Perintah | Deskripsi |
| :--- | :--- |
| `git revert <commit-id>` | **Membatalkan perubahan dari *commit* spesifik** (`<commit-id>`). Git akan membuka editor teks untuk Anda memasukkan pesan untuk *revert commit* baru ini. |
| `git revert HEAD` | **Membatalkan perubahan dari *commit* terakhir** yang Anda buat. |
| `git revert HEAD^` | **Membatalkan perubahan dari *commit* sebelum *commit* terakhir** (`HEAD^`). |
| `git revert <commit-awal>..<commit-akhir>` | **Membatalkan serangkaian *commit*** (dari *commit-awal* hingga *commit-akhir*). Perintah ini akan membuat satu *revert commit* untuk setiap *commit* yang dibatalkan. |
| `git revert -n <commit-id>` atau `git revert --no-commit` | **Membatalkan perubahan dari *commit* tanpa secara otomatis membuat *revert commit***. Perubahan pembatalan hanya ditempatkan di *working directory* dan *staging area* Anda sebagai perubahan yang belum di-*commit*. |
| `git revert -e <commit-id>` atau `git revert --edit` | **Memaksa Git membuka editor** untuk mengedit pesan *revert commit*, bahkan jika opsi `--no-edit` diatur secara *default* di konfigurasi Anda. |
| `git revert --mainline <parent-number> <merge-commit>` | **Digunakan khusus untuk membatalkan *merge commit***. Anda harus menentukan *parent* mana yang merupakan jalur utama (*mainline*) yang ingin Anda pertahankan. Nomor `1` biasanya adalah *branch* tujuan, dan `2` adalah *branch* yang digabungkan. |

-----

## 🧠 Perbedaan `git revert` vs. `git reset`

Memahami perbedaan mendasar ini adalah kunci untuk memilih alat pembatalan yang tepat:

| Fitur | `git revert` | `git reset` |
| :--- | :--- | :--- |
| **Riwayat** | **Tidak Ditulis Ulang** (Aman). Membuat *commit* baru. | **Ditulis Ulang** (Berbahaya pada *shared branch*). Menghapus *commit*. |
| **Tujuan** | Membatalkan *commit* yang sudah dibagikan. | Mengubah riwayat lokal atau membersihkan *staging area*. |
| **Keamanan** | **Sangat Aman**. Data tidak hilang dan dapat didorong. | **Berisiko**. Dapat menyebabkan kehilangan data di repositori *remote* atau lokal. |
| **Output** | *Commit* baru yang membatalkan perubahan. | Memindahkan pointer `HEAD` dan menghapus *commit* lama. |

### 📝 Contoh Alur Kerja

Misalnya, Anda menemukan *bug* yang diperkenalkan oleh *commit* `a1b2c3d` yang sudah didorong ke server:

1.  **Batalkan Perubahan:**

    ```bash
    git revert a1b2c3d
    ```

    *Editor akan terbuka, biasanya dengan pesan seperti:*
    `Revert "Pesan commit a1b2c3d"`

2.  **Commit Revert:**
    Simpan dan tutup editor. *Commit* baru, misalnya `r4e5d6f`, akan dibuat.

3.  **Dorong Perubahan Aman:**

    ```bash
    git push origin main
    ```

    *Riwayat sekarang mencakup *commit* asli (`a1b2c3d`) dan *commit* pembatalannya (`r4e5d6f`).*

`git revert` adalah perintah yang direkomendasikan untuk membatalkan *bug* atau fitur pada proyek yang sudah berproduksi karena sifatnya yang tidak merusak riwayat bersama.
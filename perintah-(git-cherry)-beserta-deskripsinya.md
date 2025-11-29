Tentu, ini adalah macam-macam perintah `git cherry` beserta deskripsinya.

Perintah `git cherry` adalah perintah tingkat lanjut yang digunakan untuk **membandingkan dua rangkaian *commit*** (biasanya dua *branch*) dan **mengidentifikasi *commit* mana yang ada di satu *branch* tetapi belum diterapkan di *branch* yang lain**. Perintah ini sering digunakan sebelum melakukan `git cherry-pick` (mengambil *commit* tertentu) untuk memastikan *commit* yang akan diambil benar-benar belum ada di *branch* tujuan.

Saat dieksekusi, `git cherry` menampilkan *commit-id* yang belum diterapkan, dengan awalan simbol yang menunjukkan statusnya:

-----

## 🍒 Perintah Utama `git cherry`

| Perintah | Deskripsi |
| :--- | :--- |
| `git cherry <upstream> <head>` | **Membandingkan *branch* `<head>`** (biasanya *branch* lokal Anda) **dengan *branch* `<upstream>`** (biasanya *branch* tujuan atau *remote*). Perintah ini akan menampilkan *commit* unik yang ada di `<head>` tetapi belum ada di `<upstream>`. Jika `<head>` dihilangkan, ia menggunakan `HEAD` (branch saat ini). |
| `git cherry -v <upstream>` | **Menampilkan *commit ID* dan juga *subject line* (judul) *commit***. Opsi ini memberikan informasi yang lebih lengkap, mempermudah identifikasi *commit* yang akan di-*cherry-pick*. |

-----

## 🏷️ Simbol *Output* `git cherry`

Hasil dari perintah `git cherry` akan diawali dengan salah satu dari dua simbol berikut untuk setiap *commit* yang unik:

| Simbol | Deskripsi | Status |
| :--- | :--- | :--- |
| `+` | **Berarti *commit* tersebut ada di *branch* lokal** (`<head>`) tetapi **tidak ada** di *branch* pembanding (`<upstream>`). *Commit* ini adalah kandidat utama untuk di-*cherry-pick*. | **Belum Diterapkan** |
| `-` | **Berarti *commit* tersebut ada di *branch* lokal**, dan Git **menemukan *commit* yang secara *patch* identik** (memiliki konten perubahan kode yang sama) di *branch* pembanding. Meskipun *commit ID*-nya berbeda, isinya sama. | **Sudah Diterapkan** |

-----

## 📝 Contoh Penggunaan

Misalnya, Anda berada di *branch* `fitur-baru` dan ingin tahu *commit* mana yang belum ada di *branch* `main`:

1.  **Eksekusi Perintah:**

    ```bash
    git cherry main
    ```

2.  **Contoh Output:**

    ```
    + a1b2c3d4e0f1g2h3i4j5l6m7n8o9p0q1r2s3 (Tambahkan fitur A)
    - t4u5v6w7x8y9z0a1b2c3d4e5f6g7h8i9j0k1 (Perbaiki typo di dokumentasi)
    + l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9 (Update skema database)
    ```

### Interpretasi Hasil

  * *Commit* yang diawali **`+`** (Tambahkan fitur A, Update skema database) adalah *commit* yang **unik** dan **belum ada** di *branch* `main`.
  * *Commit* yang diawali **`-`** (Perbaiki typo di dokumentasi) adalah *commit* yang **sudah ada** di *branch* `main` (kemungkinan di-*cherry-pick* atau di-*merge* sebelumnya), meskipun dengan ID *commit* yang berbeda.

Apakah Anda ingin saya memberikan macam-macam perintah untuk `git cherry-pick`, yaitu perintah yang digunakan untuk menerapkan *commit* yang telah Anda identifikasi?
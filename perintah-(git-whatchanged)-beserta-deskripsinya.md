Tentu, ini adalah macam-macam perintah `git whatchanged` beserta deskripsinya.

Perintah `git whatchanged` adalah perintah lama Git yang fungsinya **sama persis dengan `git log -p` atau `git log --patch`**. Perintah ini digunakan untuk **menampilkan riwayat *commit*** dan **menunjukkan *diff* (perbedaan kode) yang diperkenalkan oleh setiap *commit***.

Meskipun masih ada di Git, **penggunaannya tidak lagi disarankan** karena `git log` menawarkan fungsionalitas yang jauh lebih kaya, lebih fleksibel, dan memiliki opsi pemformatan yang lebih modern.

-----

## 📜 Perintah Utama `git whatchanged`

Karena `git whatchanged` pada dasarnya adalah alias dan pendahulu dari `git log`, sebagian besar opsinya mirip dengan `git log`.

| Perintah | Deskripsi | Setara dengan `git log` |
| :--- | :--- | :--- |
| `git whatchanged` | **Menampilkan riwayat *commit*** dari *branch* saat ini (`HEAD`), **bersama dengan *diff* lengkap** (perubahan baris per baris) yang diperkenalkan oleh setiap *commit*. | `git log -p` |
| `git whatchanged -p` | **Sama seperti perintah di atas**, secara eksplisit menambahkan *patch* (*diff*) ke *output*. | `git log -p` |
| `git whatchanged -n <jumlah>` | **Membatasi *output* hanya pada *commit* terbaru** sebanyak `<jumlah>`. Contoh: `git whatchanged -n 5`. | `git log -5` |
| `git whatchanged <file>` | **Menampilkan *commit* yang memengaruhi file spesifik** (`<file>`), beserta *diff* perubahan pada file tersebut. | `git log -p -- <file>` |
| `git whatchanged --since="2 days ago"` | **Membatasi riwayat** hanya pada *commit* yang dibuat sejak waktu yang ditentukan. | `git log --since="2 days ago"` |
| `git whatchanged -s` | **Menampilkan statistik ringkasan** perubahan (jumlah baris ditambahkan/dihapus), alih-alih menampilkan *diff* baris per baris lengkap. | `git log --stat` |
| `git whatchanged --oneline` | **Menampilkan *commit* dalam format satu baris** (hash pendek dan pesan *commit* baris pertama). Ini bisa digunakan bersamaan dengan `-p`. | `git log --oneline -p` |

-----

## 💡 Mengapa Menggunakan `git log`?

Sangat direkomendasikan untuk menggunakan `git log` alih-alih `git whatchanged` karena:

1.  **Fleksibilitas Pemformatan:** `git log` memiliki opsi pemformatan seperti `--graph`, `--decorate`, dan `--pretty=format:` yang sangat kuat dan tidak tersedia di `git whatchanged`.
2.  **Keterbacaan:** `git log` lebih mudah dikenali dan digunakan oleh mayoritas komunitas Git modern.

Sebagai contoh, untuk mencapai hasil yang sama dengan `git whatchanged`, Anda cukup menjalankan:

```bash
git log -p
```

Perintah `git whatchanged` adalah peninggalan historis, dan semua fungsinya telah diserap dan ditingkatkan oleh perintah `git log`.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mencari *commit* yang hilang (`git reflog`)?
Tentu, ini adalah macam-macam perintah `git add` beserta deskripsinya.

Perintah `git add` adalah perintah penting yang digunakan untuk **menambahkan perubahan** dari *working directory* (direktori kerja) Anda ke **staging area** (area pementasan atau indeks). Area ini adalah tempat Anda memilih perubahan spesifik mana yang akan dimasukkan ke dalam *commit* berikutnya.

---

## ➕ Macam-Macam Perintah `git add`

| Perintah | Deskripsi |
| :--- | :--- |
| `git add <file>` | **Menambahkan perubahan dari satu file spesifik** ke *staging area*. Ini adalah cara paling tepat untuk men-*stage* hanya file tertentu. Contoh: `git add index.html` |
| `git add .` | **Menambahkan semua file dan perubahan baru maupun yang dimodifikasi** di direktori kerja saat ini dan subdirektorinya ke *staging area*. Ini adalah cara cepat yang paling umum digunakan. |
| `git add -A` atau `git add --all` | **Menambahkan semua perubahan (termasuk file yang dihapus)** dari seluruh repositori (mulai dari *root* repositori) ke *staging area*. Perintah ini memastikan Anda menangkap semua penambahan, modifikasi, dan penghapusan di mana pun dalam proyek. |
| `git add -u` atau `git add --update` | **Menambahkan hanya file yang dimodifikasi dan dihapus** ke *staging area*. Perintah ini **mengabaikan file baru** yang belum pernah dilacak sebelumnya. Berguna jika Anda hanya ingin memperbarui file lama. |
| `git add -p` atau `git add --patch` | **Menambahkan perubahan secara interaktif (patch)**. Git akan menampilkan setiap *hunk* (blok perubahan) satu per satu dan meminta Anda untuk memilih apakah akan men-*stage* blok tersebut (`y`), melewatinya (`n`), membagi blok tersebut lebih lanjut (`s`), atau melihat opsi lainnya (`?`). Ini sangat berguna jika Anda hanya ingin men-*stage* sebagian kecil perubahan dalam satu file.  |

---

## 💡 Alur Kerja `git add` dan `git commit`

Memahami *staging area* sangat penting. Berikut adalah alur kerjanya:

1.  **Working Directory:** Tempat Anda membuat dan mengedit file.
2.  **`git add`:** Memindahkan perubahan yang Anda pilih dari *Working Directory* ke **Staging Area**.
3.  **`git commit`:** Mengambil *snapshot* dari semua yang ada di **Staging Area** dan mencatatnya sebagai *commit* baru dalam riwayat Git Anda.

Apakah Anda ingin saya memberikan detail lebih lanjut tentang cara menggunakan `git commit` untuk menyelesaikan proses penyimpanan perubahan?
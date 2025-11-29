Tentu, ini adalah macam-macam perintah `git push` beserta deskripsinya.

Perintah `git push` digunakan untuk **mengirimkan (*upload*) *commit* lokal Anda** ke repositori *remote* (jarak jauh), seperti server GitHub, GitLab, atau repositori pusat tim Anda. Perintah ini adalah cara Anda mempublikasikan pekerjaan Anda agar dapat dilihat dan diakses oleh orang lain.

-----

## 📤 Perintah Utama `git push`

| Perintah | Deskripsi |
| :--- | :--- |
| `git push` | **Mendorong *branch* saat ini** ke *remote* yang telah dikonfigurasi untuk dilacaknya (*upstream*). Jika *upstream* sudah diatur, Git akan tahu *remote* dan *branch* mana yang akan dituju. |
| `git push <remote-name> <branch-name>` | **Mendorong *branch* spesifik** (`<branch-name>`) ke *remote* yang ditentukan (`<remote-name>`). Contoh: `git push origin main`. |
| `git push -u <remote-name> <branch-name>` atau `git push --set-upstream <remote-name> <branch-name>` | **Mendorong *branch* dan mengatur *upstream*** (hubungan pelacakan) untuk *branch* lokal saat ini. Setelah ini, Anda dapat menggunakan `git push` saja. Opsi ini sering digunakan saat pertama kali mendorong *branch* baru. |
| `git push --force` atau `git push -f` | **Memaksa Git untuk menimpa riwayat *branch* *remote*** dengan riwayat *branch* lokal Anda. **Sangat berbahaya** dan harus digunakan dengan sangat hati-hati, terutama pada *branch* bersama, karena dapat menyebabkan hilangnya *commit* bagi rekan kerja. |
| `git push --force-with-lease` | **Opsi dorong paksa yang lebih aman**. Perintah ini akan gagal jika *commit* terbaru di *remote* berbeda dengan yang terakhir Anda lihat (*fetch*). Ini mencegah penimpaan yang tidak disengaja terhadap pekerjaan rekan kerja. |

-----

## 🏷️ Mendorong *Branch* dan *Tag*

| Perintah | Deskripsi |
| :--- | :--- |
| `git push <remote-name> --delete <branch-name>` | **Menghapus *branch* dari repositori *remote***. Anda juga dapat menggunakan sintaks yang lebih eksplisit: `git push origin :nama-branch-yang-dihapus`. |
| `git push --tags` | **Mendorong semua *tag* lokal** ke repositori *remote*. *Tag* tidak didorong secara otomatis. |
| `git push <remote-name> :refs/tags/<tag-name>` | **Menghapus *tag* spesifik** dari repositori *remote*. |

-----

## ⚙️ Opsi Lainnya

| Perintah | Deskripsi |
| :--- | :--- |
| `git push --dry-run` | **Menampilkan apa yang akan terjadi** jika Anda menjalankan perintah *push* tanpa benar-benar mengirimkan data apa pun ke *remote*. Ini adalah tes yang baik sebelum menggunakan `--force`. |
| `git push --no-verify` | **Melewatkan *hook* pra-dorong (*pre-push hook*)** yang mungkin telah dikonfigurasi di repositori. *Hook* ini biasanya menjalankan pengujian atau pemeriksaan gaya kode. |
| `git push <remote-name> --all` | **Mendorong semua *branch* lokal** ke *remote* yang ditentukan. |

### 📝 Contoh Penerapan

1.  **Mendorong *branch* baru dan mengaturnya untuk pelacakan *upstream*:**

    ```bash
    git push -u origin fitur/checkout
    ```

2.  **Mendorong perubahan ke *main* secara paksa (Hanya gunakan jika yakin\!):**

    ```bash
    git push --force origin main
    ```

3.  **Hapus *branch* `old-feature` dari server `origin`:**

    ```bash
    git push origin --delete old-feature
    ```

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mencari *commit* yang hilang (`git reflog`)?
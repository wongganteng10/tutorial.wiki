Tentu, ini adalah macam-macam perintah `git pull` beserta deskripsinya.

Perintah `git pull` adalah perintah yang sering digunakan dalam Git. Fungsi utamanya adalah untuk **mengambil (*fetch*) *commit* baru** dari repositori *remote* (jarak jauh, misalnya `origin`) **DAN menggabungkannya (*merge*)** secara otomatis ke *branch* lokal Anda saat ini.

Singkatnya, `git pull` adalah gabungan dari dua perintah:

1.  `git fetch`
2.  `git merge` (atau `git rebase`, tergantung konfigurasi)

-----

## 📥 Perintah Utama `git pull`

| Perintah | Deskripsi |
| :--- | :--- |
| `git pull` | **Mengambil pembaruan** dari *branch* *remote* yang telah dikonfigurasi untuk melacak *branch* lokal Anda saat ini, **dan menggabungkannya** ke *branch* lokal. (Contoh: Jika Anda berada di `main`, ia akan melakukan `git fetch origin` lalu `git merge origin/main`). |
| `git pull <remote-name>` | **Mengambil pembaruan** dari *remote* yang ditentukan (`<remote-name>`) dan menggabungkannya ke *branch* lokal Anda. |
| `git pull <remote-name> <branch-remote>` | **Mengambil *branch* spesifik** (`<branch-remote>`) dari *remote* yang ditentukan (`<remote-name>`) dan menggabungkannya ke *branch* lokal Anda saat ini. Contoh: `git pull origin develop`. |
| `git pull --rebase` | **Mengambil pembaruan** dari *remote* **DAN menerapkan strategi *rebase*** (bukan *merge*) untuk menyatukan perubahan. Ini menjaga riwayat *commit* tetap linear dan bersih. |
| `git pull --ff-only` | **Memaksa Git hanya melakukan Fast-Forward** (pemindahan *pointer*). Jika penggabungan tidak bisa dilakukan dengan *fast-forward* (yaitu, ada *commit* lokal unik yang belum ada di *remote*), operasi *pull* akan gagal. |

-----

## 🔄 Mengontrol Strategi Penggabungan

Anda dapat mengontrol apakah `git pull` menggunakan *merge* (default) atau *rebase* (riwayat linear) melalui opsi baris perintah atau konfigurasi global/lokal.

| Opsi | Perintah | Deskripsi |
| :--- | :--- | :--- |
| **Pull dengan Merge (Default)** | `git pull` | Jika ada *commit* lokal yang unik, Git akan membuat *merge commit* baru. |
| **Pull dengan Rebase (Linear)** | `git pull --rebase` | Jika ada *commit* lokal, Git akan memindahkan (*rebase*) *commit* lokal Anda **di atas** *commit* yang baru diambil dari *remote*. Ini adalah strategi yang sangat disukai untuk menjaga riwayat yang bersih dan linear, tetapi memerlukan penyelesaian konflik yang lebih hati-hati. |

### Mengatur *Rebase* sebagai *Default*

Anda dapat mengatur `rebase` sebagai perilaku *default* untuk semua `git pull` di semua repositori Anda:

```bash
git config --global pull.rebase true
```

*Setelah ini, setiap kali Anda menjalankan `git pull`, ia akan secara otomatis menjadi `git pull --rebase`.*

-----

## 📝 Contoh Penerapan

1.  **Pull Biasa (Merge):**

    ```bash
    git pull origin main
    ```

    *Mengambil `origin/main` dan menggabungkannya ke `main` lokal Anda.*

2.  **Pull dengan Rebase:**

    ```bash
    git pull --rebase
    ```

    *Mengambil pembaruan dan menempatkan *commit* lokal Anda di atas *commit* yang baru diambil, menghasilkan riwayat linear.*

3.  **Pull dan Prune (Membersihkan Cabang Lama):**
    Meskipun `git pull` tidak memiliki opsi `--prune` sendiri, Anda dapat mengaturnya melalui konfigurasi, atau menjalankannya secara terpisah. Jika Anda sudah mengonfigurasi `fetch.prune` secara global, *pull* akan menjalankannya:

    ```bash
    git config --global fetch.prune true
    # Kemudian jalankan:
    git pull
    ```

    *(Ini akan mengambil data baru dan menghapus *remote-tracking branch* lokal yang sudah tidak ada di *remote*.)*

Apakah Anda tertarik untuk mengetahui macam-macam perintah `git push` yang digunakan untuk mengirimkan perubahan ke *remote*?
Tentu, ini adalah macam-macam perintah `git fetch` beserta deskripsinya.

Perintah `git fetch` digunakan untuk **mengunduh *commit*, *file*, dan *ref* (referensi) baru** dari repositori *remote* (jarak jauh, misalnya di server GitHub, GitLab, atau server internal) **ke repositori lokal Anda**.

Penting untuk dipahami bahwa `git fetch` **hanya mengambil data** dan **tidak memodifikasi** *working directory* atau *branch* lokal Anda. Data yang diambil disimpan sebagai *remote-tracking branches* (cabang pelacakan *remote*, contoh: `origin/main`).

-----

## 📥 Perintah Utama `git fetch`

| Perintah | Deskripsi |
| :--- | :--- |
| `git fetch` | **Mengunduh semua data baru** dari semua *remote* yang dikonfigurasi dalam repositori Anda (misalnya, `origin`, `upstream`). Ini adalah bentuk perintah yang paling umum. |
| `git fetch <remote-name>` | **Mengunduh semua data baru** hanya dari *remote* spesifik yang Anda sebutkan (misalnya, `git fetch origin`). |
| `git fetch <remote-name> <branch-name>` | **Mengunduh *commit* dan *ref* baru** hanya untuk *branch* spesifik dari *remote* yang ditargetkan. Contoh: `git fetch origin feature-baru` |
| `git fetch --prune <remote-name>` atau `git fetch -p <remote-name>` | **Mengunduh data baru DAN menghapus** *remote-tracking branches* lokal yang **tidak lagi ada** di *remote* (misalnya, jika *branch* di server sudah dihapus). |

-----

## ⚙️ Opsi Penyesuaian `git fetch`

Opsi-opsi ini memberikan kontrol lebih besar terhadap apa yang diambil dan bagaimana.

| Opsi | Deskripsi |
| :--- | :--- |
| `git fetch --dry-run` | **Menampilkan apa yang akan diambil** tanpa benar-benar melakukan transfer data. Berguna untuk memverifikasi. |
| `git fetch --tags` | **Mengambil semua *tag* dari *remote*** yang mungkin belum Anda miliki secara lokal. *Tag* tidak selalu diambil secara *default*. |
| `git fetch --no-tags` | **Mengabaikan semua *tag*** yang ada di *remote* saat mengambil data. |
| `git fetch --depth=<n> <remote-name>` | **Mengambil riwayat *commit* hanya sedalam `<n>` terakhir** dari *remote*. Ini membuat *remote-tracking branch* menjadi *shallow* (dangkal), berguna untuk menghemat waktu dan ruang. |
| `git fetch --all` | **Mengunduh semua data dari semua *remote* yang dikonfigurasi** dalam repositori Anda. |

-----

## 🔄 `git fetch` vs. `git pull`

Sangat penting untuk membedakan antara kedua perintah ini:

| Perintah | Tindakan | Hasil pada *Branch* Lokal |
| :--- | :--- | :--- |
| **`git fetch`** | **Mengunduh** *commit* dan *ref* baru. | Data baru disimpan di **`origin/<branch>`** tetapi *branch* lokal Anda **tidak berubah**. |
| **`git pull`** | **Mengunduh** data **DAN** **menggabungkannya** (*merge*) ke *branch* lokal Anda. | Setara dengan menjalankan `git fetch` diikuti oleh `git merge origin/<branch>`. |

### 📝 Contoh Alur Kerja

1.  **Ambil pembaruan terbaru dari server:**

    ```bash
    git fetch origin
    ```

    *(Sekarang, `origin/main` Anda diperbarui, tetapi `main` Anda masih di versi lama.)*

2.  **Cek apa yang baru:**

    ```bash
    git log HEAD..origin/main
    ```

    *(Membandingkan *commit* dari *branch* lokal (`HEAD`) dengan *remote-tracking branch* (`origin/main`).)*

3.  **Gabungkan pembaruan (jika Anda puas):**

    ```bash
    git merge origin/main
    ```

Apakah Anda ingin saya memberikan macam-macam perintah untuk `git pull`?
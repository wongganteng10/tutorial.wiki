Tentu, ini adalah macam-macam perintah `git clone` beserta deskripsinya.

Perintah `git clone` adalah perintah dasar yang digunakan untuk **membuat salinan lokal (repositori) dari repositori Git yang sudah ada** yang biasanya berada di *remote* (server seperti GitHub, GitLab, atau server lokal). Perintah ini secara otomatis mengambil semua file, *branch*, dan riwayat *commit* dari repositori sumber.

-----

## 🏗️ Perintah Utama `git clone`

| Perintah | Deskripsi |
| :--- | :--- |
| `git clone <url-repo>` | **Mengkloning repositori** dari URL yang diberikan. Repositori akan dikloning ke dalam folder baru yang namanya sama dengan nama repositori sumber. |
| `git clone <url-repo> <folder-lokal-baru>` | **Mengkloning repositori** dan menyimpannya ke dalam direktori lokal dengan nama yang Anda tentukan (`<folder-lokal-baru>`). |
| `git clone --bare <url-repo>` | **Membuat salinan *bare* (kosong)** dari repositori. Repositori *bare* adalah salinan yang hanya berisi folder `.git` (metadata dan riwayat), **tanpa** *working directory* (file yang bisa diedit). Ini umumnya digunakan untuk membuat repositori *remote* di server. |
| `git clone --mirror <url-repo>` | **Membuat salinan *mirror* (cermin)** yang hampir sama dengan `--bare`, tetapi juga menyertakan semua *ref* (referensi) *remote* dan memastikan *ref* lokal sama persis dengan *ref* *remote*. Ini ideal untuk membuat *backup* atau cermin yang lengkap. |

-----

## ⚙️ Opsi Penyesuaian `git clone`

Opsi-opsi ini memberikan kontrol atas apa yang dikloning dan seberapa dalam riwayat yang diambil.

| Opsi | Deskripsi |
| :--- | :--- |
| `git clone --depth <jumlah> <url-repo>` | **Melakukan *shallow clone* (kloning dangkal)**. Hanya mengambil riwayat *commit* sedalam `<jumlah>` terakhir, bukan seluruh riwayat. Ini berguna untuk menghemat waktu dan ruang, terutama pada repositori yang sangat besar. Contoh: `git clone --depth 1 <url>` |
| `git clone -b <branch-spesifik> <url-repo>` atau `git clone --branch <branch-spesifik> <url-repo>` | **Hanya mengkloning *branch* tertentu** dan menjadikannya *branch* aktif (*HEAD*) setelah kloning selesai. Semua *branch* lain tetap diambil di latar belakang, tetapi *checkout* akan langsung ke *branch* yang ditentukan. |
| `git clone --single-branch <branch-spesifik> <url-repo>` | **Hanya mengkloning *branch* tertentu** dan **mengabaikan** *branch* lain sepenuhnya. Ini adalah cara yang lebih efisien untuk bekerja hanya pada satu *branch* tanpa riwayat *branch* lainnya. |
| `git clone --no-checkout <url-repo>` | Mengkloning repositori dan riwayatnya, tetapi **tidak melakukan *checkout*** pada *working directory*. Direktori akan dibuat, tetapi kosong, hanya berisi folder `.git`. Anda harus menjalankan `git checkout` secara manual. |
| `git clone --recurse-submodules <url-repo>` | **Mengkloning repositori dan juga secara otomatis mengkloning *submodule* apa pun** yang terdaftar di dalamnya. |

-----

## 📝 Contoh Penerapan

1.  **Kloning ke folder kustom dan hanya mengambil 5 *commit* terakhir:**
    ```bash
    git clone --depth 5 https://github.com/user/project.git my-local-project
    ```
2.  **Kloning dan langsung beralih ke *branch* `development`:**
    ```bash
    git clone -b development https://github.com/user/project.git
    ```

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengambil pembaruan dari repositori *remote*, seperti `git fetch` atau `git pull`?
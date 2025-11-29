Tentu, ini adalah macam-macam perintah `git reset` beserta deskripsinya.

Perintah `git reset` digunakan untuk **mengubah riwayat *commit*** atau **membatalkan perubahan** pada *staging area* atau *working directory* Anda. Ini adalah perintah yang sangat kuat dan dapat merusak jika digunakan pada *commit* yang sudah dibagikan.

`git reset` bekerja dengan memindahkan pointer `HEAD` dan, tergantung pada mode yang Anda pilih, memengaruhi *staging area* (indeks) dan *working directory* Anda.

---

## 🗑️ Mode Utama `git reset`

Perintah `git reset` paling sering digunakan dengan tiga mode utama yang menentukan sejauh mana perubahan dibatalkan:

| Mode | Perintah | Deskripsi | Efek pada 3 Area |
| :--- | :--- | :--- | :--- |
| **`--soft`** | `git reset --soft <commit>` | **Hanya memindahkan pointer `HEAD`** ke *commit* target. Perubahan yang dibatalkan dari *commit* yang hilang **tetap ada di *Staging Area*** (siap untuk di-*commit* ulang). | 🚫 Working Dir, 🟢 Staging Area, ⬅️ HEAD |
| **`--mixed`** (Default) | `git reset --mixed <commit>` atau `git reset <commit>` | **Memindahkan `HEAD` DAN membersihkan *Staging Area***. Perubahan yang dibatalkan dari *commit* yang hilang **dipindahkan ke *Working Directory*** sebagai perubahan yang tidak terlacak (*unstaged*). | 🟢 Working Dir, 🚫 Staging Area, ⬅️ HEAD |
| **`--hard`** | `git reset --hard <commit>` | **Memindahkan `HEAD`, membersihkan *Staging Area*, DAN menghapus semua perubahan** dari *Working Directory*. Ini adalah opsi **yang paling berbahaya** karena secara permanen membuang semua perubahan *unstaged* dan *staged* yang terkait dengan *commit* yang hilang. | 🚫 Working Dir, 🚫 Staging Area, ⬅️ HEAD |

---

## ↩️ Perintah `git reset` (Membatalkan Perubahan)

Perintah ini sering digunakan untuk membatalkan perubahan dalam konteks lokal tanpa mengubah riwayat *commit*:

| Perintah | Deskripsi |
| :--- | :--- |
| `git reset <file>` | **Mengeluarkan file spesifik dari *Staging Area*** (indeks). Perubahan pada file tersebut akan tetap ada di *Working Directory* sebagai perubahan yang tidak terlacak (*unstaged*). Ini adalah singkatan dari `git reset --mixed HEAD <file>`. |
| `git reset --hard` | **Membatalkan semua perubahan** yang belum di-*commit* di *Working Directory* dan *Staging Area* dan mengembalikan status ke *commit* terakhir (`HEAD`). (Gunakan dengan sangat hati-hati). |

---

## 🕰️ Perintah `git reset` (Membatalkan *Commit*)

Perintah ini membatalkan satu atau lebih *commit* terbaru.

| Perintah | Deskripsi |
| :--- | :--- |
| `git reset HEAD~1` | **Membatalkan *commit* terakhir** (`HEAD` bergerak mundur satu *commit*). Karena mode *default* adalah `--mixed`, perubahan dari *commit* tersebut akan dikembalikan ke *Working Directory* sebagai perubahan *unstaged*. |
| `git reset <commit-id>` | **Membatalkan semua *commit* yang terjadi setelah** *commit* spesifik (`<commit-id>`). *HEAD* akan dipindahkan ke *commit ID* tersebut. |
| `git reset --hard origin/main` | **Mengembalikan *branch* lokal Anda** ke status *remote tracking branch* (`origin/main`), membuang semua *commit* lokal dan perubahan yang belum di-*commit*. Ini sering digunakan untuk menyinkronkan dengan *remote* secara paksa. |

### 📝 Catatan Penting: Menggunakan `git reset` dengan Aman

Karena `git reset` menulis ulang riwayat dan berpotensi membuang data (terutama `--hard`), selalu pastikan Anda:

1.  **Hanya menggunakan `--hard`** jika Anda yakin ingin membuang semua perubahan yang belum di-*commit*.
2.  **Menggunakan `git reflog`** sebelum dan sesudah *reset* untuk mencatat *hash* *commit* sebelum pembatalan, sehingga Anda memiliki jalur pemulihan jika terjadi kesalahan. `git reflog` melacak setiap posisi `HEAD` pernah berada.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk membatalkan perubahan secara aman (`git revert`)?
Tentu, ini adalah macam-macam perintah `git rebase` beserta deskripsinya.

Perintah `git rebase` digunakan untuk **memindahkan atau menggabungkan serangkaian *commit* baru** ke *commit* dasar (*base commit*) yang berbeda. Tujuan utamanya adalah untuk **menjaga riwayat *commit* tetap bersih, linear, dan mudah dibaca**, menghindari *merge commit* yang berlebihan.

`Rebase` pada dasarnya "menulis ulang" riwayat *commit* lokal Anda. 

[Image of Git branching model]


---

## 🚀 Perintah Utama `git rebase`

| Perintah | Deskripsi |
| :--- | :--- |
| `git rebase <branch-tujuan>` | **Memindahkan *branch* saat ini** ke atas *branch* tujuan (`<branch-tujuan>`). Semua *commit* unik di *branch* saat ini akan diterapkan ulang (*replayed*) satu per satu di atas *commit* terakhir dari `<branch-tujuan>`. |
| `git rebase <branch-tujuan> <branch-sumber>` | **Menerapkan *commit* dari *branch-sumber*** di atas *branch-tujuan*. Ini akan meninggalkan *branch-sumber* pada posisi lamanya dan hanya menjalankan operasi *rebase* pada *commit* yang akan Anda kerjakan. |
| `git rebase --onto <branch-baru> <branch-lama> <branch-tujuan>` | **Sintaks yang kompleks untuk memotong rentang *commit***. Perintah ini mengambil *commit* antara `<branch-lama>` dan `<branch-tujuan>`, dan menerapkannya di atas `<branch-baru>`. |
| `git pull --rebase` | **Mengambil pembaruan** dari *remote* **DAN menerapkan *rebase*** (*replay* *commit* lokal di atas *commit* *remote* yang baru) alih-alih melakukan *merge* otomatis. Ini adalah praktik terbaik untuk menjaga *branch* tetap bersih. |

---

## 🧠 *Rebase* Interaktif (`git rebase -i`)

Mode interaktif (`-i`) adalah fungsi `rebase` yang paling kuat, memungkinkan Anda untuk memanipulasi *commit* sebelum diterapkan ulang. Setelah perintah ini dijalankan, Git akan membuka editor teks dengan daftar *commit* dan instruksi:

| Perintah | Deskripsi | Aksi |
| :--- | :--- | :--- |
| `git rebase -i <commit-id>` | **Memulai *rebase* interaktif** untuk semua *commit* setelah (`<commit-id>`). | Membuka editor dengan daftar *commit* yang akan diubah. |
| **`pick`** | Biarkan *commit* ini apa adanya. | (*Default*) Pertahankan *commit*. |
| **`reword`** | Pertahankan *commit*, tetapi **ubah pesan *commit***. | Pertahankan *commit*, tetapi jeda untuk mengedit pesan. |
| **`squash`** | **Gabungkan *commit* ini** ke *commit* sebelumnya (`pick` atau `reword`). | Semua *commit* yang di-*squash* digabungkan ke yang di atasnya, dan Anda dapat menulis satu pesan *commit* gabungan. |
| **`fixup`** | Sama dengan *squash*, tetapi **membuang pesan *commit*** dari *commit* yang di-*fixup*. | Menggabungkan ke *commit* di atasnya dan **mempertahankan pesan *commit* yang sudah ada** dari *commit* di atasnya. |
| **`edit`** | Jeda *rebase* setelah menerapkan *commit* ini. | Memungkinkan Anda membuat perubahan kecil, *split commit*, atau memperbaiki *bug* sebelum melanjutkan. |
| **`drop`** | **Hapus *commit* ini** sepenuhnya dari riwayat. | *Commit* akan dibuang. |

---

## 🛑 Mengatasi Konflik dan Melanjutkan *Rebase*

Jika terjadi konflik saat *rebase* (dua *commit* memodifikasi baris kode yang sama), Git akan berhenti dan meminta Anda untuk menyelesaikannya secara manual:

| Perintah | Deskripsi |
| :--- | :--- |
| `git rebase --continue` | **Melanjutkan operasi *rebase*** setelah Anda menyelesaikan konflik (dengan `git add <file>`) dan siap untuk menerapkan *commit* berikutnya. |
| `git rebase --skip` | **Melewatkan *commit* yang berkonflik** sepenuhnya dan melanjutkan ke *commit* berikutnya. Gunakan ini jika *commit* yang berkonflik tidak lagi relevan atau tidak diperlukan. |
| `git rebase --abort` | **Membatalkan seluruh operasi *rebase*** dan mengembalikan *branch* Anda ke status sebelum `git rebase` dimulai. Ini sangat aman untuk digunakan jika Anda merasa *rebase* menjadi terlalu rumit. |

### ⚠️ Peringatan Penting

**Jangan pernah melakukan *rebase* pada *commit* yang sudah didorong (*push*) dan dibagikan (*shared*) dengan orang lain.** Karena `rebase` menulis ulang riwayat, jika Anda me-*rebase* *branch* bersama, rekan kerja Anda akan menghadapi masalah *merge* yang rumit saat mereka mencoba menggabungkan perubahan mereka.
Gunakan `git rebase` hanya pada *branch* lokal yang belum dipublikasikan.
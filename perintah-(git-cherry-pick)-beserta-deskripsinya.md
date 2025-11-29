Tentu, ini adalah macam-macam perintah `git cherry-pick` beserta deskripsinya.

Perintah `git cherry-pick` digunakan untuk **mengambil *commit* tertentu** dari satu *branch* dan **menerapkannya** sebagai *commit* baru pada *branch* lain. Ini berbeda dengan *merge*, yang menggabungkan seluruh riwayat. *Cherry-pick* sangat berguna ketika Anda hanya ingin memindahkan perbaikan *bug* atau fitur kecil tertentu tanpa membawa semua *commit* lain dari *branch* sumber.

-----

## 🍒 Perintah Utama `git cherry-pick`

| Perintah | Deskripsi |
| :--- | :--- |
| `git cherry-pick <commit-id>` | **Menerapkan *commit* spesifik** (`<commit-id>`) ke *branch* Anda saat ini sebagai *commit* baru. *Commit message* dan detail lainnya akan dipertahankan. |
| `git cherry-pick <commit-id-1> <commit-id-2> ...` | **Menerapkan beberapa *commit* secara berurutan.** Git akan mencoba menerapkan *commit-id* satu per satu. |
| `git cherry-pick <commit-awal>..<commit-akhir>` | **Menerapkan semua *commit* dalam rentang yang ditentukan** (tidak termasuk `<commit-awal>`). Rentang ini harus merupakan serangkaian *commit* dalam urutan kronologis. |

-----

## 🛠️ Opsi Modifikasi `git cherry-pick`

Opsi-opsi ini memberikan kontrol lebih besar terhadap cara *commit* baru dibuat.

| Opsi | Deskripsi |
| :--- | :--- |
| `git cherry-pick -e` atau `git cherry-pick --edit` | **Memungkinkan Anda untuk mengedit *commit message* (pesan *commit*)** sebelum *commit* baru dibuat. Ini berguna jika Anda ingin menambahkan konteks baru tentang mengapa perubahan ini di-*cherry-pick*. |
| `git cherry-pick -n` atau `git cherry-pick --no-commit` | **Menerapkan perubahan** dari *commit* sumber ke *working directory* dan *staging area* **tanpa langsung membuat *commit***. Perubahan akan menjadi modifikasi yang siap di-*commit*, memungkinkan Anda untuk menambah atau menggabungkannya dengan perubahan lokal lainnya. |
| `git cherry-pick -x` | **Menambahkan baris `(cherry picked from commit <commit-id>)`** secara otomatis ke *commit message* yang baru. Ini adalah praktik terbaik untuk menjaga transparansi dan melacak asal-usul *commit*. |

-----

## 🛑 Opsi Penanganan Konflik

Jika terjadi konflik saat menerapkan *commit* (karena perubahan yang sama telah diubah di *branch* tujuan), Anda dapat menggunakan perintah berikut setelah menyelesaikan konflik secara manual.

| Perintah | Deskripsi |
| :--- | :--- |
| `git cherry-pick --abort` | **Membatalkan seluruh operasi *cherry-pick*** dan mengembalikan *branch* Anda ke kondisi sebelum perintah `cherry-pick` dimulai. |
| `git cherry-pick --continue` | **Melanjutkan operasi *cherry-pick*** setelah Anda menyelesaikan semua konflik dan menggunakan `git add` pada file yang telah dikoreksi. |
| `git cherry-pick --quit` | **Mengakhiri proses *cherry-pick*** yang sedang berjalan tanpa mengembalikan *state* repositori Anda. File yang dimodifikasi akan tetap ada di *working directory* Anda. |

### 📝 Contoh Alur Kerja

Misalnya, Anda ingin mengambil perbaikan *bug* dari *commit* `f7d2a9b`:

1.  **Pindah ke *branch* tujuan:**
    ```bash
    git switch main
    ```
2.  **Terapkan *commit* spesifik dengan pelacakan asal:**
    ```bash
    git cherry-pick -x f7d2a9b
    ```

Apakah Anda ingin tahu tentang perintah `git rebase` yang juga digunakan untuk memindahkan *commit*, tetapi dalam konteks yang berbeda?
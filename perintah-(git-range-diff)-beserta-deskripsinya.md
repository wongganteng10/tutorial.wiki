Tentu, ini adalah macam-macam perintah `git range-diff` beserta deskripsinya.

Perintah `git range-diff` digunakan untuk **membandingkan dua rentang *commit***. Perintah ini sangat berguna ketika Anda ingin melihat perbedaan antara dua versi dari *branch* yang sama (misalnya, setelah *rebase* atau perubahan riwayat lainnya) atau membandingkan *patch* yang dikirim melalui email dengan *patch* yang sudah diterapkan.

`git range-diff` tidak hanya menampilkan perubahan kode, tetapi juga **perbedaan pada *commit* itu sendiri**, termasuk:

  * *Commit* mana yang ditambahkan/dihapus.
  * *Commit* mana yang diubah pesannya (*amend*) atau dipecah (*split*).
  * *Commit* mana yang sama persis (identik).

-----

## 🔬 Perintah Utama `git range-diff`

`git range-diff` bekerja dengan membandingkan dua set *commit* (rentang A dan rentang B) dan mencoba mencari tahu mana *commit* di A yang "paling cocok" dengan *commit* di B.

| Perintah | Deskripsi |
| :--- | :--- |
| `git range-diff <commit-awal-a>...<commit-akhir-a> <commit-awal-b>...<commit-akhir-b>` | **Sintaks paling lengkap** untuk membandingkan rentang *commit* spesifik A dan B. Rentang ini dapat berupa *branch*, *commit ID*, atau *tag*. |
| `git range-diff <induk-bersama> <branch-1> <branch-2>` | **Sintaks yang lebih umum.** Membandingkan *commit* unik yang ada di *branch-1* dengan *commit* unik yang ada di *branch-2*, relatif terhadap *commit* bersama (`<induk-bersama>`). |
| `git range-diff <branch-lama> <branch-baru>` | **Sintaks yang paling sering digunakan.** Membandingkan *branch* lama dengan *branch* baru. Git secara otomatis akan menemukan *commit* bersama terakhir untuk memulai perbandingan. Ini ideal untuk melihat hasil setelah melakukan **`git rebase`**. |
| `git range-diff @{u} HEAD` | **Membandingkan *branch* lokal saat ini (`HEAD`) dengan *remote upstream*-nya** (`@{u}`). Ini sering digunakan setelah *rebase* lokal untuk melihat perbedaan *commit* sebelum didorong (*push*) secara paksa. |

-----

## 📝 Simbol *Output* `git range-diff`

*Output* `git range-diff` menggunakan simbol di samping setiap *commit* untuk menunjukkan status perubahannya:

| Simbol | Deskripsi | Status |
| :--- | :--- | :--- |
| **`==`** | Kedua *commit* **identik** (memiliki *patch* yang sama persis). | **Sama** |
| **`->`** | *Commit* dari rentang lama diubah menjadi *commit* baru, tetapi dengan **perubahan kecil** (misalnya, pesan *commit* atau sedikit perubahan kode). | **Modifikasi** |
| **`+`** | *Commit* **ditambahkan** di rentang baru (`<branch-baru>`). | **Ditambahkan** |
| **`-`** | *Commit* **dihapus** di rentang baru (`<branch-baru>`). | **Dihapus** |
| **`*`** | Menunjukkan bahwa *commit* dipecah atau diubah menjadi beberapa *commit* baru. | **Kompleks** |

-----

## ⚙️ Opsi Penyesuaian `git range-diff`

| Opsi | Deskripsi |
| :--- | :--- |
| `git range-diff --stat` | **Menampilkan ringkasan statistik** perubahan untuk setiap *commit* yang dimodifikasi, bukan *diff* baris per baris lengkap. |
| `git range-diff --no-color` | **Menghapus pewarnaan** dari *output* terminal. |
| `git range-diff -p` atau `git range-diff --patch` | **Secara eksplisit menampilkan *diff* baris per baris** (perbedaan kode) untuk *commit* yang ditandai sebagai `->` (modifikasi). |
| `git range-diff --no-notes` | **Mengabaikan catatan** yang mungkin melekat pada *commit* (dibuat menggunakan `git notes`) saat melakukan perbandingan. |

### 📝 Contoh Penerapan

Misalnya Anda membuat *branch* `fitur-X` dari `main`. Anda mengerjakan *commit* lalu me-*rebase* *branch* tersebut di atas `main`. Anda ingin melihat apa yang berubah pada *commit*-*commit* Anda sebelum dan sesudah *rebase*:

1.  **Cek *reflog* untuk *commit* sebelum *rebase*:**

    ```bash
    git reflog
    ```

    *Misalnya, *reflog* menunjukkan `fitur-X@{1}` adalah lokasi sebelum *rebase*.*

2.  **Jalankan `range-diff`:**

    ```bash
    git range-diff fitur-X@{1} fitur-X
    ```

    *Output* akan menunjukkan apakah pesan *commit* Anda berubah atau apakah ada *squash/fixup* yang Anda lakukan selama *rebase*.

`git range-diff` adalah alat yang tak ternilai untuk mengaudit riwayat *commit*, terutama sebelum mendorong *rebase* yang berpotensi merusak.

Apakah Anda tertarik untuk mengetahui macam-macam perintah Git yang digunakan untuk mengubah riwayat seperti `git rebase`?
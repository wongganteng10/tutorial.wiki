Tentu, ini adalah macam-macam perintah `git mergetool` beserta deskripsinya.

Perintah `git mergetool` digunakan untuk **meluncurkan alat bantu penggabungan visual eksternal** (*external visual merge tool*) untuk membantu Anda menyelesaikan konflik *merge* yang terjadi selama operasi `git merge`, `git pull`, atau `git rebase`.

Menggunakan alat visual jauh lebih mudah daripada menyelesaikan konflik secara manual dengan mengedit penanda konflik Git (`<<<<<<<`, `=======`, `>>>>>>>`) di editor teks.

-----

## 🛠️ Perintah Utama `git mergetool`

| Perintah | Deskripsi |
| :--- | :--- |
| `git mergetool` | **Meluncurkan alat *merge* visual** yang dikonfigurasi Git untuk setiap file yang mengalami konflik *merge*. Setelah Anda menyelesaikan konflik di alat visual dan menyimpannya, Git akan secara otomatis menandai file tersebut sebagai telah diselesaikan. |
| `git mergetool --tool=<nama-tool>` | **Menentukan alat *merge* visual tertentu** yang akan digunakan untuk sesi ini, menimpa pengaturan *default* global Anda. Contoh: `git mergetool --tool=meld` |
| `git mergetool --no-prompt` | **Meluncurkan alat *merge* secara otomatis** untuk semua file yang berkonflik, tanpa meminta konfirmasi (`Hit enter to start merge tool...`) sebelum membuka setiap file. |
| `git mergetool -y` | **Sama dengan `--no-prompt`**. Opsi singkat untuk menjalankan *mergetool* secara otomatis tanpa jeda interaktif. |
| `git mergetool --tool-help` | **Menampilkan daftar semua alat *merge* visual** yang didukung dan dikenali oleh instalasi Git Anda. |

-----

## 💡 Alur Kerja Penyelesaian Konflik

Berikut adalah langkah-langkah umum yang terjadi saat Anda menggunakan `git mergetool`:

1.  **Konflik Terjadi:**
    Anda menjalankan `git merge` atau `git pull`, dan Git berhenti dengan pesan konflik.

2.  **Mulai Alat Bantuan:**

    ```bash
    git mergetool
    ```

3.  **Di Alat Visual:**
    Alat bantu akan membuka file yang berkonflik. Alat *merge* modern biasanya menampilkan **empat panel**:

      * **Lokal (Ours):** Versi file dari *branch* Anda saat ini (`HEAD`).
      * **Remote (Theirs):** Versi file dari *branch* yang Anda gabungkan.
      * **Basis (Base):** Versi file yang merupakan *common ancestor* (induk bersama) kedua *branch*.
      * **Output (Result):** Panel tempat Anda menggabungkan perubahan yang diinginkan dari Lokal dan Remote.

4.  **Selesaikan Konflik:**
    Anda secara visual memilih baris mana yang ingin Anda pertahankan (Lokal, Remote, atau kombinasi keduanya) di panel Output.

5.  **Selesai dan Simpan:**
    Setelah Anda menyimpan file di alat visual dan menutupnya, Git akan bertanya:

    ```
    Was the merge successful? [y/n]
    ```

    Jika Anda memilih **`y`**, Git akan **otomatis menambahkan (`git add`)** file yang telah diselesaikan tersebut ke *staging area*.

6.  **Lanjutkan *Merge*:**
    Setelah semua file berkonflik diselesaikan, Anda menyelesaikan operasi *merge* dengan:

    ```bash
    git commit
    ```

-----

## ⚙️ Konfigurasi Penting

Untuk menggunakan `git mergetool`, Anda harus mengonfigurasi alat yang ingin Anda gunakan pada tingkat global:

1.  **Mengatur Alat *Merge* Default (Contoh menggunakan Beyond Compare):**

    ```bash
    git config --global merge.tool bc
    ```

2.  **Mengatur Agar *Backup* Dihapus:**
    Secara *default*, `git mergetool` akan membuat salinan *backup* dari file konflik asli (biasanya dengan ekstensi `.orig`). Anda dapat menonaktifkan perilaku ini:

    ```bash
    git config --global mergetool.keepBackup false
    ```

`git mergetool` adalah perintah penyelamat bagi setiap pengembang yang harus berhadapan dengan konflik yang kompleks, menjadikannya bagian penting dari alur kerja kolaboratif Git.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk membandingkan riwayat, seperti `git revert`?
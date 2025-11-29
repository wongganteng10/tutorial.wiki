Tentu, ini adalah macam-macam perintah `git format-patch` beserta deskripsinya.

Perintah `git format-patch` digunakan untuk **menghasilkan *patch* (file perbedaan) dari satu atau serangkaian *commit***, yang dikemas dalam format yang ramah untuk dikirim melalui email (*mailbox format*). File *patch* yang dihasilkan sangat mudah diproses oleh perintah `git am` di repositori lain.

-----

## ✉️ Perintah Utama `git format-patch`

| Perintah | Deskripsi |
| :--- | :--- |
| `git format-patch HEAD~1` | **Membuat satu file *patch*** yang berisi perubahan dari *commit* terakhir. `HEAD~1` berarti *commit* sebelum `HEAD`. |
| `git format-patch HEAD~<n>` | **Membuat *patch* untuk `<n>` *commit* terakhir.** Misalnya, `git format-patch HEAD~3` akan menghasilkan 3 file *patch* (satu untuk setiap *commit*). |
| `git format-patch <commit-id>` | **Membuat *patch* untuk semua *commit* yang ada di *branch* saat ini sejak *commit* spesifik** (`<commit-id>`). *Commit* itu sendiri dikecualikan. |
| `git format-patch <branch-a>..<branch-b>` | **Membuat *patch* untuk semua *commit* yang ada di *branch-b* tetapi tidak ada di *branch-a***. Format ini sangat umum digunakan untuk mengirimkan serangkaian *commit* baru. |
| `git format-patch -o <direktori>` | **Menyimpan file-file *patch* yang dihasilkan** ke dalam direktori spesifik yang ditentukan (`<direktori>`), bukan di direktori kerja saat ini. |

-----

## 🛠️ Opsi Penyesuaian `git format-patch`

Opsi-opsi ini membantu menyesuaikan format dan metadata *patch* untuk memfasilitasi komunikasi melalui email.

| Opsi | Deskripsi |
| :--- | :--- |
| `git format-patch --subject-prefix="PATCH"` | **Mengubah awalan subjek email** dari *default* `[PATCH]` menjadi awalan yang Anda tentukan. |
| `git format-patch --numstat` | **Menambahkan statistik** mengenai perubahan baris (*numstat*) ke dalam *commit message* di bagian isi *patch*. |
| `git format-patch --signature` | **Menambahkan tanda tangan digital** PGP/GPG ke *patch* jika dikonfigurasi. Ini memastikan integritas dan autentisitas *patch*. |
| `git format-patch -n` | **Memaksa penomoran file *patch*** bahkan jika hanya ada satu *commit*. Penamaan file defaultnya adalah `0001-Subject-Line.patch`, `0002-Another-Subject.patch`, dst. |
| `git format-patch --in-reply-to=<message-id>` | **Mengatur header `In-Reply-To`** di file *patch* (untuk email) agar *patch* baru terlihat sebagai balasan dari email tertentu. Ini penting untuk menjaga alur diskusi di *mailing list*. |

-----

## 📝 Contoh Alur Kerja

Anda ingin mengirim tiga *commit* terakhir di *branch* `fitur-X` kepada rekan kerja:

1.  **Pastikan Anda berada di *branch* yang benar:**
    ```bash
    git switch fitur-X
    ```
2.  **Hasilkan 3 *patch* terakhir:**
    ```bash
    git format-patch HEAD~3
    ```

**Output:** Akan dihasilkan tiga file di direktori kerja, misalnya:

```
0001-Add-login-form.patch
0002-Validate-user-input.patch
0003-Fix-typo-on-footer.patch
```

File-file ini kemudian siap dikirim melalui email, dan penerima dapat menggunakan `git am` untuk menerapkannya.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk melihat *log* (riwayat *commit*) seperti `git log`?
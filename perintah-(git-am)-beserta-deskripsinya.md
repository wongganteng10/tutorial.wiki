Tentu, ini adalah macam-macam perintah `git am` beserta deskripsinya.

Perintah `git am` (singkatan dari **Apply Mailbox**) adalah perintah yang cukup spesifik dan tingkat lanjut dalam Git. Fungsi utamanya adalah untuk **menerapkan serangkaian *patch* (perubahan kode) yang dikirimkan dalam format *mailbox* (sering kali melalui *email*) sebagai *commit* baru** pada *branch* lokal Anda.

Perintah ini umumnya digunakan dalam proyek *open-source* besar (seperti Kernel Linux) yang mengelola kontribusi melalui *mailing list* (daftar email) daripada menggunakan *pull request* melalui platform seperti GitHub.

---

## ✉️ Perintah Utama `git am`

Perintah dasar `git am` digunakan untuk membaca file *patch* (yang sering dibuat menggunakan `git format-patch`) dan mengubahnya menjadi *commit* di *branch* saat ini.

| Perintah | Deskripsi |
| :--- | :--- |
| `git am <file.patch>` | **Menerapkan *patch* dari satu file** (`.patch` atau `.mbox` file) ke *branch* saat ini sebagai *commit* baru. *Commit message* dan metadata (seperti *author* dan tanggal) akan diambil dari header *patch*. |
| `git am /path/ke/folder-patch/*.patch` | **Menerapkan serangkaian *patch*** yang ada di dalam sebuah folder. Git akan memprosesnya satu per satu, membuat *commit* untuk setiap *patch*. |
| `git am --abort` | **Membatalkan operasi `git am` yang sedang berlangsung** setelah terjadi konflik. Ini akan mengembalikan *working directory* Anda ke kondisi sebelum `git am` dimulai. |
| `git am --continue` | **Melanjutkan operasi `git am`** setelah Anda menyelesaikan konflik secara manual. Anda harus menjalankan `git add` pada file yang telah dikoreksi sebelum menggunakan perintah ini. |
| `git am --skip` | **Melewati *patch* yang sedang bermasalah** dan melanjutkan ke *patch* berikutnya dalam antrean. *Patch* yang dilewati akan diabaikan dan tidak akan menjadi *commit*. |

---

## 🛠️ Opsi Lanjutan `git am`

| Perintah | Deskripsi |
| :--- | :--- |
| `git am -s` atau `git am --signoff` | Menambahkan baris **`Signed-off-by:`** ke *commit message* yang dibuat. Baris ini sering digunakan untuk menegaskan bahwa kontributor setuju dengan aturan kontribusi proyek. |
| `git am -3` atau `git am --3way` | Saat terjadi konflik, perintah ini akan mencoba untuk menyelesaikannya secara otomatis menggunakan **teknik *3-way merge*** jika memungkinkan. Jika gagal, operasi akan berhenti agar konflik dapat diselesaikan secara manual. |
| `git am --interactive` atau `git am -i` | **Menjalankan operasi secara interaktif**. Git akan menampilkan daftar *patch* dan memungkinkan Anda untuk mengedit, menyusun ulang, atau menghapus *patch* sebelum penerapannya. |

### Perbedaan dengan `git apply`

Perlu dicatat bahwa `git am` berbeda dari `git apply`:
* **`git apply`**: Hanya menerapkan perubahan kode (`diff`) ke *working directory* dan *staging area*, **tanpa** secara otomatis membuat *commit*.
* **`git am`**: Menerapkan *patch* yang berisi **metadata *commit*** (author, message, tanggal) dan langsung **membuat *commit***.

Apakah Anda ingin tahu tentang perintah `git format-patch` yang digunakan untuk membuat *patch* yang dapat diproses oleh `git am`?
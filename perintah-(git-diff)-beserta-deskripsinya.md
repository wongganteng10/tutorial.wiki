Tentu, ini adalah macam-macam perintah `git diff` beserta deskripsinya.

Perintah `git diff` digunakan untuk **menampilkan perbedaan (*difference*)** antara dua *tree* Git, yang bisa berupa perbandingan antara file di *working directory* Anda, *staging area*, *commit*, *branch*, atau bahkan file eksternal. Perintah ini sangat penting untuk meninjau perubahan sebelum Anda men-*stage* atau *commit*.

---

## 🧐 Perintah Utama `git diff` (Perbandingan Umum)

| Perintah | Deskripsi |
| :--- | :--- |
| `git diff` | **Menampilkan perbedaan antara *working directory* dan *staging area*** (indeks). Ini menunjukkan perubahan yang telah Anda buat tetapi belum di-*stage* (*unstaged changes*). |
| `git diff --staged` atau `git diff --cached` | **Menampilkan perbedaan antara *staging area* dan *commit* terakhir (*HEAD*)** di *branch* saat ini. Ini menunjukkan perubahan yang telah Anda siapkan untuk *commit* berikutnya. |
| `git diff HEAD` | **Menampilkan perbedaan antara *working directory* Anda dan *commit* terakhir (*HEAD*)**. Ini mencakup semua perubahan yang belum di-*commit*, baik yang sudah di-*stage* maupun yang belum. |
| `git diff <file>` | **Menampilkan perbedaan untuk satu file spesifik** antara *working directory* dan *staging area*. |

---

## 🌳 Perintah `git diff` (Perbandingan Riwayat)

Perintah-perintah ini membandingkan *commit*, *branch*, atau *tag* dalam riwayat Git Anda.

| Perintah | Deskripsi |
| :--- | :--- |
| `git diff <branch-1> <branch-2>` | **Menampilkan perbedaan antara ujung (*tip*) dari dua *branch***. Ini menunjukkan semua perubahan unik yang ada di *branch-2* tetapi tidak di *branch-1*. |
| `git diff <commit-id-1> <commit-id-2>` | **Menampilkan perbedaan antara dua *commit* spesifik.** |
| `git diff <commit-id> <file>` | **Menampilkan perbedaan file spesifik** antara *working directory* Anda dan versi file pada *commit* tertentu. |
| `git diff <branch>..<branch>` | **Menampilkan perubahan unik** yang ada di *branch* kedua tetapi tidak di *branch* pertama. Format `A..B` berarti semua *commit* yang dapat dijangkau dari `B` tetapi bukan dari `A`. |
| `git diff <commit-awal> ^<commit-akhir>` | **Menampilkan perubahan *commit* tunggal.** Perintah ini membandingkan *commit-akhir* dengan *parent* (*induk*) pertamanya, secara efektif menunjukkan apa yang berubah dalam *commit* itu sendiri. |

---

## ⚙️ Opsi Pemformatan `git diff`

Opsi-opsi ini mengubah cara Git menampilkan *output* perbedaan.

| Opsi | Deskripsi |
| :--- | :--- |
| `git diff --stat` | **Menampilkan ringkasan statistik** perbedaan (berapa banyak file yang diubah, berapa banyak baris ditambahkan/dihapus) daripada menampilkan *diff* baris per baris lengkap. |
| `git diff --color-words` | **Menampilkan *diff* hanya kata per kata** (diwarnai) daripada baris per baris. Ini sangat berguna ketika Anda hanya mengubah beberapa kata dalam baris panjang (misalnya, file Markdown atau JSON). |
| `git diff --name-only` | **Hanya menampilkan nama-nama file** yang berbeda, tanpa detail perubahan baris. |
| `git diff -U<n>` atau `git diff --unified=<n>` | **Mengatur jumlah baris konteks** yang ditampilkan di sekitar perubahan yang sebenarnya. *Default*nya adalah 3. |
| `git diff --no-prefix` | Menghapus awalan `a/` dan `b/` dari nama file dalam *output* *diff*, yang berguna saat membuat *patch* untuk sistem non-Git. |

Apakah Anda ingin tahu tentang perintah `git patch` yang digunakan untuk menerapkan hasil dari `git diff`?
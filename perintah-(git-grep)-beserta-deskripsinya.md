Tentu, ini adalah macam-macam perintah `git grep` beserta deskripsinya.

Perintah `git grep` adalah alat yang sangat efisien untuk **mencari teks atau pola tertentu di dalam file-file yang dilacak oleh Git** pada repositori Anda. Perintah ini jauh lebih cepat daripada alat `grep` standar karena ia bekerja langsung pada *database* objek Git, tidak pada *working directory* Anda.

---

## 🔎 Perintah Utama `git grep`

| Perintah | Deskripsi |
| :--- | :--- |
| `git grep "<pola>"` | **Mencari teks atau pola spesifik** (`<pola>`) di semua file di seluruh *working directory* Anda saat ini. |
| `git grep -n "<pola>"` | Sama seperti di atas, tetapi **menampilkan nomor baris** tempat pola ditemukan. Ini adalah opsi yang sangat umum dan membantu. |
| `git grep -c "<pola>"` | **Hanya menampilkan hitungan (count)** berapa kali pola ditemukan di setiap file yang cocok. |
| `git grep -l "<pola>"` | **Hanya menampilkan nama file** yang mengandung pola tersebut, tanpa detail baris yang cocok. |
| `git grep -w "<pola>"` | **Mencari pola sebagai kata utuh (*word-regexp*)**. Ini menghindari pencocokan jika pola adalah bagian dari kata yang lebih besar. |

---

## 🧠 Pencarian Riwayat dan *Tree*

Perintah ini memungkinkan Anda mencari pola di luar *working directory* saat ini, seperti di *commit* atau *branch* tertentu.

| Perintah | Deskripsi |
| :--- | :--- |
| `git grep "<pola>" HEAD` | **Mencari pola di *commit* terakhir** (`HEAD`) *branch* saat ini. Ini mengabaikan perubahan yang ada di *working directory* dan *staging area*. |
| `git grep "<pola>" <branch-name>` | **Mencari pola pada *commit* terakhir dari *branch* tertentu** (`<branch-name>`). Contoh: `git grep "def login" main` |
| `git grep "<pola>" <commit-id>` | **Mencari pola pada *commit* yang sangat spesifik** yang diidentifikasi oleh ID *commit* (`<commit-id>`). |
| `git grep -e "<pola-1>" --or -e "<pola-2>"` | **Mencari baris yang cocok dengan pola-1 ATAU pola-2.** Secara *default*, `git grep` mencari semua pola secara *AND* jika Anda memberikan lebih dari satu. |
| `git grep --cached "<pola>"` | **Mencari pola hanya di file-file yang ada di *staging area* (indeks).** Ini berguna untuk memeriksa file yang sedang Anda siapkan untuk di-*commit*. |

---

## ⚙️ Opsi Penyesuaian `git grep`

| Opsi | Deskripsi |
| :--- | :--- |
| `git grep -i "<pola>"` atau `git grep --ignore-case` | **Mengabaikan perbedaan huruf besar/kecil** selama pencarian. |
| `git grep -E "<regex>" ` atau `git grep --extended-regexp` | **Menggunakan pola *Extended Regular Expression* (ERE)**, yang lebih kaya fitur daripada *basic* *regexp* (seperti `|` untuk OR). |
| `git grep -F "<string>"` atau `git grep --fixed-strings` | **Memperlakukan pola sebagai string literal** (teks apa adanya) daripada ekspresi reguler. Ini adalah opsi tercepat jika Anda mencari teks biasa. |
| `git grep --and "<pola-1>" "<pola-2>"` | **Mencari file yang mengandung kedua pola** (`<pola-1>` DAN `<pola-2>`) dalam file yang sama. |
| `git grep --open-files` | **Hanya mencari di file-file yang saat ini terbuka** di *working directory* (mengabaikan *tree* Git). |

`git grep` adalah alat yang sangat efisien untuk audit kode dan pencarian fitur/bug karena kecepatannya dalam memproses riwayat Git.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk membandingkan riwayat, seperti `git rebase`?
Tentu, ini adalah macam-macam perintah `git log` beserta deskripsinya.

Perintah `git log` adalah alat yang sangat penting dan serbaguna di Git yang digunakan untuk **menelusuri dan menampilkan riwayat *commit*** repositori Anda. Anda dapat mengontrol *output* log dengan berbagai cara untuk mendapatkan informasi spesifik yang Anda butuhkan.

-----

## 📜 Perintah Utama `git log`

| Perintah | Deskripsi |
| :--- | :--- |
| `git log` | **Menampilkan riwayat *commit* lengkap** dari *branch* saat ini, dimulai dari *commit* terbaru. *Output* standar mencakup *hash* *commit* penuh, nama penulis, tanggal, dan pesan *commit*. |
| `git log -p` atau `git log --patch` | **Menampilkan *diff* (perbedaan kode)** untuk setiap *commit* yang ditampilkan, menunjukkan apa yang sebenarnya diubah di setiap *commit*. |
| `git log -<n>` | **Membatasi *output* hanya pada `<n>` *commit* terakhir.** Contoh: `git log -5` akan menampilkan 5 *commit* terbaru. |
| `git log --stat` | **Menampilkan statistik ringkasan** perubahan di setiap *commit*, termasuk file mana yang dimodifikasi dan berapa banyak baris yang ditambahkan atau dihapus. |
| `git log --all` | **Menampilkan semua *commit* dari semua *branch* dan *tag*** yang ada di repositori Anda. |
| `git log <branch-a>..<branch-b>` | **Menampilkan *commit* yang ada di `<branch-b>` tetapi tidak ada di `<branch-a>`**. Ini sering digunakan untuk melihat *commit* mana yang akan di-*merge* atau di-*pull*. |

-----

## 🎨 Opsi Pemformatan `git log`

Opsi-opsi ini mengubah tata letak dan detail *output* agar lebih mudah dibaca atau diproses.

| Perintah | Deskripsi |
| :--- | :--- |
| `git log --oneline` | **Menampilkan setiap *commit* dalam satu baris** (termasuk *hash* *commit* yang disingkat dan pesan *commit*). Ini adalah format yang paling ringkas. |
| `git log --pretty=format:"<format>"` | **Mengatur format *output* kustom** menggunakan *placeholder* (misalnya: `%h` untuk *hash* singkat, `%an` untuk nama penulis, `%ad` untuk tanggal penulis). |
| `git log --graph` | **Menampilkan riwayat *commit* dalam tampilan ASCII Graph** (grafik pohon), yang membantu memvisualisasikan *branching* dan *merging* antar *commit*.

[Image of Git branching model]
|
| `git log --oneline --graph --decorate` | **Kombinasi yang sangat populer** untuk melihat riwayat: ringkas, berbentuk grafik, dan menunjukkan di mana *branch* dan *tag* berada. |
| `git log --author="<nama>"` | **Hanya menampilkan *commit* yang ditulis oleh penulis spesifik** (`<nama>`). |
| `git log --grep="<pola>"` | **Hanya menampilkan *commit* yang pesan *commit*-nya cocok** dengan pola yang ditentukan. |
| `git log --since="2 weeks ago"` | **Membatasi log** hanya pada *commit* yang dilakukan sejak waktu yang ditentukan. |

-----

## 🔍 Perintah `git log` (Mencari File)

| Perintah | Deskripsi |
| :--- | :--- |
| `git log -- <file>` | **Hanya menampilkan *commit* yang memengaruhi file spesifik** (`<file>`). Ini sangat berguna untuk melihat sejarah perubahan suatu file. |
| `git log --follow <file>` | **Hanya menampilkan *commit* yang memengaruhi file spesifik,** **dan melacak riwayatnya** meskipun nama file tersebut telah diubah (*renamed*) di masa lalu. |
| `git log -S "<kode>"` atau `git log --grep-filter="<kode>"` | **Mencari *commit* yang menambahkan atau menghapus baris yang berisi string** (`<kode>`) tertentu. Ini efektif untuk melacak *commit* yang memperkenalkan atau menghapus fungsi kode tertentu. |

### 📝 Contoh Penerapan

1.  **Lihat riwayat dalam format grafik yang rapi:**

    ```bash
    git log --all --oneline --graph --decorate
    ```
    ```bash
    alias grap="git log --all --graph  --decorate --oneline"
    ```
2.  **Cari semua *commit* yang memengaruhi file `index.js`:**

    ```bash
    git log -- index.js
    ```

3.  **Cari *commit* dari 3 hari terakhir yang memiliki kata "bugfix" di pesannya:**

    ```bash
    git log --since="3 days ago" --grep="bugfix"
    ```
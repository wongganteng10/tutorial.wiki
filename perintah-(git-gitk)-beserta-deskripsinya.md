Tentu, ini adalah macam-macam perintah `gitk` beserta deskripsinya.

Perintah `gitk` adalah sebuah **alat *Graphical User Interface* (GUI) bawaan Git** yang sangat populer, ringan, dan portabel. Tujuan utamanya adalah untuk **menampilkan dan menelusuri riwayat *commit* (log) dari repositori Git secara visual** dan interaktif.

`gitk` menampilkan riwayat dalam tampilan pohon (tree view) yang memudahkan Anda melihat bagaimana *branch* dan *merge* terjadi.

---

## 💻 Perintah Utama `gitk`

| Perintah | Deskripsi |
| :--- | :--- |
| `gitk` | **Meluncurkan `gitk` dan menampilkan riwayat *commit* dari *branch* saat ini** (`HEAD`) dan semua *commit* yang dapat dijangkau dari *HEAD*. |
| `gitk --all` | **Menampilkan riwayat *commit* dari semua *branch*, *remote-tracking branches*, dan *tag* di repositori.** Ini memberikan gambaran menyeluruh tentang seluruh riwayat proyek Anda. |
| `gitk <file>` | **Menampilkan riwayat *commit* yang hanya memengaruhi file spesifik** yang ditentukan. Ini membantu Anda melacak kapan dan bagaimana file tersebut berubah. |
| `gitk <commit-id-1> <commit-id-2>` | **Menampilkan riwayat *commit* yang mencakup kedua *commit* tersebut dan semua *commit* di antaranya.** Ini berguna untuk membandingkan dua titik dalam riwayat. |
| `gitk --since="2 weeks ago"` | **Membatasi riwayat yang ditampilkan** hanya pada *commit* yang terjadi sejak waktu yang ditentukan. |
| `gitk --grep="<pola>"` | **Membatasi riwayat** hanya pada *commit* yang pesan *commit*-nya cocok dengan pola pencarian (`<pola>`) yang Anda berikan. |

---

## 🎨 Tampilan dan Fitur Utama `gitk`

Ketika Anda meluncurkan `gitk`, antarmuka grafisnya terbagi menjadi beberapa panel utama:

1.  **Panel Riwayat (*History Panel*):** Menampilkan daftar *commit* dalam urutan kronologis, digabungkan dengan **garis visual** yang menunjukkan *branch* dan *merge*.
2.  **Panel Rincian *Commit* (*Commit Details Panel*):** Ketika Anda memilih sebuah *commit* di panel riwayat, panel ini menunjukkan metadata *commit* (penulis, tanggal, pesan *commit*).
3.  **Panel *Diff*:** Menampilkan **perbedaan (*diff*)** dari *commit* yang dipilih, menunjukkan baris mana yang ditambahkan, dimodifikasi, atau dihapus dalam *commit* tersebut.

### 📝 Menggunakan `gitk` untuk *Blame*

Meskipun `gitk` tidak secara langsung menjalankan `git blame`, Anda dapat menggunakannya untuk meninjau perubahan baris per baris:

1.  Pilih *commit* yang Anda curigai.
2.  Klik kanan pada file di bagian bawah antarmuka.
3.  Pilih **"Blame"** atau **"View file at this commit"** untuk melihat detail penulis per baris.

`gitk` sangat populer karena ia tidak memerlukan instalasi tambahan selain Git itu sendiri, menjadikannya alat cepat dan andal untuk navigasi riwayat.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk melihat **status** dari *working directory* dan *staging area* Anda, seperti `git status`?
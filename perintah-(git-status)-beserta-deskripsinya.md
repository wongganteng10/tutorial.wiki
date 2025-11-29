Tentu, ini adalah macam-macam perintah `git status` beserta deskripsinya.

Perintah `git status` adalah salah satu perintah Git yang paling sering digunakan. Fungsinya adalah untuk **menampilkan *state* (status)** dari *working directory* dan *staging area* Anda saat ini. Perintah ini memberi tahu Anda tentang:

1.  *Branch* saat ini.
2.  Perubahan yang sudah di-*stage* (siap untuk di-*commit*).
3.  Perubahan yang belum di-*stage* (ada di *working directory* tetapi belum siap di-*commit*).
4.  File yang *tidak terlacak* (*untracked files*).

-----

## 📋 Perintah Utama `git status`

| Perintah | Deskripsi |
| :--- | :--- |
| `git status` | **Menampilkan ringkasan status** secara *default* dalam format panjang (multibarisl). Output-nya dibagi menjadi tiga bagian utama: *Changes to be committed*, *Changes not staged for commit*, dan *Untracked files*. |
| `git status -s` atau `git status --short` | **Menampilkan ringkasan status dalam format singkat** (*single-line*). Ini adalah format yang lebih ringkas dan mudah diproses oleh skrip. |
| `git status -b` atau `git status --branch` | **Menampilkan *branch* saat ini** dan informasi pelacakan *upstream* (*tracking information*) di awal *output*, bahkan saat menggunakan format singkat. |
| `git status -uno` atau `git status --untracked-files=no` | **Mengabaikan file yang *tidak terlacak*** (*untracked files*) dari *output*. Berguna jika Anda memiliki banyak file *log* atau *build* yang tidak relevan. |
| `git status -uall` atau `git status --untracked-files=all` | **Menampilkan semua file yang *tidak terlacak***, termasuk yang ada di subdirektori. Ini adalah *default* yang umum. |
| `git status --ignored` | **Menampilkan file yang *tidak terlacak*** **DAN file yang diabaikan** (*ignored*) yang dicantumkan dalam `.gitignore`. Ini membantu Anda memastikan `.gitignore` Anda berfungsi dengan benar. |

-----

## 📝 Format Singkat (`git status -s`)

Ketika menggunakan `git status -s`, *output* akan menggunakan kode dua kolom:

  * **Kolom Kiri (Indeks/Staging Area):** Menunjukkan status file di *staging area* (siap untuk di-*commit*).
  * **Kolom Kanan (Working Directory):** Menunjukkan status file di *working directory* (belum di-*stage*).

| Kode | Deskripsi | Status |
| :--- | :--- | :--- |
| `??` | *Untracked* | File baru yang belum dilacak. |
| ` A  ` | *Added* | File baru yang sudah di-*stage* (siap di-*commit*). |
| `  M ` | *Modified* | File dimodifikasi di *working directory* tetapi belum di-*stage*. |
| ` M  ` | *Staged Modified* | File dimodifikasi dan sudah di-*stage*. |
| `MM` | *Staged & Unstaged* | File dimodifikasi, sudah di-*stage*, dan dimodifikasi lagi di *working directory*. |
| `  D ` | *Deleted* | File dihapus di *working directory* tetapi belum di-*stage*. |
| ` D  ` | *Staged Deleted* | File dihapus dan sudah di-*stage* (siap di-*commit* penghapusan). |
| ` R  ` | *Renamed* | File diganti namanya dan sudah di-*stage*. |

### Contoh *Output* Singkat:

```bash
$ git status -s
 M index.html  # index.html: Dimodifikasi dan sudah di-stage (kolom kiri 'M')
?? style.css  # style.css: Tidak terlacak (kolom kanan '??')
 M script.js  # script.js: Dimodifikasi, tetapi belum di-stage (kolom kanan 'M')
```

`git status` adalah panduan Anda untuk mengetahui apa yang telah terjadi sejak *commit* terakhir dan bagaimana Anda harus melanjutkan (misalnya, `git add`, `git commit`, atau `git restore`).

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengubah *branch* secara eksplisit, seperti `git switch`?
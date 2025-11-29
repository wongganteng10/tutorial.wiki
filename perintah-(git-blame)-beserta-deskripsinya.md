Tentu, ini adalah macam-macam perintah `git blame` beserta deskripsinya.

Perintah `git blame` digunakan untuk **mengetahui siapa yang terakhir memodifikasi setiap baris kode** dalam sebuah file. Perintah ini menampilkan anotasi baris demi baris, menunjukkan *commit ID*, nama penulis, dan tanggal di mana setiap baris terakhir diubah. Ini adalah alat yang sangat berguna untuk melacak asal-usul *bug* atau memahami alasan di balik suatu perubahan.

-----

## 🕵️ Perintah Utama `git blame`

| Perintah | Deskripsi |
| :--- | :--- |
| `git blame <file>` | **Menampilkan anotasi *blame* lengkap** untuk seluruh file yang ditentukan, baris demi baris. Ini adalah bentuk yang paling umum digunakan. |
| `git blame -L <baris-awal>,<baris-akhir> <file>` | **Membatasi *blame* hanya pada rentang baris tertentu.** Ini sangat berguna untuk berfokus pada bagian kode yang sedang Anda selidiki. Contoh: `git blame -L 10,20 index.js` |
| `git blame -M <file>` | Mengaktifkan **deteksi pemindahan kode** (*M*ove). Git akan mencoba melacak baris yang dipindahkan dari satu file ke file lain (atau dalam file yang sama) dalam riwayat proyek. |
| `git blame -C <file>` | Mengaktifkan **deteksi penyalinan kode** (*C*opy). Git akan mencoba melacak baris yang disalin dari file lain. Menggunakan `-C` dua kali atau tiga kali (misalnya, `-CC`) meningkatkan ketelitian deteksi, tetapi mungkin memperlambat proses. |
| `git blame -w <file>` | **Mengabaikan perubahan *whitespace*** (seperti spasi dan tab) ketika menentukan siapa yang terakhir mengubah baris. Ini sangat membantu jika Anda ingin mengabaikan *commit* pemformatan. |
| `git blame --reverse <commit-awal>..<commit-akhir> <file>` | **Mencari secara terbalik** (dari *commit* terbaru ke yang lebih tua). Ini berguna untuk menemukan kapan suatu baris **ditambahkan** ke dalam rentang *commit* tertentu. |

-----

## ⚙️ Opsi Pemformatan `git blame`

| Opsi | Deskripsi |
| :--- | :--- |
| `git blame --date=local <file>` | Menampilkan **tanggal dan waktu dalam format lokal** Anda, bukan format standar Git (yang bisa berupa UTC atau format standar). |
| `git blame --since=<tanggal> <file>` | **Hanya menampilkan *commit* yang lebih baru** dari tanggal yang ditentukan. Ini membantu menyaring hasil pencarian ke jangka waktu tertentu. |
| `git blame --line-porcelain <file>` | Menampilkan *blame* dalam **format yang lebih stabil dan mudah di-*parse*** oleh skrip (format *porcelain*), bukan format yang ramah manusia (*human-readable*). |

### 📝 Contoh Penerapan

Misalnya, Anda ingin tahu siapa yang terakhir menyentuh baris 50 hingga 75 di file `server.py`:

```bash
git blame -L 50,75 server.py
```

Git akan menampilkan output yang kira-kira seperti ini:

```
^a1b2c3d4 (Nama Penulis 2024-10-25 10:30:00 +0700 50) def handle_request():
 8e9f0g1h (Nama Penulis 2024-11-01 15:45:00 +0700 51)     # logic updated
...
```

Apakah Anda memiliki perintah Git lain yang ingin Anda pelajari, seperti perintah yang digunakan untuk melihat riwayat perubahan (`git log`)?
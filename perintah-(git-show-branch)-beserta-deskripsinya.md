Tentu, ini adalah macam-macam perintah `git show-branch` beserta deskripsinya.

Perintah `git show-branch` digunakan untuk **menampilkan *branch* dan *commit* yang terkait** dalam *format* yang dirancang untuk membantu Anda memvisualisasikan bagaimana *branch* bercabang (*diverge*) dan menyatu (*merge*). Perintah ini menampilkan titik di mana riwayat *branch* yang berbeda bertemu atau berpisah.

Meskipun `git log --graph` lebih populer, `git show-branch` memberikan tampilan yang ringkas dan fokus pada hubungan *ancestor*/*descendant* antar *branch*.

-----

## 🌳 Perintah Utama `git show-branch`

| Perintah | Deskripsi |
| :--- | :--- |
| `git show-branch` | **Menampilkan *commit* yang dapat dijangkau** dari *branch* saat ini (`HEAD`) dan semua *remote-tracking branches* (misalnya, `origin/main`). Ini adalah mode *default* yang sangat berguna untuk melihat bagaimana *branch* lokal Anda dibandingkan dengan *remote*. |
| `git show-branch <branch-1> <branch-2>` | **Membandingkan dua *branch*** (`<branch-1>` dan `<branch-2>`) dan menampilkan daftar *commit* yang unik di setiap *branch*, serta *commit* terakhir yang sama (*common ancestor*). |
| `git show-branch --all` | **Menampilkan semua *branch* dan *tag*** di repositori Anda. |
| `git show-branch --remotes` | **Menampilkan hanya *remote-tracking branches*** (semua *branch* di *remote* yang Anda lacak). |
| `git show-branch --topo-order` | **Menampilkan *commit* dalam urutan topologis** (induk sebelum anak), yang membuat urutan *commit* lebih logis, terutama ketika ada banyak *merge*. |

-----

## 🎨 Tampilan *Output* Khas

*Output* `git show-branch` menggunakan format ASCII yang khas:

1.  **Baris Awal (Header):** Menunjukkan *ref* yang dibandingkan, dengan simbol (biasanya tanda seru `!`, plus `+`, atau bintang `*`) yang ditetapkan untuk setiap *ref*.
2.  **Garis Simbol:** Bagian tengah menampilkan serangkaian simbol di samping setiap *commit*. Posisi simbol menunjukkan *branch* mana yang memiliki *commit* tersebut.

### Contoh Interpretasi:

Bayangkan Anda membandingkan `main` dan `fitur-x`:

```
$ git show-branch main fitur-x
* [main] Commit terakhir di main
 ! [fitur-x] Commit C di fitur-x
--
*+ [main] Commit B (Commit yang sama di kedua branch)
 * [fitur-x] Commit A (Commit yang unik di fitur-x)
```

**Interpretasi:**

  * Garis atas menunjukkan *commit* terakhir di setiap *branch* sebelum mereka berpisah atau bertemu.
  * Garis `*+` menunjukkan *commit* **B** ada di kedua *branch*.
  * Garis `*` di bawahnya menunjukkan *commit* **A** hanya ada di `fitur-x`.

-----

## 🔍 Opsi Pemfilteran

| Perintah | Deskripsi |
| :--- | :--- |
| `git show-branch --sha1-name <branch-1> <branch-2>` | **Menampilkan nama yang disingkat** dari *commit ID* (hash) alih-alih mencoba menampilkan *commit message* lengkap, berguna untuk fokus pada ID *commit*. |
| `git show-branch --list` | **Hanya menampilkan *commit* unik yang ada di setiap *branch***, menyembunyikan *commit* bersama (*common ancestor*). |
| `git show-branch --more=<n>` | **Membatasi jumlah *commit* yang ditampilkan** hingga `<n>` *commit* setelah titik percabangan. |
| `git show-branch --date-order` | **Mengurutkan *commit* berdasarkan tanggal penulis** alih-alih urutan topologis. |

Meskipun `git show-branch` tidak sekuat `git log` dalam hal fleksibilitas format, ia adalah alat yang sangat spesifik dan cepat untuk melihat di mana *branch* Anda menyimpang dari jalur utama.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mencari *commit* yang hilang (`git reflog`)?
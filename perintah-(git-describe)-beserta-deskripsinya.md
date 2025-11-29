Tentu, ini adalah macam-macam perintah `git describe` beserta deskripsinya.

Perintah `git describe` digunakan untuk **menghasilkan nama deskriptif yang mudah dipahami manusia** untuk *commit* apa pun. Nama ini dibuat dengan kombinasi informasi *tag* terbaru yang dapat dijangkau, diikuti dengan jumlah *commit* yang dilakukan sejak *tag* tersebut, dan ID *commit* yang disingkat.

Perintah ini sangat berguna untuk **penamaan versi rilis** yang tidak sama persis dengan *tag* yang ada, tetapi didasarkan pada *tag* tersebut.

-----

## 🏷️ Perintah Utama `git describe`

Sintaks dasar menghasilkan output dalam format: `vA.B-N-gH`

  * `vA.B`: Nama *tag* terdekat (misalnya `v1.2`).
  * `N`: Jumlah *commit* sejak *tag* tersebut.
  * `gH`: Singkatan dari *hash* *commit* itu sendiri.

| Perintah | Deskripsi |
| :--- | :--- |
| `git describe` | **Menampilkan nama deskriptif** untuk *commit* yang sedang aktif (`HEAD`). Jika *HEAD* saat ini adalah *tag*, outputnya hanya nama *tag* tersebut. |
| `git describe --always` | **Menampilkan *hash* *commit* yang disingkat** jika *commit* saat ini tidak memiliki *tag* terdekat. Ini memastikan perintah selalu menghasilkan sesuatu (jika tidak ada *tag*). |
| `git describe <commit-id>` | **Menghasilkan nama deskriptif** untuk *commit* spesifik yang ditentukan oleh `<commit-id>`. |

-----

## 🛠️ Opsi Penyesuaian `git describe`

Opsi-opsi ini memungkinkan Anda mengontrol bagaimana nama deskriptif dihasilkan.

| Opsi | Deskripsi |
| :--- | :--- |
| `git describe --tags` | **Memperhitungkan semua *ref* (referensi) di `refs/tags`** saat mencari *tag* terdekat, bukan hanya *annotated tags* (tag beranotasi) secara *default*. |
| `git describe --all` | **Memperhitungkan semua *ref*** (termasuk *branch* dan *remote-tracking branches*) saat mencari nama terdekat. Ini sangat jarang digunakan, karena *tag* lebih disukai. |
| `git describe --long` | **Selalu menyertakan *hash* *commit* yang disingkat** dalam output, meskipun *commit* yang sedang diperiksa adalah *tag* itu sendiri. Output akan selalu berbentuk: `<tag>-0-g<hash>`. |
| `git describe --abbrev=<n>` | **Menentukan panjang *hash* yang disingkat** (`gH`) dalam output. Secara *default* biasanya 7, tetapi Anda dapat menentukannya dengan `n` digit (misalnya `git describe --abbrev=10`). |
| `git describe --match="<pola>"` | **Hanya mempertimbangkan *tag* yang cocok dengan pola yang diberikan.** Misalnya, `git describe --match="v*.*"`. Ini berguna jika Anda memiliki berbagai jenis *tag* (misalnya *tag* rilis dan *tag* pengujian). |
| `git describe --dirty` | **Menambahkan suffix `-dirty`** jika *working directory* Anda memiliki perubahan yang belum di-*commit*. Ini adalah cara yang baik untuk mengidentifikasi build yang tidak bersih. Contoh: `v1.2-5-ga1b2c3-dirty`. |

### 📝 Contoh Penerapan

Misalnya, *commit* terakhir Anda adalah 5 *commit* setelah *tag* `v2.0.1`.

```bash
git describe 
```

**Output:** `v2.0.1-5-g4a6b1c`

Jika *working directory* Anda kotor (ada perubahan yang belum di-*commit*):

```bash
git describe --dirty
```

**Output:** `v2.0.1-5-g4a6b1c-dirty`

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk membuat dan mengelola *tag* (`git tag`)?
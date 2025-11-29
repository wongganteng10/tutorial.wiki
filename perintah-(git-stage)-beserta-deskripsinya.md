Tentu, ini adalah macam-macam perintah `git stage` beserta deskripsinya.

Perlu diketahui bahwa **`git stage` adalah alias untuk `git add`**. Secara historis, Git menggunakan istilah *staging area* (area pementasan) dan perintah `git add` adalah cara untuk memindahkan perubahan dari *working directory* ke *staging area* tersebut.

Oleh karena itu, perintah `git stage` melakukan hal yang **sama persis** dengan perintah `git add`. Kami akan menyertakan deskripsi untuk kedua sintaks tersebut.

---

## 🟢 Perintah Utama `git stage` / `git add`

| Perintah | Deskripsi |
| :--- | :--- |
| `git stage <file>` atau `git add <file>` | **Menambahkan perubahan dari file spesifik** (`<file>`) ke *staging area*. Perubahan tersebut kini siap untuk dimasukkan ke dalam *commit* berikutnya. |
| `git stage .` atau `git add .` | **Menambahkan semua perubahan** (file baru, modifikasi, dan penghapusan) yang ada di *working directory* saat ini **ke *staging area***. |
| `git stage -A` atau `git add --all` | **Sama seperti `git add .`**, menambahkan semua perubahan (modifikasi, penambahan, dan penghapusan) ke *staging area* di seluruh repositori. |
| `git stage -u` atau `git add --update` | **Hanya menambahkan perubahan pada file yang sudah dilacak** (dimodifikasi atau dihapus). Perintah ini **mengabaikan file baru** yang belum pernah dilacak sebelumnya. |
| `git stage --dry-run` atau `git add -n` | **Menampilkan file mana yang akan di-*stage*** tanpa benar-benar memindahkannya ke *staging area*. Ini berguna untuk memeriksa apa yang akan disertakan sebelum eksekusi. |
| `git stage -f <file>` atau `git add --force <file>` | **Memaksa penambahan file** ke *staging area*, meskipun file tersebut diabaikan (*ignored*) oleh `.gitignore`. |

---

## 🧠 *Staging* Interaktif (`git add -p`)

Ini adalah mode di mana Git memungkinkan Anda meninjau dan memilih perubahan baris per baris.

| Perintah | Deskripsi |
| :--- | :--- |
| `git stage -p` atau `git add -p` | **Memulai mode *staging* interaktif (patch)**. Git akan menampilkan *hunk* (blok perubahan) demi *hunk* dari semua file yang dimodifikasi, dan meminta Anda untuk memilih apakah akan men-*stage* *hunk* tersebut atau tidak. |

### Opsi Interaktif Saat `git add -p`

Saat mode interaktif aktif, Git akan memberi Anda opsi-opsi berikut untuk setiap *hunk* perubahan:

| Opsi | Fungsi |
| :--- | :--- |
| **`y`** | **Yes:** Men-*stage* *hunk* ini. |
| **`n`** | **No:** Mengabaikan *hunk* ini. |
| **`q`** | **Quit:** Keluar, dan jangan men-*stage* *hunk* yang tersisa. |
| **`s`** | **Split:** Mencoba membagi *hunk* yang besar menjadi *hunk* yang lebih kecil untuk *staging* yang lebih detail. |
| **`e`** | **Edit:** Membuka editor untuk memungkinkan Anda mengedit *hunk* secara manual (baris demi baris) sebelum di-*stage*. |
| **`?`** | **Help:** Menampilkan daftar lengkap opsi. |

---

## 📝 Konsep *Staging*

### 1. *Working Directory* (Direktori Kerja)
Ini adalah tempat file yang sedang Anda kerjakan berada. File di sini belum dilacak perubahannya.

### 2. *Staging Area* (Indeks)
Ini adalah "area penampungan" atau "keranjang belanja" Git. Ketika Anda menjalankan `git stage` atau `git add`, Anda memindahkan perubahan ke sini, menandai bahwa perubahan ini akan dimasukkan ke dalam *commit* berikutnya.

### 3. *Repository* (.git)
Ini adalah *database* tempat *commit* Anda disimpan. Ketika Anda menjalankan `git commit`, Git mengambil semua yang ada di *Staging Area* dan menyimpannya sebagai *commit* baru.

Menggunakan `git stage` adalah langkah penting untuk membuat *commit* yang logis dan terpisah, di mana Anda dapat memilih hanya perubahan terkait tertentu untuk dimasukkan bersama-sama.

Apakah Anda ingin saya memberikan macam-macam perintah Git yang digunakan untuk mengubah *branch* secara eksplisit, seperti `git switch`?
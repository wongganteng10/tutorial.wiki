Tentu, ini adalah macam-macam perintah `git bundle` beserta deskripsinya.

Perintah `git bundle` digunakan untuk **mengemas seluruh atau sebagian riwayat Git** ke dalam satu file tunggal yang portabel. File yang dihasilkan (`.bundle`) dapat ditransfer melalui media apa pun (email, USB, FTP) dan kemudian digunakan untuk **mengkloning (clone)** atau **mengambil (pull)** riwayat tersebut ke repositori lain. Ini sangat berguna ketika Anda perlu memindahkan riwayat *commit* antar repositori di lingkungan tanpa koneksi jaringan langsung (air-gapped environments) atau ketika berurusan dengan repositori yang sangat besar.

-----

## 📦 Perintah Utama `git bundle` (Membuat)

Perintah ini digunakan untuk membuat file *bundle*.

| Perintah | Deskripsi |
| :--- | :--- |
| `git bundle create <file.bundle> <ref>` | **Membuat file *bundle* yang berisi seluruh riwayat** dari referensi (`<ref>`) yang ditentukan, seperti nama *branch* (`main`), *tag* (`v1.0`), atau *commit ID* (`HEAD`). |
| `git bundle create <file.bundle> <ref-range>` | **Membuat *bundle* yang hanya berisi *commit* tertentu** di dalam rentang referensi (`<ref-range>`). Format rentang yang umum adalah `A..B`, yang berarti semua *commit* yang dapat dijangkau dari `B` tetapi **tidak** dari `A`. Ini sangat efisien untuk mengirimkan *update* bertahap. |
| `git bundle create <file.bundle> --all` | **Membuat *bundle* yang berisi seluruh riwayat** repositori dan semua *branch* serta *tag* lokal. |
| `git bundle create <file.bundle> --since="1 week ago" <ref>` | **Membuat *bundle* yang berisi *commit* dari `<ref>`** yang lebih baru dari tanggal yang ditentukan. Ini adalah cara lain untuk membatasi ukuran *bundle* yang dibuat. |

### Contoh Pembuatan (Pengiriman Update)

Jika Anda ingin membuat *bundle* yang berisi semua *commit* baru sejak *commit* terakhir yang Anda kirimkan ke repositori rekan kerja (`origin/main`):

```bash
git bundle create updates.bundle origin/main..HEAD
```

*File `updates.bundle` kini berisi semua *commit* yang ada di `HEAD` tetapi tidak ada di `origin/main`.*

-----

## 📥 Perintah Utama `git bundle` (Menerima)

Setelah file *bundle* diterima di repositori target, ia dapat digunakan sebagai sumber data Git seperti repositori *remote* biasa.

| Perintah | Deskripsi |
| :--- | :--- |
| `git bundle verify <file.bundle>` | **Memeriksa integritas file *bundle*** dan memverifikasi bahwa *commit* di dalamnya dapat diterapkan ke repositori saat ini. Ini akan memastikan *bundle* tidak rusak dan riwayatnya kompatibel. |
| `git clone <file.bundle> <folder-baru>` | **Mengkloning repositori** baru dari file *bundle* tersebut. Perintah ini menciptakan direktori baru dan mengambil semua riwayat dari *bundle*. |
| `git fetch <file.bundle> <ref>` | **Mengambil (fetch) *commit* dari *bundle*** ke repositori yang sudah ada. *Commit* akan masuk ke *remote-tracking branch* lokal Anda. |
| `git pull <file.bundle> <ref-lokal>:<ref-remote>` | **Mengambil (fetch) *commit* dari *bundle*** dan **menggabungkannya (*merge*)** ke *branch* lokal Anda. Ini mirip dengan `git pull` dari *remote* biasa. |

### Contoh Penerimaan (Memperbarui Repositori)

Setelah menerima `updates.bundle` di repositori lain:

1.  **Verifikasi:**
    ```bash
    git bundle verify updates.bundle
    ```
2.  **Fetch (mengambil riwayat baru):**
    ```bash
    git fetch updates.bundle main:new-main-from-bundle
    ```
    *(Ini mengambil riwayat dari bundle ke branch lokal baru bernama `new-main-from-bundle`.)*

Apakah Anda ingin saya menjelaskan secara detail bagaimana cara menggunakan `git remote` untuk menambahkan file *bundle* sebagai *remote* yang permanen?
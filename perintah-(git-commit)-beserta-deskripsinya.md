Tentu, ini adalah macam-macam perintah `git commit` beserta deskripsinya.

Perintah `git commit` digunakan untuk **menyimpan *snapshot* permanen** dari semua perubahan yang telah Anda masukkan ke dalam **Staging Area** (indeks) ke riwayat repositori Git Anda. Setiap *commit* memiliki ID unik (hash) dan berisi metadata seperti penulis, tanggal, dan pesan *commit* yang menjelaskan perubahan.

---

## 💾 Perintah Utama `git commit`

| Perintah | Deskripsi |
| :--- | :--- |
| `git commit` | **Membuat *commit* baru.** Perintah ini akan membuka editor teks yang dikonfigurasi Git (seperti Vim, Nano, atau Visual Studio Code) agar Anda dapat menulis *commit message* (pesan *commit*). |
| `git commit -m "<pesan>"` | **Membuat *commit* dengan pesan langsung** dari baris perintah, tanpa membuka editor. Ini paling sering digunakan untuk *commit* singkat dan cepat. |
| `git commit -a` atau `git commit --all` | **Secara otomatis men-*stage* semua file yang sudah dilacak dan dimodifikasi** (tetapi **tidak** file baru yang tidak terlacak), lalu membuat *commit*. Ini menggabungkan `git add .` (untuk file yang dimodifikasi/dihapus) dan `git commit` dalam satu langkah. |
| `git commit -am "<pesan>"` | **Menggabungkan opsi `-a` dan `-m`**. Ini adalah cara cepat yang sangat umum digunakan untuk *commit* semua perubahan file yang dilacak dengan pesan langsung. |
| `git commit --amend` | **Mengubah *commit* terakhir.** Perintah ini akan membuka editor dan memungkinkan Anda **mengubah pesan** dari *commit* terbaru. Anda juga dapat menggunakan opsi ini untuk **menambahkan atau menghapus file** dari *commit* terakhir. Ini efektif mengubah riwayat *commit* Anda. |

---

## 📝 Opsi Penulisan Pesan *Commit*

| Opsi | Deskripsi |
| :--- | :--- |
| `git commit -v` atau `git commit --verbose` | **Menampilkan *diff* (perbedaan kode)** lengkap dari perubahan yang akan di-*commit* di bagian bawah editor *commit message*. Ini berguna sebagai referensi saat Anda menulis pesan. |
| `git commit -F <file>` atau `git commit --file=<file>` | **Mengambil pesan *commit* dari konten file tertentu.** Berguna jika Anda telah menyiapkan pesan *commit* yang panjang dalam file terpisah. |
| `git commit --allow-empty` | **Membuat *commit* kosong** (tidak ada perubahan file). Ini terkadang diperlukan untuk menandai titik tertentu dalam riwayat, seperti awal *branch* rilis. |
| `git commit --author="<Nama Penulis> <email@example.com>"` | **Mengganti informasi penulis** (author) untuk *commit* ini, terlepas dari pengaturan pengguna Git saat ini. |

---

## 🗑️ Pembatalan dan Pengembalian

Meskipun bukan perintah `git commit` secara langsung, ini adalah perintah yang sering digunakan bersamaan untuk mengelola *commit* yang baru dibuat:

| Perintah | Deskripsi |
| :--- | :--- |
| `git reset HEAD~1` | **Membatalkan *commit* terakhir** dan **memindahkan semua perubahan kembali ke *Staging Area***. Anda dapat men-*stage* ulang dan membuat *commit* baru. |
| `git reset --soft HEAD~1` | Sama dengan di atas, tetapi hanya membatalkan *commit*. **Semua perubahan tetap ada di *Staging Area*** (siap untuk di-*commit* ulang). |
| `git reset --hard HEAD~1` | **Membatalkan *commit* terakhir** dan **membuang semua perubahan** dari *working directory* dan *staging area*. Ini sangat merusak dan harus digunakan dengan hati-hati. |

Apakah Anda tertarik untuk mengetahui lebih lanjut tentang *Staging Area* dan bagaimana *commit* dibuat dari *patch* tertentu dalam satu file menggunakan `git add -p`?
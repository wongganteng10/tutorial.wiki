Tentu, ini adalah macam-macam perintah `git config` beserta deskripsinya.

Perintah `git config` digunakan untuk **mengatur variabel konfigurasi** Git pada tiga tingkatan utama (lokal, global, dan sistem). Konfigurasi ini mencakup identitas pengguna, preferensi editor, alias perintah, dan aturan perilaku Git lainnya.

---

## ⚙️ Perintah Utama `git config`

| Perintah | Deskripsi |
| :--- | :--- |
| `git config --list` | **Menampilkan semua variabel konfigurasi** yang efektif di repositori saat ini, termasuk yang berasal dari level sistem, global, dan lokal. |
| `git config <key>` | **Mengambil (get) nilai spesifik** dari variabel konfigurasi yang ditentukan oleh `<key>`. Contoh: `git config user.name` |
| `git config --unset <key>` | **Menghapus variabel konfigurasi** spesifik dari level konfigurasi yang sedang aktif (*default*nya adalah lokal). |
| `git config -e` | **Membuka file konfigurasi** yang sedang aktif dalam editor teks Git. Ini memungkinkan Anda untuk mengedit variabel secara langsung. |

---

## 🌎 Tingkatan Konfigurasi

Variabel konfigurasi dapat disimpan di tiga lokasi, yang menentukan cakupan dan prioritasnya:

| Tingkat | Perintah untuk Mengatur | Lokasi File Konfigurasi | Deskripsi |
| :--- | :--- | :--- | :--- |
| **Lokal** | `git config <key> <value>` | `.git/config` (di dalam repositori) | **Hanya berlaku untuk repositori Git saat ini.** Ini adalah level paling spesifik. |
| **Global** | `git config --global <key> <value>` | `~/.gitconfig` atau `~/.config/git/config` | **Berlaku untuk semua repositori** yang dimiliki oleh pengguna saat ini di sistem operasi tersebut. |
| **Sistem** | `git config --system <key> <value>` | `/etc/gitconfig` | **Berlaku untuk semua pengguna dan semua repositori** di seluruh sistem. Memiliki prioritas paling rendah. |

---

## 👤 Konfigurasi Penting (Identitas)

Ini adalah konfigurasi yang wajib disetel saat pertama kali menggunakan Git:

| Perintah | Deskripsi |
| :--- | :--- |
| `git config --global user.name "Nama Anda"` | **Mengatur nama pengguna** yang akan muncul di semua *commit* Anda (tingkat global). |
| `git config --global user.email "email@anda.com"` | **Mengatur alamat email** yang akan muncul di semua *commit* Anda (tingkat global). |

---

## 🚀 Konfigurasi Penting Lainnya (Alias dan Editor)

| Perintah | Deskripsi |
| :--- | :--- |
| `git config --global core.editor "vim"` | **Menentukan editor teks** yang akan digunakan Git ketika diperlukan (misalnya, untuk menulis *commit message* atau *rebase*). Ganti `"vim"` dengan editor pilihan Anda (misalnya, `"nano"`, `"code --wait"`, dll.). |
| `git config --global alias.ci "commit"` | **Membuat alias** `ci` sebagai singkatan untuk perintah `commit`. Setelah ini, Anda bisa mengetik `git ci -m "Pesan"` alih-alih `git commit -m "Pesan"`. |
| `git config --global alias.co "checkout"` | Membuat alias `co` untuk `checkout`. |
| `git config --global alias.st "status"` | Membuat alias `st` untuk `status`. |
| `git config --global alias.lg "log --oneline --decorate --all --graph"` | Membuat alias `lg` untuk menampilkan riwayat *commit* dalam format grafik yang rapi. |

---

Dengan menggunakan `git config`, Anda dapat menyesuaikan perilaku Git agar sesuai dengan alur kerja dan preferensi pribadi Anda.
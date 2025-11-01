---
# Wiki: Mengunduh Paket di Debian/Ubuntu (`apt`)

## 1. Perintah Umum Unduh Paket
### **Konsep Dasar**
- `apt` dan `apt-get` menyediakan opsi untuk mengunduh paket **tanpa menginstal**.
- File yang diunduh berformat `.deb` dan disimpan di:
  - Lokasi default: `/var/cache/apt/archives/`
  - Lokasi kustom: Bisa diarahkan ke folder tertentu.

### **Perintah Penting**
| Perintah | Deskripsi |
|----------|-----------|
| `apt download <paket>` | Unduh 1 paket saja (tanpa dependensi) ke direktori aktif. |
| `apt-get install --download-only <paket>` | Unduh paket + dependensi ke cache default. |
| `apt depends <paket>` | Lihat daftar dependensi suatu paket. |

---

## 2. Contoh: Unduh Paket `apache2`
### **A. Unduh ke Lokasi Default**
```bash
sudo apt-get install --download-only apache2
```
- **Cek file**:  
  ```bash
  ls /var/cache/apt/archives/*.deb
  ```

### **B. Unduh ke Folder Kustom**
Simpan semua file di folder `~/apache2_offline`:
```bash
mkdir -p ~/apache2_offline
cd ~/apache2_offline
sudo apt-get install --download-only -o Dir::Cache::archives="./" apache2
```
atau

```bash
mkdir -p ~/apache2_offline
cd ~/apache2_offline
sudo apt-get reinstall --download-only -o Dir::Cache::archives="./" apache2 -y
```

### **C. Unduh + Semua Dependensi (Manual)**
Jika opsi `-o Dir::Cache` tidak bekerja, gunakan script berikut:
```bash
mkdir -p ~/apache2_offline
cd ~/apache2_offline
for dep in $(apt-cache depends apache2 | grep -v "^ " | cut -d' ' -f2); do
  apt download $dep
done
```

---

## File Script: `download_apache2.sh`
Buat file berikut untuk mengotomatisasi proses:
```bash
#!/bin/bash

# Script untuk mengunduh apache2 + dependensi ke folder khusus
# Usage: ./download_apache2.sh <target_folder>

TARGET_DIR=${1:-"$HOME/apache2_offline"}

mkdir -p "$TARGET_DIR"
cd "$TARGET_DIR" || exit 1

echo "[+] Mengunduh apache2 dan dependensi..."
sudo apt-get install --download-only -o Dir::Cache::archives="$TARGET_DIR" apache2

if [ $? -eq 0 ]; then
  echo "[+] Berhasil! File disimpan di: $TARGET_DIR"
  ls -lh "$TARGET_DIR"/*.deb
else
  echo "[!] Gagal, coba metode alternatif..."
  for dep in $(apt-cache depends apache2 | grep -v "^ " | cut -d' ' -f2); do
    apt download "$dep" 2>/dev/null
  done
fi
```

### Cara Pakai:
1. Simpan sebagai `download_apache2.sh`
2. Beri izin eksekusi:
   ```bash
   chmod +x download_apache2.sh
   ```
3. Jalankan:
   ```bash
   ./download_apache2.sh /path/to/folder  # Opsional: ganti path
   ```

---

## Catatan
- Untuk instalasi offline, salin seluruh folder `.deb` ke mesin target, lalu:
  ```bash
  sudo dpkg -i *.deb
  ```
- Gunakan `sudo apt-get install -f` jika ada dependensi yang terlewat.

Semoga membantu! 🐧

---
---
---
Berikut contoh **panduan wiki umum** tentang cara **menginstal paket dari repositori lokal di Ubuntu**, yang bisa kamu simpan atau tulis di dokumen panduan server lokalmu:

---

# 🧭 **Instalasi Paket dari Repositori Lokal di Ubuntu**

### 📘 Deskripsi

Repositori lokal digunakan untuk menginstal paket `.deb` tanpa koneksi internet. Metode ini sangat bermanfaat untuk server offline, seperti Ubuntu Server yang tidak memiliki akses jaringan.

---

### 🧱 **Struktur Direktori**

Pastikan semua file `.deb` tersimpan dalam satu folder, misalnya:

```bash
~/apache2_offline/
```

Contoh isi direktori:

```
apache2_2.4.58-1ubuntu8.4_amd64.deb
apache2-bin_2.4.58-1ubuntu8.4_amd64.deb
apache2-data_2.4.58-1ubuntu8.4_all.deb
apache2-utils_2.4.58-1ubuntu8.4_amd64.deb
libapr1t64_1.7.2-3.1ubuntu0.1_amd64.deb
libaprutil1t64_1.6.3-1.1ubuntu7_amd64.deb
...
```

---

### ⚙️ **Langkah-langkah Instalasi**

#### 1. Masuk ke folder repositori lokal

```bash
cd ~/apache2_offline
```

#### 2. Buat file indeks repositori lokal

Gunakan perintah berikut untuk membuat metadata paket:

```bash
dpkg-scanpackages . /dev/null | gzip -9c > Packages.gz
```

> Jika `dpkg-scanpackages` belum ada, install dengan:
>
> ```bash
> sudo apt install dpkg-dev
> ```

#### 3. Tambahkan repositori lokal ke sistem

Tambahkan repositori ke konfigurasi APT:

```bash
echo "deb [trusted=yes] file:$(pwd) ./" | sudo tee /etc/apt/sources.list.d/localrepo.list
```

#### 4. Perbarui daftar paket

```bash
sudo apt update
```

---

### 📦 **Instalasi Paket**

Setelah daftar paket diperbarui, kamu bisa langsung menginstal dengan:

```bash
sudo apt install apache2
```

APT akan otomatis mencari dependensi yang tersedia di folder repositori lokal.

---

### 🧹 **Membersihkan Repositori Lokal**

Jika ingin menghapus repositori lokal:

```bash
sudo rm /etc/apt/sources.list.d/localrepo.list
sudo apt update
```

---

### 💡 **Tips Tambahan**

* Pastikan semua dependensi (misalnya `libapr1t64`, `libaprutil1t64`, `apache2-bin`, dll) tersedia di folder.
* Kamu bisa menggunakan perintah berikut untuk memastikan dependensi sudah lengkap:

  ```bash
  sudo dpkg -i *.deb
  sudo apt --fix-broken install
  ```
* Jika ingin menyimpan repo di media eksternal, gunakan format path seperti:

  ```bash
  deb [trusted=yes] file:/media/user/flashdisk/apache2_offline ./
  ```

---

Apakah kamu ingin saya buatkan versi **markdown (.md)** atau **HTML wiki page**-nya biar bisa langsung kamu jadikan dokumentasi lokal di server?

---
---
---
Baik 👍 berikut panduan **lengkap (seperti wiki)** untuk membuat, mengatur, dan menggunakan **repositori offline APT di Ubuntu**, agar kamu bisa melakukan `apt install` tanpa koneksi internet.
Semua langkah ini akan berjalan **tanpa error `Permission denied`** seperti yang kamu alami tadi.

---

# 🧰 **Panduan Lengkap: Membuat Repositori Offline APT di Ubuntu**

## 📖 1. Tujuan

Repositori offline digunakan untuk menginstal paket `.deb` di sistem Ubuntu tanpa koneksi internet.
Kamu akan membuat direktori khusus yang berisi semua file `.deb`, lalu mengonfigurasinya agar dikenali oleh `apt`.

---

## 📦 2. Persiapan Folder

Buat folder untuk repositori lokal.
📍Disarankan di `/srv/` agar dapat diakses sistem (bukan di `/home/`).

```bash
sudo mkdir -p /srv/repo-offline
```

Salin semua file `.deb` kamu ke folder tersebut:

```bash
sudo cp /path/ke/semua-deb/*.deb /srv/repo-offline/
```

---

## 🧮 3. Buat Daftar Paket (Packages.gz)

Untuk memberi tahu `apt` isi dari repo tersebut, kita perlu membuat file `Packages.gz`.

```bash
cd /srv/repo-offline
sudo apt install dpkg-dev  # jika belum ada
sudo dpkg-scanpackages . /dev/null | gzip -9c > Packages.gz
```

Pastikan berhasil:

```bash
ls /srv/repo-offline
```

Harus muncul file `Packages.gz`.

---

## 🗂️ 4. Tambahkan Repositori ke Sistem

Buat file baru di direktori sumber APT:

```bash
sudo nano /etc/apt/sources.list.d/local-repo.list
```

Isi dengan baris berikut:

```
deb [trusted=yes] file:/srv/repo-offline ./
```

Simpan (Ctrl+O, Enter, Ctrl+X).

---

## 🔐 5. Atur Izin Folder

Pastikan sistem (terutama user `_apt`) bisa membaca folder tersebut:

```bash
sudo chown -R root:root /srv/repo-offline
sudo chmod -R 755 /srv/repo-offline
```

---

## 🔁 6. Perbarui Daftar Paket

Sekarang jalankan:

```bash
sudo apt clean
sudo apt update
```

Jika semua benar, kamu akan melihat pesan seperti:

```
Get:1 file:/srv/repo-offline ./ Packages
Reading package lists... Done
Building dependency tree... Done
```

---

## 💿 7. Gunakan Repositori Offline

Sekarang kamu bisa menginstal paket dari repo itu:

```bash
sudo apt install nama-paket
```

`apt` akan mencari di `/srv/repo-offline` tanpa butuh internet.

---

## ⚙️ 8. (Opsional) Buat Struktur Mirror Seperti Server Resmi

Jika kamu ingin struktur lebih rapi:

```bash
/srv/repo-offline/
├── pool/
│   ├── main/
│   │   ├── a/
│   │   └── b/
├── dists/
│   └── stable/
│       └── main/
│           └── binary-amd64/
│               └── Packages.gz
```

Namun untuk keperluan pelatihan/offline sederhana, struktur datar (semua file `.deb` di satu folder) sudah cukup.

---

## 🧹 9. Memperbarui Repo Jika Ada Paket Baru

Setiap kali kamu menambahkan `.deb` baru ke folder:

```bash
cd /srv/repo-offline
sudo dpkg-scanpackages . /dev/null | gzip -9c > Packages.gz
sudo apt update
```

---

## 🚫 10. Jika Masih Ingin Menyimpan Repo di /home/

Kalau kamu tetap ingin menyimpannya di `/home/ubuntu/apache2_offline`, tambahkan izin khusus:

```bash
sudo setfacl -m u:_apt:rx /home/ubuntu
sudo setfacl -R -m u:_apt:rx /home/ubuntu/apache2_offline
```

Namun **cara paling aman tetap memindahkan ke `/srv/`** seperti langkah 2.

---

## ✅ Hasil Akhir

Jika kamu jalankan:

```bash
sudo apt update
```

Maka hasil yang benar akan seperti ini:

```
Get:1 file:/srv/repo-offline ./ Packages
Reading package lists... Done
```

Dan kamu bisa melakukan instalasi offline tanpa error izin atau file hilang.

---

Apakah kamu ingin saya buatkan **versi PDF panduan ini** supaya bisa kamu simpan dan cetak untuk referensi offline juga?

---
---
---
Oke 👍 berikut panduan **lengkap dari nol** untuk membuat **repositori offline Ubuntu** dengan **struktur resmi seperti server APT (dists/pool)** di direktori `/srv/repo-offline/`.
Panduan ini bisa kamu jalankan langkah demi langkah di Ubuntu — hasil akhirnya persis seperti struktur yang kamu tulis.

---

# 🧰 **Panduan Lengkap Membuat Repositori Offline Ubuntu (Struktur Lengkap)**

---

## 🪣 1. Buat Struktur Direktori

Buat folder utama dan subfolder seperti server resmi:

```bash
sudo mkdir -p /srv/repo-offline/pool/main/a
sudo mkdir -p /srv/repo-offline/pool/main/b
sudo mkdir -p /srv/repo-offline/dists/stable/main/binary-amd64
```

---

## 📦 2. Salin File `.deb` ke Folder `pool`

Masukkan semua file `.deb` ke dalam folder `pool/main/` (boleh di `a` atau `b`, hanya untuk pengelompokan).

Contoh:

```bash
sudo cp /path/ke/file/*.deb /srv/repo-offline/pool/main/a/
```

---

## 🧮 3. Instal Alat Pendukung

Pastikan kamu punya `dpkg-dev` dan `apt-utils`:

```bash
sudo apt install dpkg-dev apt-utils
```

---

## 🧱 4. Buat File `Packages.gz`

Masuk ke direktori utama repo:

```bash
cd /srv/repo-offline
```

Lalu jalankan:

```bash
sudo dpkg-scanpackages pool/main /dev/null | gzip -9c > dists/stable/main/binary-amd64/Packages.gz
```

Verifikasi hasil:

```bash
ls /srv/repo-offline/dists/stable/main/binary-amd64/
```

Harus muncul:

```
Packages.gz
```

---

## 🗂️ 5. Buat File `Release`

Masuk ke folder `dists/stable`:

```bash
cd /srv/repo-offline/dists/stable
```

Buat file `Release` menggunakan `apt-ftparchive`:

```bash
sudo apt-ftparchive release . > Release
```

Cek hasil:

```bash
cat Release
```

Harus ada informasi seperti:

```
Archive: stable
Component: main
Architecture: amd64
```

---

## 🧩 6. Tambahkan ke Sumber APT

Buat file repo lokal:

```bash
sudo nano /etc/apt/sources.list.d/local-repo.list
```

Isi dengan baris:

```
deb [trusted=yes] file:/srv/repo-offline stable main
```

Simpan (Ctrl+O → Enter → Ctrl+X).
---
atau 
```
cd /srv/repo-offline
echo "deb [trusted=yes] file:$(pwd) stable main" | sudo tee /etc/apt/sources.list.d/local-repo.list
```
---

## 🔐 7. Atur Izin Akses

Pastikan folder dapat diakses APT:

```bash
sudo chown -R root:root /srv/repo-offline
sudo chmod -R 755 /srv/repo-offline
sudo setfacl -R -m u:_apt:rx /srv/repo-offline
```

---

## 🔁 8. Perbarui Daftar Paket

```bash
sudo apt clean
sudo apt update
```

Jika konfigurasi benar, hasilnya akan seperti ini:

```
Get:1 file:/srv/repo-offline stable InRelease
Get:2 file:/srv/repo-offline stable/main amd64 Packages
Reading package lists... Done
```

---

## 💿 9. Instal Paket Secara Offline

Sekarang kamu bisa menginstal dari repo offline:

```bash
sudo apt install nama-paket
```

APT akan mengambil paket dari `/srv/repo-offline/pool/main/...`

---

## 🔄 10. Perbarui Jika Ada Paket Baru

Setiap kali kamu menambah atau menghapus `.deb`, jalankan ulang:

```bash
cd /srv/repo-offline
sudo dpkg-scanpackages pool/main /dev/null | gzip -9c > dists/stable/main/binary-amd64/Packages.gz
sudo apt-ftparchive release dists/stable > dists/stable/Release
sudo apt update
```

---

## ✅ **Struktur Akhir**

Setelah semua selesai, struktur repositori kamu akan seperti ini:

```
/srv/repo-offline/
├── pool/
│   ├── main/
│   │   ├── a/
│   │   │   ├── paket1.deb
│   │   │   ├── paket2.deb
│   │   └── b/
│   │       ├── paket3.deb
├── dists/
│   └── stable/
│       └── main/
│           └── binary-amd64/
│               ├── Packages.gz
│       ├── Release
```

---

Apakah kamu ingin saya buatkan **skrip otomatis (bash script)** agar semua langkah ini tinggal dijalankan dengan satu perintah seperti `sudo bash make-offline-repo.sh`?
(Skrip ini akan otomatis membuat folder, scan paket, dan generate file `Release`.)

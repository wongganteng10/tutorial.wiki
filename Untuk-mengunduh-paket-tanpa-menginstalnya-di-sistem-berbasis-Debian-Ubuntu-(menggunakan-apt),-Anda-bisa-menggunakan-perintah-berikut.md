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

## 🧭 **Instalasi Paket dari Repositori Lokal di Ubuntu**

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

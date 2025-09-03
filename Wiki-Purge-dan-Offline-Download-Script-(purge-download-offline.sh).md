Baik 🙂
Kalau kita ingin membuat **nama file script** lebih **deskriptif** dan sesuai dengan fungsinya, saya sarankan mengganti nama **file.sh** menjadi:

**`purge-download-offline.sh`**

Karena script ini melakukan **purge** + **hapus sisa file** + **download paket offline**.
Berikut adalah pembaruan lengkapnya.

---

# **Wiki: Purge & Offline Download Script (`purge-download-offline.sh`)**

## **Deskripsi**

Script **purge-download-offline.sh** dibuat untuk mempermudah proses:

1. **Menghapus paket & dependensinya** (purge).
2. Menghapus folder & file sisa aplikasi.
3. Membersihkan cache `apt`.
4. **Mengunduh ulang** paket dalam bentuk file `.deb` secara **offline**.
5. Menyimpan semua file `.deb` ke dalam folder khusus di `~/offline_packages/`.

---

## **Lokasi Script**

```bash
~/purge-download-offline.sh
```

---

## **Cara Instalasi**

1. Simpan script dengan nama **purge-download-offline.sh**.
2. Beri hak akses eksekusi:

   ```bash
   chmod +x purge-download-offline.sh
   ```

---

## **Cara Penggunaan**

### **Sintaks**

```bash
./purge-download-offline.sh <paket1> <paket2> <paket3> ...
```

### **Contoh**

```bash
./purge-download-offline.sh airgeddon nmap wireshark metasploit
```

Script akan memproses paket **airgeddon**, **nmap**, **wireshark**, dan **metasploit** secara **berurutan**.

---

## **Kode Script Terbaru**

```bash
#!/bin/bash
# =====================================================================================
# Script   : purge-download-offline.sh
# Fungsi   : Purge paket, hapus sisa file, dan download ulang paket secara offline.
# Cara Pakai: ./purge-download-offline.sh paket1 paket2 paket3 ...
# Contoh   : ./purge-download-offline.sh airgeddon nmap wireshark
# =====================================================================================

# Warna-warna untuk tampilan terminal
RED='\033[1;31m'
GREEN='\033[1;32m'
YELLOW='\033[1;33m'
CYAN='\033[1;36m'
RESET='\033[0m'

# Cek apakah user memberikan minimal 1 nama paket
if [ $# -eq 0 ]; then
    echo -e "${RED}Error:${RESET} Tidak ada paket yang diberikan!"
    echo -e "Contoh penggunaan: ${CYAN}$0 airgeddon nmap wireshark${RESET}"
    exit 1
fi

# Buat folder untuk download offline
OFFLINE_DIR="$HOME/offline_packages"
mkdir -p "$OFFLINE_DIR"

# Looping untuk setiap paket yang diberikan
for pkg in "$@"; do
    echo -e "\n${YELLOW}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${RESET}"
    echo -e "${CYAN}  Proses paket: ${GREEN}$pkg${RESET}"
    echo -e "${YELLOW}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${RESET}"

    # 1. Purge paket + auto-remove
    echo -e "${GREEN}[1/5]${RESET} Purging paket: ${CYAN}$pkg${RESET}"
    sudo apt purge --auto-remove -y "$pkg" 2>/dev/null

    # 2. Hapus file dan folder terkait
    echo -e "${GREEN}[2/5]${RESET} Menghapus folder & file terkait..."
    sudo rm -rf "/usr/share/$pkg" "/usr/bin/$pkg" "$HOME/$pkg" 2>/dev/null

    # 3. Bersihkan cache APT
    echo -e "${GREEN}[3/5]${RESET} Membersihkan cache APT..."
    sudo apt clean && sudo apt autoclean && sudo apt autoremove -y

    # 4. Download ulang paket secara offline
    echo -e "${GREEN}[4/5]${RESET} Download paket offline untuk: ${CYAN}$pkg${RESET}"
    mkdir -p "$OFFLINE_DIR/$pkg"
    cd "$OFFLINE_DIR/$pkg" || exit 1
    sudo apt-get install --download-only -o Dir::Cache::archives="./" "$pkg" -y

    # 5. Konfirmasi selesai
    echo -e "${GREEN}[5/5]${RESET} Paket ${CYAN}$pkg${RESET} selesai diproses."
    echo -e "  ↳ File tersimpan di: ${YELLOW}$OFFLINE_DIR/$pkg${RESET}"
done

# Kembali ke folder awal
cd "$HOME" || exit 1

echo -e "\n${GREEN}✅ Semua paket berhasil diproses!${RESET}"
echo -e "Cek folder offline di: ${CYAN}$OFFLINE_DIR${RESET}\n"
```

---

## **Struktur Folder Hasil**

```
~/offline_packages/
├── airgeddon/
│   ├── airgeddon_10.41_all.deb
│   ├── dependensi1.deb
│   └── dependensi2.deb
├── nmap/
│   ├── nmap_7.94_amd64.deb
│   └── dependensi.deb
├── wireshark/
│   ├── wireshark_4.2.2_amd64.deb
│   └── dependensi.deb
└── metasploit/
    ├── metasploit_6.4.0_all.deb
    └── dependensi.deb
```

---

Kalau mau, saya juga bisa buatkan **versi interaktif** untuk script ini,
jadi kamu tidak perlu mengetik nama paket manual — tinggal pilih dari daftar paket populer.

Apakah kamu mau saya buatkan versi interaktifnya sekarang?



***

***

***
Oke, saya paham 😎
Jadi kamu mau supaya **struktur folder offline** dibuat **per paket** dan **versi OS** seperti ini:

```
~/offline_packages
├── airgeddon_offline_kali-linux-2025.2
│   ├── airgeddon_10.41_all.deb
│   └── dependensi.deb
├── nmap_offline_kali-linux-2025.2
│   ├── nmap_7.94_amd64.deb
│   └── dependensi.deb
└── wireshark_offline_kali-linux-2025.2
    ├── wireshark_4.2_amd64.deb
    └── dependensi.deb
```

Berarti **setiap paket** punya **folder sendiri** + **label versi OS**.
Kita perlu modifikasi script supaya:

* Versi OS **diambil otomatis**.
* Setiap paket disimpan di:

  ```
  ~/offline_packages/${pkg}_offline_kali-linux-${OS_VERSION}
  ```
* Script tetap bisa purge + bersihkan cache + download offline.

---

### **Script Final: file.sh**

```bash
#!/bin/bash
# =====================================================================================
# Script   : file.sh
# Fungsi   : Purge paket, hapus sisa file, dan download ulang paket secara offline
#            dengan struktur folder per paket + versi OS.
# Cara Pakai: ./file.sh paket1 paket2 paket3 ...
# Contoh   : ./file.sh airgeddon nmap wireshark
# =====================================================================================

# Warna terminal
RED='\033[1;31m'
GREEN='\033[1;32m'
YELLOW='\033[1;33m'
CYAN='\033[1;36m'
RESET='\033[0m'

# Cek apakah user memberikan minimal 1 nama paket
if [ $# -eq 0 ]; then
    echo -e "${RED}Error:${RESET} Tidak ada paket yang diberikan!"
    echo -e "Contoh penggunaan: ${CYAN}$0 airgeddon nmap wireshark${RESET}"
    exit 1
fi

# Ambil versi OS (contoh: 2025.2)
OS_VERSION=$(grep "VERSION_ID" /etc/os-release | cut -d= -f2 | tr -d '"')

# Buat folder utama offline
BASE_OFFLINE_DIR="$HOME/offline_packages"
mkdir -p "$BASE_OFFLINE_DIR"

# Looping untuk setiap paket
for pkg in "$@"; do
    echo -e "\n${YELLOW}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${RESET}"
    echo -e "${CYAN}  Proses paket: ${GREEN}$pkg${RESET}"
    echo -e "${YELLOW}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${RESET}"

    # Nama folder paket offline + versi OS
    PKG_OFFLINE_DIR="$BASE_OFFLINE_DIR/${pkg}_offline_kali-linux-${OS_VERSION}"

    # 1. Purge paket + auto-remove
    echo -e "${GREEN}[1/5]${RESET} Purging paket: ${CYAN}$pkg${RESET}"
    sudo apt purge --auto-remove -y "$pkg" 2>/dev/null

    # 2. Hapus file & folder terkait
    echo -e "${GREEN}[2/5]${RESET} Menghapus folder & file terkait..."
    sudo rm -rf "/usr/share/$pkg" "/usr/bin/$pkg" "$HOME/$pkg" 2>/dev/null

    # 3. Bersihkan cache APT
    echo -e "${GREEN}[3/5]${RESET} Membersihkan cache APT..."
    sudo apt clean && sudo apt autoclean && sudo apt autoremove -y

    # 4. Download ulang paket ke folder khusus
    echo -e "${GREEN}[4/5]${RESET} Download paket offline untuk: ${CYAN}$pkg${RESET}"
    mkdir -p "$PKG_OFFLINE_DIR"
    cd "$PKG_OFFLINE_DIR" || exit 1
    sudo apt-get install --download-only -o Dir::Cache::archives="./" "$pkg" -y

    # 5. Konfirmasi selesai
    echo -e "${GREEN}[5/5]${RESET} Paket ${CYAN}$pkg${RESET} selesai diproses."
    echo -e "  ↳ File tersimpan di: ${YELLOW}$PKG_OFFLINE_DIR${RESET}"
done

# Kembali ke folder awal
cd "$HOME" || exit 1

echo -e "\n${GREEN}✅ Semua paket berhasil diproses!${RESET}"
echo -e "Cek semua file offline di: ${CYAN}$BASE_OFFLINE_DIR${RESET}\n"
```

---

### **Perbedaan dengan Script Sebelumnya**

| Fitur            | Script Lama                         | Script Baru ✅                                      |
| ---------------- | ----------------------------------- | -------------------------------------------------- |
| Struktur folder  | Semua paket digabung dalam 1 folder | Tiap paket punya folder sendiri                    |
| Nama folder      | `~/offline_packages/pkg`            | `~/offline_packages/pkg_offline_kali-linux-2025.2` |
| Deteksi versi OS | Opsional                            | Otomatis dari `/etc/os-release`                    |
| Tampilan output  | Standar                             | Lebih informatif                                   |

---

### **Contoh Penggunaan**

```bash
./file.sh airgeddon nmap wireshark
```

Hasilnya:

```
~/offline_packages
├── airgeddon_offline_kali-linux-2025.2
│   ├── airgeddon_10.41_all.deb
│   └── dependensi.deb
├── nmap_offline_kali-linux-2025.2
│   ├── nmap_7.94_amd64.deb
│   └── dependensi.deb
└── wireshark_offline_kali-linux-2025.2
    ├── wireshark_4.2_amd64.deb
    └── dependensi.deb
```

---

Kalau mau, saya bisa **tambahkan fitur instalasi offline**:

* Kalau kamu punya folder seperti di atas, nanti cukup jalankan:

  ```bash
  ./file.sh --install-offline airgeddon nmap
  ```
* Maka semua `.deb` di dalam folder akan otomatis diinstal tanpa koneksi internet.

Apakah mau saya tambahkan fitur **install offline** juga?
Kalau iya, scriptnya akan lebih powerful: purge + download + install.
Mau?

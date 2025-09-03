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

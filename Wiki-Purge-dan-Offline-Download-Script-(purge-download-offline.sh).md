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
## **Script Manual**

```bash
sudo apt purge --auto-remove airgeddon
sudo apt autoremove --purge
sudo rm -rf /usr/share/airgeddon /usr/bin/airgeddon ~/airgeddon
sudo apt clean && sudo apt autoclean


mkdir -p ~/airgeddon_offline
cd ~/airgeddon_offline
sudo apt-get install --download-only -o Dir::Cache::archives="./" airgeddon -y
sudo apt clean && sudo apt autoremove -y && sudo apt autoclean 
```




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


***

***

***
Oke, saya paham 😎
Kita akan bikin **script bash all-in-one** dengan opsi **help**, **purge**, **download-only**, dan **install offline**.
Script ini fleksibel, jadi kamu bisa pilih mode sesuai kebutuhan.

---

## **Fitur Script Baru**

| Opsi            | Fungsi                                                                  | Contoh Perintah               |
| --------------- | ----------------------------------------------------------------------- | ----------------------------- |
| `-h` / `--help` | Menampilkan bantuan / panduan penggunaan                                | `./file.sh -h`                |
| `-p`            | Purge paket + hapus file + bersihkan cache                              | `./file.sh -p airgeddon nmap` |
| `-d`            | Download paket **offline only** (tanpa install)                         | `./file.sh -d airgeddon nmap` |
| `-i`            | Install paket **offline** dari folder `.deb` sesuai struktur versi Kali | `./file.sh -i airgeddon nmap` |
| Kombinasi       | Bisa digabung, misalnya purge + download sekaligus                      | `./file.sh -p -d airgeddon`   |

---

## **Script Final: file.sh**

```bash
#!/bin/bash
# =====================================================================================
# Script   : file.sh
# Fungsi   : Purge, Download Offline, dan Install Offline Paket di Kali Linux
# Cara Pakai: 
#   ./file.sh [opsi] paket1 paket2 paket3 ...
# =====================================================================================

# Warna Terminal
RED='\033[1;31m'
GREEN='\033[1;32m'
YELLOW='\033[1;33m'
CYAN='\033[1;36m'
RESET='\033[0m'

# Ambil versi OS (contoh: 2025.2)
OS_VERSION=$(grep "VERSION_ID" /etc/os-release | cut -d= -f2 | tr -d '"')

# Folder utama untuk paket offline
BASE_OFFLINE_DIR="$HOME/offline_packages"

# Fungsi bantuan
show_help() {
    echo -e "${CYAN}Usage:${RESET} ./file.sh [opsi] paket1 paket2 ..."
    echo -e "\n${YELLOW}Opsi:${RESET}"
    echo -e "  ${GREEN}-h${RESET}, ${GREEN}--help${RESET}      : Menampilkan pesan bantuan"
    echo -e "  ${GREEN}-p${RESET}               : Purge paket (hapus + auto-remove + clean)"
    echo -e "  ${GREEN}-d${RESET}               : Download paket untuk instalasi offline"
    echo -e "  ${GREEN}-i${RESET}               : Install paket dari file .deb offline"
    echo -e "\n${YELLOW}Contoh:${RESET}"
    echo -e "  ./file.sh -p airgeddon nmap"
    echo -e "  ./file.sh -d wireshark"
    echo -e "  ./file.sh -i airgeddon"
    echo -e "  ./file.sh -p -d nmap"
    exit 0
}

# Parsing opsi
PURGE=false
DOWNLOAD=false
INSTALL=false

while [[ "$1" =~ ^- ]]; do
    case "$1" in
        -h|--help) show_help ;;
        -p) PURGE=true ;;
        -d) DOWNLOAD=true ;;
        -i) INSTALL=true ;;
        --) shift; break ;;
        *) echo -e "${RED}Error:${RESET} Opsi tidak dikenal: $1"; exit 1 ;;
    esac
    shift
done

# Cek apakah ada nama paket setelah opsi
if [ $# -eq 0 ]; then
    echo -e "${RED}Error:${RESET} Tidak ada nama paket!"
    echo -e "Gunakan ${CYAN}-h${RESET} untuk bantuan."
    exit 1
fi

# Looping untuk setiap paket
for pkg in "$@"; do
    echo -e "\n${YELLOW}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${RESET}"
    echo -e "${CYAN}  Proses paket: ${GREEN}$pkg${RESET}"
    echo -e "${YELLOW}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${RESET}"

    PKG_OFFLINE_DIR="$BASE_OFFLINE_DIR/${pkg}_offline_kali-linux-${OS_VERSION}"
    mkdir -p "$PKG_OFFLINE_DIR"

    # 1. Purge paket
    if [ "$PURGE" = true ]; then
        echo -e "${GREEN}[1]${RESET} Purging paket: ${CYAN}$pkg${RESET}"
        sudo apt purge --auto-remove -y "$pkg" 2>/dev/null
        sudo rm -rf "/usr/share/$pkg" "/usr/bin/$pkg" "$HOME/$pkg" 2>/dev/null
        sudo apt clean && sudo apt autoclean && sudo apt autoremove -y
        echo -e "    ${GREEN}✓ Purge selesai${RESET}"
    fi

    # 2. Download paket offline
    if [ "$DOWNLOAD" = true ]; then
        echo -e "${GREEN}[2]${RESET} Download paket offline: ${CYAN}$pkg${RESET}"
        cd "$PKG_OFFLINE_DIR" || exit 1
        sudo apt-get install --download-only -o Dir::Cache::archives="./" "$pkg" -y
        echo -e "    ${GREEN}✓ File tersimpan di:${RESET} ${YELLOW}$PKG_OFFLINE_DIR${RESET}"
    fi

    # 3. Install paket offline
    if [ "$INSTALL" = true ]; then
        echo -e "${GREEN}[3]${RESET} Install paket offline: ${CYAN}$pkg${RESET}"
        if [ -d "$PKG_OFFLINE_DIR" ]; then
            sudo dpkg -i "$PKG_OFFLINE_DIR"/*.deb
            sudo apt --fix-broken install -y
            echo -e "    ${GREEN}✓ Install offline selesai${RESET}"
        else
            echo -e "    ${RED}✗ Folder offline tidak ditemukan:${RESET} $PKG_OFFLINE_DIR"
        fi
    fi
done

echo -e "\n${GREEN}✅ Semua proses selesai.${RESET}"
echo -e "Cek folder offline di: ${CYAN}$BASE_OFFLINE_DIR${RESET}\n"
```

---

## **Cara Pakai**

### **1. Lihat bantuan**

```bash
./file.sh -h
```

### **2. Purge paket saja**

```bash
./file.sh -p airgeddon nmap
```

### **3. Download paket offline saja**

```bash
./file.sh -d wireshark nmap
```

Hasilnya:

```
~/offline_packages
├── wireshark_offline_kali-linux-2025.2
│   ├── wireshark_4.2_amd64.deb
│   └── dependensi.deb
└── nmap_offline_kali-linux-2025.2
    ├── nmap_7.94_amd64.deb
    └── dependensi.deb
```

### **4. Install paket offline**

```bash
./file.sh -i airgeddon nmap
```

### **5. Purge + Download sekaligus**

```bash
./file.sh -p -d airgeddon nmap
```

---

## **Kelebihan Script Ini**

✅ Struktur folder **rapi** → `~/offline_packages/pkg_offline_kali-linux-2025.2`
✅ Bisa **purge**, **download-only**, dan **install offline**
✅ Mendukung **multi-paket sekaligus**
✅ Ada **help** bawaan
✅ Otomatis mendeteksi **versi Kali Linux**

---

Kalau mau lebih canggih, saya bisa tambahkan **mode full-restore**:

* Jadi, script akan **purge → download → install** sekaligus dalam satu langkah.
* Tinggal jalankan:

  ```bash
  ./file.sh --restore airgeddon nmap wireshark
  ```

Apakah mau saya tambahkan fitur **restore otomatis** juga?
Kalau iya, scriptnya akan lebih powerful dan hemat waktu. Mau?
***


***

***
Mantap, ini idenya keren 👌
Kita bisa bikin script lebih **powerful** dengan opsi:

* `-h / --help` → Menampilkan bantuan.
* `-p` → Purge paket (hapus + bersihkan).
* `-d` → Download paket + dependensinya (offline only).
* `-i` → Install paket dari folder offline.

Jadi script bisa dipakai **fleksibel**, sesuai kebutuhan.

---

### **Script Final: file.sh**

```bash
#!/bin/bash
# =====================================================================================
# Script   : file.sh
# Fungsi   : Purge, download offline, dan install paket dari folder offline.
# Cara Pakai:
#   ./file.sh -p paket1 paket2 ...       # Purge paket
#   ./file.sh -d paket1 paket2 ...       # Download paket offline
#   ./file.sh -i paket1 paket2 ...       # Install paket dari folder offline
#   ./file.sh -h                         # Help
# =====================================================================================

# Warna terminal
RED='\033[1;31m'
GREEN='\033[1;32m'
YELLOW='\033[1;33m'
CYAN='\033[1;36m'
RESET='\033[0m'

# Ambil versi OS (contoh: 2025.2)
OS_VERSION=$(grep "VERSION_ID" /etc/os-release | cut -d= -f2 | tr -d '"')
BASE_OFFLINE_DIR="$HOME/offline_packages"

# --- Fungsi Help ---
show_help() {
    echo -e "${CYAN}Usage:${RESET} $0 [OPTION] paket1 paket2 ..."
    echo -e ""
    echo -e "Options:"
    echo -e "  ${YELLOW}-h, --help${RESET}      Tampilkan bantuan"
    echo -e "  ${YELLOW}-p${RESET}              Purge paket (hapus + bersihkan)"
    echo -e "  ${YELLOW}-d${RESET}              Download paket (offline only)"
    echo -e "  ${YELLOW}-i${RESET}              Install paket dari folder offline"
    echo -e ""
    echo -e "Contoh:"
    echo -e "  $0 -p airgeddon nmap"
    echo -e "  $0 -d wireshark"
    echo -e "  $0 -i airgeddon"
    exit 0
}

# --- Cek minimal argumen ---
if [ $# -lt 1 ]; then
    show_help
fi

# --- Parsing opsi ---
MODE=""
case "$1" in
    -h|--help)
        show_help
        ;;
    -p)
        MODE="purge"
        ;;
    -d)
        MODE="download"
        ;;
    -i)
        MODE="install"
        ;;
    *)
        echo -e "${RED}Error:${RESET} Opsi tidak dikenali!"
        show_help
        ;;
esac

# --- Hapus opsi dari argumen ---
shift

# --- Cek paket ada ---
if [ $# -eq 0 ]; then
    echo -e "${RED}Error:${RESET} Tidak ada nama paket!"
    show_help
fi

# --- Looping paket ---
for pkg in "$@"; do
    PKG_DIR="$BASE_OFFLINE_DIR/${pkg}_offline_kali-linux-${OS_VERSION}"
    echo -e "\n${YELLOW}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${RESET}"
    echo -e "${CYAN}  Proses paket: ${GREEN}$pkg${RESET}"
    echo -e "${YELLOW}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${RESET}"

    case "$MODE" in
        purge)
            echo -e "${GREEN}[1/3]${RESET} Purging paket..."
            sudo apt purge --auto-remove -y "$pkg" 2>/dev/null

            echo -e "${GREEN}[2/3]${RESET} Menghapus file terkait..."
            sudo rm -rf "/usr/share/$pkg" "/usr/bin/$pkg" "$HOME/$pkg" 2>/dev/null

            echo -e "${GREEN}[3/3]${RESET} Membersihkan cache APT..."
            sudo apt clean && sudo apt autoclean && sudo apt autoremove -y

            echo -e "✅ Paket ${CYAN}$pkg${RESET} berhasil di-purge."
            ;;
        
        download)
            echo -e "${GREEN}[1/2]${RESET} Membuat folder offline: ${YELLOW}$PKG_DIR${RESET}"
            mkdir -p "$PKG_DIR"
            cd "$PKG_DIR" || exit 1

            echo -e "${GREEN}[2/2]${RESET} Download paket offline..."
            sudo apt-get install --download-only -o Dir::Cache::archives="./" "$pkg" -y

            echo -e "✅ Paket ${CYAN}$pkg${RESET} berhasil di-download ke ${YELLOW}$PKG_DIR${RESET}"
            ;;
        
        install)
            if [ ! -d "$PKG_DIR" ]; then
                echo -e "${RED}Error:${RESET} Folder offline ${YELLOW}$PKG_DIR${RESET} tidak ditemukan!"
                continue
            fi

            echo -e "${GREEN}[1/1]${RESET} Menginstal paket dari folder offline..."
            sudo dpkg -i "$PKG_DIR"/*.deb

            echo -e "✅ Paket ${CYAN}$pkg${RESET} berhasil di-install dari offline."
            ;;
    esac
done

echo -e "\n${GREEN}Selesai.${RESET}\n"
```

---

### **Contoh Penggunaan**

1. **Help**

   ```bash
   ./file.sh -h
   ```

2. **Purge paket**

   ```bash
   ./file.sh -p airgeddon nmap
   ```

3. **Download paket offline**

   ```bash
   ./file.sh -d wireshark
   ```

   → tersimpan di:

   ```
   ~/offline_packages/wireshark_offline_kali-linux-2025.2
   ```

4. **Install paket dari offline**

   ```bash
   ./file.sh -i wireshark
   ```

   → otomatis install semua `.deb` di folder offline.

---

Apakah mau saya tambahkan opsi **kombinasi** (misalnya `-pd` → purge + download langsung)?

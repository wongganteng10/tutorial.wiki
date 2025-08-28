Mantap 👍 betul banget, error GPG biasanya muncul karena kunci repo lama belum ditambahkan.
Aku tambahkan ke wiki biar lengkap dari awal 👇

---

# 📖 Wiki: Menggunakan Repository Kali Linux 2022.4 (old.kali.org)

## 1. Kenapa butuh repo lama?

* Kali Linux versi lama (misalnya **2022.4**) tidak lagi tersedia di repo resmi `http.kali.org`.
* Semua paket lama dipindahkan ke **arsip** di `http://old.kali.org/`.
* Repo arsip **tidak ada tanda tangan GPG bawaan**, jadi perlu menambahkan key lama atau menggunakan `[trusted=yes]`.

---

## 2. Cek versi Kali yang kamu pakai

Jalankan:

```bash
cat /etc/os-release
```

Jika keluar:

```
VERSION="2022.4"
```

berarti benar kamu butuh repo `2022.4`.

---

## 3. Backup sources.list lama

Sebelum edit, backup dulu:

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.backup
```

---

## 4. Edit sources.list

Buka file:

```bash
sudo nano /etc/apt/sources.list
```

Isi dengan:

```bash
# Kali Linux 2022.4 archived repository
deb http://old.kali.org/kali 2022.4 main contrib non-free
deb-src http://old.kali.org/kali 2022.4 main contrib non-free
```

⚠️ Jika masih error soal signature, bisa tambahkan `[trusted=yes]`, misalnya:

```bash
deb [trusted=yes] http://old.kali.org/kali 2022.4 main contrib non-free
```

---

## 5. Tambahkan GPG key lama (jika error)

Kalau muncul error seperti:

```
NO_PUBKEY ED444FF07D8D0BF6
```

Jalankan:

```bash
sudo wget -q -O - https://archive.kali.org/archive-key.asc | sudo apt-key add -
```

---

## 6. Hapus APT::Default-Release (jika ada)

Cek apakah ada pengaturan default release:

```bash
grep -r "APT::Default-Release" /etc/apt/apt.conf /etc/apt/apt.conf.d/
```

Kalau ada file misalnya `/etc/apt/apt.conf.d/00default-release` dengan isi:

```
APT::Default-Release "kali-2022.4";
```

→ hapus atau komentar baris itu.

---

## 7. Update daftar paket

Setelah semua benar:

```bash
sudo apt update
```

Kalau sukses, hasilnya harus seperti ini:

```
Get:1 http://old.kali.org/kali 2022.4 InRelease [..]
Reading package lists... Done
```

---

## 8. Install paket seperti biasa

Contoh:

```bash
sudo apt install nmap
```

Paket akan diambil dari arsip **2022.4**, bukan rolling terbaru.

---

## 9. (Opsional) Restore sources.list

Kalau suatu saat ingin kembali ke repo rolling terbaru:

```bash
sudo cp /etc/apt/sources.list.backup /etc/apt/sources.list
sudo apt update
```

---

✨ Dengan cara ini, sistemmu akan **terkunci di Kali Linux 2022.4**, bisa install ulang paket lama tanpa harus upgrade ke versi rolling.

---

Mau aku bikinkan **versi script otomatis** biar semua langkah (backup, edit sources.list, tambah GPG key, update) langsung sekali jalan?

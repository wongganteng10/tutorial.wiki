Berikut versi wiki yang sudah **ditambahkan bagian Inbound Rule** agar lengkap (inbound + outbound):

---

## 📘 Blok Akses Internet Aplikasi via CMD (Windows Firewall)

### 🧾 Deskripsi

Panduan ini menjelaskan cara **memblokir atau mengizinkan akses jaringan aplikasi tertentu** di Windows menggunakan Command Prompt (CMD) dengan bantuan **Windows Defender Firewall**.
Metode ini menggunakan **Inbound dan Outbound Rule** untuk mengontrol lalu lintas jaringan.

---

### 🎯 Tujuan

* Mencegah aplikasi mengakses internet
* Menghentikan update otomatis aplikasi
* Mengontrol penggunaan jaringan
* Mengamankan akses dari luar (inbound)

---

### ⚙️ Template Perintah Umum (Fleksibel)

```cmd id="tpl9a1"
netsh advfirewall firewall add rule ^
name="Nama Rule" ^
description="Deskripsi rule" ^
dir=<in/out> ^
action=<allow/block> ^
program="<Path Program>" ^
profile=<any/domain/private/public> ^
enable=<yes/no>
```

---

### 🧩 Penjelasan Parameter

| Parameter     | Nilai                       | Fungsi                       |
| ------------- | --------------------------- | ---------------------------- |
| `name`        | bebas                       | Nama rule                    |
| `description` | bebas                       | Deskripsi rule               |
| `dir`         | `in` / `out`                | Arah trafik (masuk / keluar) |
| `action`      | `allow` / `block`           | Izinkan atau blokir koneksi  |
| `program`     | path `.exe`                 | Lokasi aplikasi              |
| `profile`     | `any/domain/private/public` | Jenis jaringan               |
| `enable`      | `yes/no`                    | Aktif atau tidak             |

---

## 🔽 Outbound Rule (Blok Akses Internet)

Digunakan untuk **mencegah aplikasi terhubung ke internet**.

```cmd id="outb01"
netsh advfirewall firewall add rule ^
name="Blok Aplikasi" ^
description="Memblokir akses internet aplikasi" ^
dir=out action=block ^
program="C:\Path\Aplikasi.exe" ^
enable=yes profile=any
```

📌 Contoh:

```cmd id="outb02"
netsh advfirewall firewall add rule ^
name="Blok Chrome" ^
description="Memblokir akses internet Google Chrome" ^
dir=out action=block ^
program="C:\Program Files\Google\Chrome\Application\chrome.exe" ^
enable=yes profile=any
```

---

## 🔼 Inbound Rule (Blok Akses Masuk)

Digunakan untuk **mencegah koneksi dari luar masuk ke aplikasi di PC** (biasanya untuk aplikasi server, game online, dll).

```cmd id="inb01"
netsh advfirewall firewall add rule ^
name="Blok Inbound Aplikasi" ^
description="Memblokir koneksi masuk ke aplikasi" ^
dir=in action=block ^
program="C:\Path\Aplikasi.exe" ^
enable=yes profile=any
```

📌 Contoh:

```cmd id="inb02"
netsh advfirewall firewall add rule ^
name="Blok Inbound Game" ^
description="Mencegah koneksi masuk ke game" ^
dir=in action=block ^
program="C:\Games\game.exe" ^
enable=yes profile=any
```

---

### 🔄 Menghapus Rule

```cmd id="del01"
netsh advfirewall firewall delete rule name="Blok Chrome"
```

---

### ⚠️ Catatan Penting

* Jalankan CMD sebagai **Administrator**
* `Outbound (dir=out)` → untuk blok internet aplikasi ✅
* `Inbound (dir=in)` → untuk blok koneksi dari luar
* Pastikan path aplikasi benar
* Tidak semua aplikasi butuh inbound rule (biasanya hanya server/app tertentu)

---

### 📌 Kesimpulan

Dengan konfigurasi **Inbound dan Outbound Rule** di **Windows Defender Firewall**, kamu bisa:

* Mengontrol koneksi keluar (internet)
* Mengamankan koneksi masuk dari luar
* Mengatur akses aplikasi dengan cepat via CMD

---

Kalau mau lanjut, aku bisa tambahkan:

* 🔥 blok berdasarkan **port (80, 443, dll)**
* 🌐 blok berdasarkan **IP / domain tertentu**
* 📦 script `.bat` siap pakai (tinggal klik)

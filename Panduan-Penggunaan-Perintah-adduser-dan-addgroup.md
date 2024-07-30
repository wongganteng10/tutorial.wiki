

# Panduan Penggunaan Perintah `adduser` dan `addgroup`

### 1. Menambahkan Pengguna Baru

**Perintah**:
```
adduser [opsi] USER
```

**Deskripsi**:
Menambahkan pengguna baru.

**Opsi**:
- `--home DIR`: Menentukan direktori home pengguna.
- `--shell SHELL`: Menentukan shell login pengguna.
- `--no-create-home`: Tidak membuat direktori home pengguna.
- `--uid ID`: Menentukan UID (User ID) pengguna.
- `--firstuid ID`: Menentukan UID pertama yang digunakan.
- `--lastuid ID`: Menentukan UID terakhir yang digunakan.
- `--gecos GECOS`: Menambahkan informasi tambahan tentang pengguna (seperti nama lengkap).
- `--ingroup GROUP` atau `--gid ID`: Menentukan grup utama pengguna.
- `--disabled-password`: Menambahkan pengguna dengan password dinonaktifkan.
- `--disabled-login`: Menambahkan pengguna tanpa akses login.
- `--add_extra_groups`: Menambahkan grup tambahan.
- `--encrypt-home`: Mengenkripsi direktori home pengguna.

**Contoh**:
```
adduser --home /home/johndoe --shell /bin/bash johndoe
```

### 2. Menambahkan Pengguna Sistem

**Perintah**:
```
adduser --system [opsi] USER
```

**Deskripsi**:
Menambahkan pengguna sistem.

**Opsi**: (sama seperti opsi di atas)

**Contoh**:
```
adduser --system --home /home/sysuser --shell /bin/false sysuser
```

### 3. Menambahkan Grup Pengguna Baru

**Perintah**:
```
addgroup [opsi] GROUP
```

**Deskripsi**:
Menambahkan grup pengguna baru.

**Opsi**:
- `--gid ID`: Menentukan GID (Group ID) grup.

**Contoh**:
```
addgroup --gid 1001 developers
```

### 4. Menambahkan Grup Sistem

**Perintah**:
```
addgroup --system [opsi] GROUP
```

**Deskripsi**:
Menambahkan grup sistem.

**Opsi**: (sama seperti opsi di atas)

**Contoh**:
```
addgroup --system sysgroup
```

### 5. Menambahkan Pengguna ke Grup

**Perintah**:
```
adduser USER GROUP
```

**Deskripsi**:
Menambahkan pengguna yang sudah ada ke grup yang sudah ada.

**Contoh**:
```
adduser johndoe developers
```

### Opsi Umum

- `--quiet` atau `-q`: Tidak menampilkan informasi proses ke stdout.
- `--force-badname`: Mengizinkan nama pengguna yang tidak sesuai dengan variabel konfigurasi `NAME_REGEX[_SYSTEM]`.
- `--extrausers`: Menggunakan database pengguna tambahan.
- `--help` atau `-h`: Menampilkan pesan penggunaan.
- `--version` atau `-v`: Menampilkan nomor versi dan hak cipta.
- `--conf` atau `-c FILE`: Menggunakan FILE sebagai file konfigurasi.

---

Gunakan panduan ini untuk menambahkan pengguna dan grup sesuai kebutuhan Anda di sistem Ubuntu.
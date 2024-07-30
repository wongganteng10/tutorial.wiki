
# Konfigurasi Samba pada Ubuntu Server

## Pengantar
Samba adalah perangkat lunak yang memungkinkan berbagi file dan printer antara komputer dengan sistem operasi yang berbeda, seperti Linux dan Windows. Panduan ini menjelaskan langkah-langkah untuk mengonfigurasi Samba di server Ubuntu untuk berbagi direktori dengan akses tertentu.

## Persiapan
### 1. Tambahkan Pengguna
Tambahkan pengguna yang akan digunakan untuk mengakses share Samba.

```bash
sudo adduser guest
sudo adduser tamu
```

Buat kata sandi untuk pengguna Samba:

```bash
sudo smbpasswd -a guest
# Masukkan kata sandi untuk guest
sudo smbpasswd -a tamu
# Masukkan kata sandi untuk tamu
```

### 2. Buat Direktori untuk Dibagikan
Buat direktori yang akan dibagikan melalui Samba.

```bash
sudo mkdir /home/public
sudo mkdir /home/data
sudo mkdir /home/Drop
```

### 3. Atur Kepemilikan dan Izin Direktori
Atur kepemilikan dan izin direktori yang sesuai.

```bash
sudo chown -Rf nobody:nogroup /home/public
sudo chown -Rf nobody:nogroup /home/data
sudo chown -Rf nobody:nogroup /home/Drop
sudo chmod -Rf 777 /home/public
sudo chmod -Rf 777 /home/Drop
sudo chmod -Rf 644 /home/data
```

## Instalasi Samba
Instal Samba dan paket utilitas CIFS:

```bash
sudo apt -y install samba cifs-utils
```

## Konfigurasi Samba
### 1. Edit Berkas Konfigurasi
Edit berkas konfigurasi Samba `/etc/samba/smb.conf` untuk menambahkan pengaturan berikut:

```ini
[global]
   guest account = nobody
   map to guest = bad user
   workgroup = WORKGROUP
   server string = Samba Server
   security = user
   name resolve order = hosts lmhosts
   create mask = 0777
   directory mask = 0777

[Drop]
   path = /home/Drop
   guest ok = yes
   read only = no
   writable = yes
   public = yes

[public]
   path = /home/public
   available = yes
   browsable = yes
   public = yes
   writable = yes

[data]
   path = /home/data
   available = yes
   browsable = yes
   public = yes
   writable = no
```

### 2. Penjelasan Konfigurasi
- **[global]**: Pengaturan umum untuk server Samba.
  - `guest account = nobody`: Akun yang digunakan untuk akses tamu.
  - `map to guest = bad user`: Pengguna yang gagal otentikasi akan dipetakan ke akun tamu.
  - `workgroup = WORKGROUP`: Nama grup kerja yang digunakan dalam jaringan.
  - `security = user`: Setiap pengguna harus memiliki akun untuk akses.
  - `create mask` dan `directory mask`: Menentukan izin default untuk file dan direktori.

- **[Drop], [public], [data]**: Pengaturan untuk masing-masing share.
  - `path`: Lokasi direktori di server.
  - `guest ok`: Mengizinkan akses tamu.
  - `read only`: Menentukan apakah share bersifat read-only.
  - `writable`: Menentukan apakah share dapat ditulis.
  - `public`: Mengizinkan share ini terlihat oleh semua pengguna.

## Menerapkan Konfigurasi
Setelah menyimpan perubahan di `smb.conf`, restart layanan Samba:

```bash
sudo systemctl restart smbd
sudo systemctl restart nmbd
```

## Memeriksa Status Samba
Periksa apakah Samba berjalan dengan baik:

```bash
sudo systemctl status smbd
sudo systemctl status nmbd
```

## Verifikasi Akses
Uji akses ke share dari mesin lain di jaringan untuk memastikan konfigurasi berfungsi dengan benar.

## Penutup
Panduan ini memberikan langkah-langkah dasar untuk mengonfigurasi Samba di server Ubuntu. Pastikan untuk memeriksa dan mengamankan pengaturan sesuai dengan kebutuhan keamanan dan jaringan Anda.

--- 

Simpan dokumentasi ini di repositori proyek Anda atau di halaman wiki untuk referensi di masa mendatang.
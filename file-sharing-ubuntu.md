# file sharing ubuntu

Untuk file sharing di Ubuntu, ada beberapa metode yang bisa digunakan, tergantung pada kebutuhan Anda. Berikut adalah beberapa metode umum:

### 1. Menggunakan Samba
Samba adalah implementasi open-source dari protokol SMB/CIFS yang memungkinkan file sharing antara sistem Linux dan Windows.

#### Instalasi Samba
```bash
sudo apt update
sudo apt install samba
```

#### Konfigurasi Samba
1. Edit file konfigurasi Samba:
   ```bash
   sudo nano /etc/samba/smb.conf
   ```

2. Tambahkan konfigurasi share di akhir file:
   ```
   [share]
   path = /path/to/shared/directory
   available = yes
   valid users = @users
   read only = no
   browsable = yes
   public = yes
   writable = yes
   ```

3. Buat direktori share (jika belum ada):
   ```bash
   sudo mkdir -p /path/to/shared/directory
   ```

4. Atur izin direktori:
   ```bash
   sudo chown -R nobody:nogroup /path/to/shared/directory
   sudo chmod -R 0775 /path/to/shared/directory
   ```

5. Tambahkan pengguna Samba:
   ```bash
   sudo smbpasswd -a username
   ```

6. Restart layanan Samba:
   ```bash
   sudo systemctl restart smbd
   ```

### 2. Menggunakan NFS (Network File System)
NFS adalah sistem file jaringan yang memungkinkan Anda untuk share file antara sistem Linux/Unix.

#### Instalasi NFS Server
```bash
sudo apt update
sudo apt install nfs-kernel-server
```

#### Konfigurasi NFS Server
1. Edit file ekspor NFS:
   ```bash
   sudo nano /etc/exports
   ```

2. Tambahkan direktori yang akan di-share:
   ```
   /path/to/shared/directory 192.168.1.0/24(rw,sync,no_subtree_check)
   ```

3. Buat direktori share (jika belum ada):
   ```bash
   sudo mkdir -p /path/to/shared/directory
   ```

4. Atur izin direktori:
   ```bash
   sudo chown -R nobody:nogroup /path/to/shared/directory
   sudo chmod -R 0775 /path/to/shared/directory
   ```

5. Restart layanan NFS:
   ```bash
   sudo systemctl restart nfs-kernel-server
   ```

#### Konfigurasi NFS Client
1. Instalasi NFS Client:
   ```bash
   sudo apt update
   sudo apt install nfs-common
   ```

2. Mount direktori NFS:
   ```bash
   sudo mount 192.168.1.10:/path/to/shared/directory /mount/point
   ```

### 3. Menggunakan FTP
FTP adalah protokol jaringan yang digunakan untuk mentransfer file antara klien dan server.

#### Instalasi FTP Server
```bash
sudo apt update
sudo apt install vsftpd
```

#### Konfigurasi FTP Server
1. Edit file konfigurasi vsftpd:
   ```bash
   sudo nano /etc/vsftpd.conf
   ```

2. Pastikan pengaturan berikut diaktifkan:
   ```
   anonymous_enable=NO
   local_enable=YES
   write_enable=YES
   chroot_local_user=YES
   ```

3. Restart layanan vsftpd:
   ```bash
   sudo systemctl restart vsftpd
   ```

Dengan menggunakan salah satu metode di atas, Anda dapat dengan mudah melakukan file sharing di Ubuntu. Pilih metode yang paling sesuai dengan kebutuhan dan infrastruktur jaringan Anda.
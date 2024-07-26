# Install DVWA di Ubuntu Server

#### 1. Update Sistem
Pastikan sistem Anda up-to-date dengan menjalankan perintah berikut:
```bash
sudo apt update
sudo apt upgrade -y {opsional}
```

#### 2. Instal Apache dan MySQL
DVWA membutuhkan web server dan database. Instal Apache dan MySQL dengan perintah:
```bash
sudo apt install apache2 mysql-server -y
```

#### 3. Instal PHP dan Ekstensi yang Diperlukan
DVWA memerlukan PHP dan beberapa ekstensi. Instal PHP dan ekstensi dengan perintah:
```bash
sudo apt install php libapache2-mod-php php-mysql php-gd php-mbstring php-xml php-curl -y
```

#### 4. Download DVWA
Unduh DVWA dari GitHub:
```bash
cd /var/www/html 
sudo git clone https://github.com/digininja/DVWA.git
```

#### 5. Konfigurasi File DVWA
Salin file konfigurasi contoh dan sesuaikan dengan konfigurasi Anda:
```bash
cd DVWA/config
sudo cp config.inc.php.dist config.inc.php
sudo nano config.inc.php
```
Ubah bagian berikut dalam file `config.inc.php` sesuai dengan pengaturan MySQL Anda:
```php
$_DVWA = array();
$_DVWA['db_database'] = 'dvwa'; // Ubah sesuai dengan database MySQL Anda
$_DVWA['db_user']     = 'dvwa'; // Ubah sesuai dengan user MySQL Anda
$_DVWA['db_password'] = 'p@ssw0rd'; // Masukkan password sesuai MySQL Anda
```

#### 6. Konfigurasi Database
Masuk ke MySQL dan buat database untuk DVWA:
```bash
sudo mysql -u root -p
```
Di dalam MySQL, jalankan perintah berikut:
```sql
CREATE DATABASE dvwa;
CREATE USER 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';
GRANT ALL PRIVILEGES ON dvwa.* TO 'dvwa'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 7. Ubah Izin Direktori
Pastikan direktori DVWA dapat diakses oleh Apache:
```bash
sudo chown -R www-data:www-data /var/www/html/DVWA/
sudo chmod -R 755 /var/www/html/DVWA/
```

#### 8. Restart Apache
Restart Apache untuk menerapkan perubahan:
```bash
sudo systemctl restart apache2
```

#### 9. Konfigurasi Apache
Buat file konfigurasi untuk DVWA:
```bash
sudo nano /etc/apache2/sites-available/dvwa.conf
```
Tambahkan konfigurasi berikut:
```apache
<VirtualHost *:8082>
    ServerAdmin admin@example.com
    DocumentRoot /var/www/DVWA
    ServerName dvwa.co.id.com
    ServerAlias www.dvwa.co.id.com
    
    <Directory /var/www/DVWA/>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Konfigurasi port pada `ports.conf` sesuai dengan konfigurasi `sites-available` DVWA-nya:
```bash
sudo nano /etc/apache2/ports.conf
```
Tambahkan `Listen` dengan port sesuai dengan konfigurasi `sites-available` DVWA-nya:
```apache
Listen 8082
```
Aktifkan konfigurasi baru dan modul rewrite:
```bash
sudo a2ensite dvwa.conf
sudo a2enmod rewrite
sudo systemctl restart apache2
```

#### 10. Akses DVWA
Buka browser dan akses DVWA melalui alamat:
```
http://your_server_ip/DVWA/setup.php
```
Ikuti instruksi di layar untuk menyelesaikan instalasi.

#### 11. Konfigurasi PHP
Sesuaikan pengaturan PHP untuk mengizinkan DVWA berjalan dengan baik. Buka file konfigurasi PHP dan sesuaikan:
```bash
sudo nano /etc/php/{Versi PHP}/apache2/php.ini
```
Contoh:
```bash
sudo nano /etc/php/7.4/apache2/php.ini
```
Pastikan pengaturan berikut sudah diaktifkan dan diatur dengan benar:
```ini
allow_url_include = On
allow_url_fopen = On
display_errors = Off
log_errors = On
```
Simpan dan tutup file (`Ctrl+O`, `Enter`, `Ctrl+X`), lalu restart Apache lagi:
```bash
sudo systemctl restart apache2
```

#### 12. Selesaikan Instalasi DVWA melalui Browser
Buka browser dan akses server Anda melalui IP atau domain (misalnya, `http://example.com`). Anda akan melihat halaman instalasi DVWA. Ikuti instruksi untuk menyelesaikan instalasi dengan memasukkan detail database yang telah Anda buat sebelumnya.
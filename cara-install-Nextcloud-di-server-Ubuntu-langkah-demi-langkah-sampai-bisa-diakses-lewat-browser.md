Oke, aku jelasin cara install **Nextcloud** di server Ubuntu langkah demi langkah sampai bisa diakses lewat browser.
Aku buat untuk **Ubuntu Server 22.04** yang fresh install.

---

## **1️⃣ Update Sistem**

```bash
sudo apt update && sudo apt upgrade -y
```

---

## **2️⃣ Install Web Server + Database + PHP**

Nextcloud butuh **Apache/Nginx**, **MariaDB/MySQL**, dan **PHP**.
Di sini aku pakai Apache + MariaDB + PHP:

```bash
sudo apt install apache2 mariadb-server libapache2-mod-php php-gd php-mysql php-curl php-xml php-mbstring php-zip php-bz2 php-intl php-gmp php-bcmath php-imagick unzip -y
```

---

## **3️⃣ Buat Database untuk Nextcloud**

Masuk ke MariaDB:

```bash
sudo mysql -u root -p
```

Lalu di dalam MariaDB:

```sql
CREATE DATABASE nextcloud;
CREATE USER 'nextclouduser'@'localhost' IDENTIFIED BY 'passwordku';
GRANT ALL PRIVILEGES ON nextcloud.* TO 'nextclouduser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

*(Ganti `passwordku` dengan password yang kuat)*

---

## **4️⃣ Download Nextcloud**

```bash
cd /tmp
wget https://download.nextcloud.com/server/releases/latest.zip
unzip latest.zip
sudo mv nextcloud /var/www/html/
```

---

## **5️⃣ Set Hak Akses**

```bash
sudo chown -R www-data:www-data /var/www/html/nextcloud
sudo chmod -R 755 /var/www/html/nextcloud
```

---

## **6️⃣ Konfigurasi Apache**

Buat file konfigurasi:

```bash
sudo nano /etc/apache2/sites-available/nextcloud.conf
```

Isi dengan:

```
<VirtualHost *:80>
    ServerAdmin admin@example.com
    DocumentRoot /var/www/html/nextcloud
    ServerName your-domain.com

    <Directory /var/www/html/nextcloud/>
        Require all granted
        AllowOverride All
        Options FollowSymLinks MultiViews
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/nextcloud_error.log
    CustomLog ${APACHE_LOG_DIR}/nextcloud_access.log combined
</VirtualHost>
```

*(Ganti `your-domain.com` dengan domain atau IP server)*

Aktifkan konfigurasi:

```bash
sudo a2ensite nextcloud.conf
sudo a2enmod rewrite headers env dir mime
sudo systemctl restart apache2
```

---

## **7️⃣ Akses Nextcloud**

Buka browser, lalu akses:

```
http://IP-server
```

Isi form:

* **Username** & **Password Admin**
* **Folder data** → biarkan default atau tentukan lokasi
* **Database** → pilih MySQL/MariaDB, masukkan:

  * Database: `nextcloud`
  * User: `nextclouduser`
  * Password: `passwordku`

Klik **Finish setup**.

---

## **8️⃣ (Opsional) Pakai HTTPS**

Install certbot:

```bash
sudo apt install certbot python3-certbot-apache -y
sudo certbot --apache
```

---

Kalau mau, aku bisa bikin **versi Nextcloud di Ubuntu Server** tapi pakai **Nginx + PHP-FPM** biar lebih cepat dan hemat resource.
Mau aku buatin yang versi Nginx?

---
---
---
---

Oke, aku buatkan script `.sh` supaya instalasi **Nextcloud di Ubuntu Server** bisa otomatis dari awal sampai selesai.
Script ini akan:

* Update sistem
* Install Apache, MariaDB, PHP dan modul Nextcloud
* Buat database + user Nextcloud
* Download Nextcloud terbaru
* Set hak akses
* Konfigurasi Apache otomatis

---

### **Script `install_nextcloud.sh`**

```bash
#!/bin/bash
# Script instalasi Nextcloud otomatis di Ubuntu Server 22.04
# By ChatGPT

# ====== Konfigurasi ======
DB_NAME="nextcloud"
DB_USER="nextclouduser"
DB_PASS="passwordku"    # Ganti password ini
SERVER_NAME="nextcloud.local" # Ganti domain atau IP server
NEXTCLOUD_DIR="/var/www/html/nextcloud"

# ====== Update Sistem ======
echo "🚀 Update & Upgrade Sistem..."
sudo apt update && sudo apt upgrade -y

# ====== Install Apache, MariaDB, PHP ======
echo "📦 Menginstall Apache, MariaDB, dan PHP..."
sudo apt install apache2 mariadb-server libapache2-mod-php \
php-gd php-mysql php-curl php-xml php-mbstring php-zip php-bz2 php-intl \
php-gmp php-bcmath php-imagick unzip wget -y

# ====== Konfigurasi Database ======
echo "🗄 Membuat database dan user untuk Nextcloud..."
sudo mysql -e "CREATE DATABASE ${DB_NAME};"
sudo mysql -e "CREATE USER '${DB_USER}'@'localhost' IDENTIFIED BY '${DB_PASS}';"
sudo mysql -e "GRANT ALL PRIVILEGES ON ${DB_NAME}.* TO '${DB_USER}'@'localhost';"
sudo mysql -e "FLUSH PRIVILEGES;"

# ====== Download Nextcloud ======
echo "⬇️ Mengunduh Nextcloud..."
cd /tmp
wget https://download.nextcloud.com/server/releases/latest.zip
unzip latest.zip
sudo mv nextcloud /var/www/html/

# ====== Set Hak Akses ======
echo "🔑 Mengatur hak akses folder Nextcloud..."
sudo chown -R www-data:www-data ${NEXTCLOUD_DIR}
sudo chmod -R 755 ${NEXTCLOUD_DIR}

# ====== Konfigurasi Apache ======
echo "🛠 Membuat konfigurasi Apache untuk Nextcloud..."
cat <<EOF | sudo tee /etc/apache2/sites-available/nextcloud.conf
<VirtualHost *:80>
    ServerAdmin admin@example.com
    DocumentRoot ${NEXTCLOUD_DIR}
    ServerName ${SERVER_NAME}

    <Directory ${NEXTCLOUD_DIR}/>
        Require all granted
        AllowOverride All
        Options FollowSymLinks MultiViews
    </Directory>

    ErrorLog \${APACHE_LOG_DIR}/nextcloud_error.log
    CustomLog \${APACHE_LOG_DIR}/nextcloud_access.log combined
</VirtualHost>
EOF

# ====== Aktifkan Konfigurasi ======
sudo a2ensite nextcloud.conf
sudo a2enmod rewrite headers env dir mime
sudo systemctl restart apache2

echo "✅ Instalasi Nextcloud selesai!"
echo "🌐 Akses Nextcloud di: http://${SERVER_NAME}"
echo "📌 Database: ${DB_NAME} | User: ${DB_USER} | Pass: ${DB_PASS}"
```

---

### **Cara Pakai**

1. Simpan script ini sebagai `install_nextcloud.sh`
2. Beri izin eksekusi:

   ```bash
   chmod +x install_nextcloud.sh
   ```
3. Jalankan:

   ```bash
   ./install_nextcloud.sh
   ```
4. Setelah selesai, buka di browser:

   ```
   http://IP-server
   ```

   atau domain yang kamu set di `SERVER_NAME`.

---


---

## **Akses Nextcloud**

Buka browser, lalu akses:

```
http://IP-server
```

Isi form:

* **Username** & **Password Admin**
* **Folder data** → biarkan default atau tentukan lokasi
* **Database** → pilih MySQL/MariaDB, masukkan:

  * Database: `nextcloud`
  * User: `nextclouduser`
  * Password: `passwordku`

Klik **Finish setup**.

---
Kalau mau, aku bisa tambahkan **otomatis install SSL Let's Encrypt** dan **optimasi PHP** di script ini supaya Nextcloud lebih cepat dan aman.
Mau aku tambahkan?

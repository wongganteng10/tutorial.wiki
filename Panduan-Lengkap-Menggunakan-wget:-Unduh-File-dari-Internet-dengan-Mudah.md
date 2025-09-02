<html>
<body>
<!--StartFragment--><html><head></head><body><p>Berikut adalah panduan lengkap untuk perintah <strong><code inline="">wget</code></strong>, sebuah tool command-line untuk mengunduh file dari internet melalui protokol HTTP, HTTPS, dan FTP.</p>
<hr>
<h2><strong>Apa Itu wget?</strong></h2>
<p><code inline="">wget</code> adalah utilitas non-interaktif yang digunakan untuk mengambil file dari web. Karena bersifat non-interaktif, <code inline="">wget</code> dapat berjalan di latar belakang bahkan setelah sesi pengguna berakhir. Cocok untuk mengotomatiskan pengunduhan file, mirror situs web, dan mendukung resume unduhan.</p>
<hr>
<h2><strong>Sintaks Umum</strong></h2>
<pre><code class="language-bash">wget [opsi] [URL]
</code></pre>
<hr>
<h2><strong>Fitur Utama wget</strong></h2>
<ul>
<li><strong>Mendukung Protokol HTTP, HTTPS, FTP.</strong></li>
<li><strong>Resume Unduhan.</strong></li>
<li><strong>Mirror Situs Web.</strong></li>
<li><strong>Non-Interaktif.</strong></li>
<li><strong>Mendukung Proxy.</strong></li>
<li><strong>Dapat diatur menggunakan file konfigurasi.</strong></li>
</ul>
<hr>
<h2><strong>Instalasi wget</strong></h2>
<ol>
<li><strong>Ubuntu/Debian:</strong>
<pre><code class="language-bash">sudo apt update
sudo apt install wget
</code></pre>
</li>
<li><strong>CentOS/RHEL:</strong>
<pre><code class="language-bash">sudo yum install wget
</code></pre>
</li>
<li><strong>Arch Linux:</strong>
<pre><code class="language-bash">sudo pacman -S wget
</code></pre>
</li>
<li><strong>Windows:</strong>
<ul>
<li>Unduh versi Windows dari <a href="https://eternallybored.org/misc/wget/">GNU wget</a>.</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>Contoh Penggunaan wget</strong></h2>
<h3><strong>1. Unduh File Sederhana</strong></h3>
<pre><code class="language-bash">wget http://example.com/file.zip
</code></pre>
<h3><strong>2. Ubah Nama File Setelah Unduhan</strong></h3>
<pre><code class="language-bash">wget -O nama_baru.zip http://example.com/file.zip
</code></pre>
<h3><strong>3. Resume Unduhan yang Terputus</strong></h3>
<pre><code class="language-bash">wget -c http://example.com/largefile.zip
</code></pre>
<h3><strong>4. Unduh Daftar URL dari File</strong></h3>
<pre><code class="language-bash">wget -i daftar-url.txt
</code></pre>
<h3><strong>5. Unduh Semua File dalam Folder</strong></h3>
<pre><code class="language-bash">wget -r http://example.com/folder/
</code></pre>
<h3><strong>6. Mirror Situs Web Secara Lokal</strong></h3>
<pre><code class="language-bash">wget --mirror -p --convert-links -P ./lokal http://example.com
</code></pre>
<h3><strong>7. Unduh dengan Proxy</strong></h3>
<pre><code class="language-bash">wget -e use_proxy=yes -e http_proxy=proxy.example.com:8080 http://example.com/file.zip
</code></pre>
<h3><strong>8. Batas Kecepatan Unduhan</strong></h3>
<pre><code class="language-bash">wget --limit-rate=500k http://example.com/largefile.zip
</code></pre>
<h3><strong>9. Unduh dengan Otentikasi HTTP</strong></h3>
<pre><code class="language-bash">wget --http-user=username --http-password=password http://example.com/protected/file.zip
</code></pre>
<h3><strong>10. Unduh dari Server FTP</strong></h3>
<pre><code class="language-bash">wget ftp://username:password@ftp.example.com/file.zip
</code></pre>
<hr>
<h2><strong>Opsi-Opsi wget yang Sering Digunakan</strong></h2>

Opsi | Deskripsi
-- | --
-O file | Simpan file dengan nama tertentu.
-c | Lanjutkan unduhan yang terputus.
-r | Unduh direktori secara rekursif.
--mirror | Mirror situs web.
--limit-rate=RATE | Batasi kecepatan unduhan. Contoh: 500k atau 1m.
-i file | Membaca URL dari file.
--user / --password | Otentikasi dengan username dan password.
--no-check-certificate | Abaikan validasi sertifikat SSL.
-t N | Tentukan jumlah percobaan ulang (N) jika gagal.
--timeout=SECONDS | Atur batas waktu koneksi. Default: 900 detik.
--random-wait | Menunggu secara acak sebelum permintaan berikutnya (anti-banned).


<hr>
<h2><strong>Contoh Kombinasi wget</strong></h2>
<h3><strong>1. Mirror Situs dengan Batas Kecepatan dan Timeout</strong></h3>
<pre><code class="language-bash">wget --mirror --limit-rate=200k --timeout=30 -P ./backup http://example.com
</code></pre>
<h3><strong>2. Unduh Semua Gambar dari Halaman Web</strong></h3>
<pre><code class="language-bash">wget -A jpg,jpeg,png -r -l1 -nd http://example.com/gallery/
</code></pre>
<h3><strong>3. Unduh Menggunakan Proxy dengan Resume</strong></h3>
<pre><code class="language-bash">wget -c --proxy=on --http-proxy=proxy.example.com:8080 http://example.com/file.zip
</code></pre>
<hr>
<h2><strong>Konfigurasi wget</strong></h2>
<p><strong>File Konfigurasi Default:</strong></p>
<ul>
<li>Lokasi: <code inline="">~/.wgetrc</code></li>
</ul>
<p><strong>Contoh Isi File:</strong></p>
<pre><code class="language-plaintext">use_proxy = on
http_proxy = proxy.example.com:8080
https_proxy = proxy.example.com:8080
wait = 1
random_wait = on
</code></pre>
<hr>
<h2><strong>Debugging wget</strong></h2>
<p>Untuk memeriksa detail proses, gunakan:</p>
<pre><code class="language-bash">wget -d http://example.com/file.zip
</code></pre>
<hr>
<p>Dengan memahami perintah dan opsi di atas, Anda dapat menggunakan <code inline="">wget</code> untuk berbagai keperluan pengunduhan otomatis. Jika Anda memerlukan penjelasan tambahan, beri tahu saya!</p></body></html><!--EndFragment-->
</body>
</html>Berikut adalah panduan lengkap untuk perintah **`wget`**, sebuah tool command-line untuk mengunduh file dari internet melalui protokol HTTP, HTTPS, dan FTP. 

---

## **Apa Itu wget?**
`wget` adalah utilitas non-interaktif yang digunakan untuk mengambil file dari web. Karena bersifat non-interaktif, `wget` dapat berjalan di latar belakang bahkan setelah sesi pengguna berakhir. Cocok untuk mengotomatiskan pengunduhan file, mirror situs web, dan mendukung resume unduhan.

---

## **Sintaks Umum**
```bash
wget [opsi] [URL]
```

---

## **Fitur Utama wget**
- **Mendukung Protokol HTTP, HTTPS, FTP.**
- **Resume Unduhan.**
- **Mirror Situs Web.**
- **Non-Interaktif.**
- **Mendukung Proxy.**
- **Dapat diatur menggunakan file konfigurasi.**

---

## **Instalasi wget**
1. **Ubuntu/Debian:**
   ```bash
   sudo apt update
   sudo apt install wget
   ```
2. **CentOS/RHEL:**
   ```bash
   sudo yum install wget
   ```
3. **Arch Linux:**
   ```bash
   sudo pacman -S wget
   ```
4. **Windows:**
   - Unduh versi Windows dari [[GNU wget](https://eternallybored.org/misc/wget/)](https://eternallybored.org/misc/wget/).

---

## **Contoh Penggunaan wget**

### **1. Unduh File Sederhana**
```bash
wget http://example.com/file.zip
```

### **2. Ubah Nama File Setelah Unduhan**
```bash
wget -O nama_baru.zip http://example.com/file.zip
```

### **3. Resume Unduhan yang Terputus**
```bash
wget -c http://example.com/largefile.zip
```

### **4. Unduh Daftar URL dari File**
```bash
wget -i daftar-url.txt
```

### **5. Unduh Semua File dalam Folder**
```bash
wget -r http://example.com/folder/
```

### **6. Mirror Situs Web Secara Lokal**
```bash
wget --mirror -p --convert-links -P ./lokal http://example.com
```

### **7. Unduh dengan Proxy**
```bash
wget -e use_proxy=yes -e http_proxy=proxy.example.com:8080 http://example.com/file.zip
```

### **8. Batas Kecepatan Unduhan**
```bash
wget --limit-rate=500k http://example.com/largefile.zip
```

### **9. Unduh dengan Otentikasi HTTP**
```bash
wget --http-user=username --http-password=password http://example.com/protected/file.zip
```

### **10. Unduh dari Server FTP**
```bash
wget ftp://username:password@ftp.example.com/file.zip
```

---

## **Opsi-Opsi wget yang Sering Digunakan**

| Opsi                  | Deskripsi                                                                 |
|-----------------------|---------------------------------------------------------------------------|
| `-O file`             | Simpan file dengan nama tertentu.                                        |
| `-c`                  | Lanjutkan unduhan yang terputus.                                         |
| `-r`                  | Unduh direktori secara rekursif.                                         |
| `--mirror`            | Mirror situs web.                                                       |
| `--limit-rate=RATE`   | Batasi kecepatan unduhan. Contoh: `500k` atau `1m`.                      |
| `-i file`             | Membaca URL dari file.                                                  |
| `--user` / `--password` | Otentikasi dengan username dan password.                              |
| `--no-check-certificate` | Abaikan validasi sertifikat SSL.                                     |
| `-t N`                | Tentukan jumlah percobaan ulang (`N`) jika gagal.                       |
| `--timeout=SECONDS`   | Atur batas waktu koneksi. Default: 900 detik.                           |
| `--random-wait`       | Menunggu secara acak sebelum permintaan berikutnya (anti-banned).       |

---

## **Contoh Kombinasi wget**

### **1. Mirror Situs dengan Batas Kecepatan dan Timeout**
```bash
wget --mirror --limit-rate=200k --timeout=30 -P ./backup http://example.com
```

### **2. Unduh Semua Gambar dari Halaman Web**
```bash
wget -A jpg,jpeg,png -r -l1 -nd http://example.com/gallery/
```

### **3. Unduh Menggunakan Proxy dengan Resume**
```bash
wget -c --proxy=on --http-proxy=proxy.example.com:8080 http://example.com/file.zip
```

---

## **Konfigurasi wget**
**File Konfigurasi Default:**
- Lokasi: `~/.wgetrc`

**Contoh Isi File:**
```plaintext
use_proxy = on
http_proxy = proxy.example.com:8080
https_proxy = proxy.example.com:8080
wait = 1
random_wait = on
```

---

## **Debugging wget**
Untuk memeriksa detail proses, gunakan:
```bash
wget -d http://example.com/file.zip
```

---
---
---
---

Untuk mendownload file dari URL seperti `http://example.com/asset/poto/`, berikut beberapa cara yang bisa dilakukan:

### 1. **Menggunakan `wget` di Terminal (Linux/Windows dengan WSL)**
Jika direktori itu berisi file yang dapat diunduh, gunakan:

```bash
wget -r -np -nH --cut-dirs=2 -R "index.html*" http://example.com/asset/poto/
```

- **`-r`**: Mendownload secara rekursif.
- **`-np`**: Tidak naik ke direktori atas.
- **`-nH`**: Mengabaikan nama host pada struktur direktori.
- **`--cut-dirs=2`**: Mengabaikan 2 tingkat direktori pertama.
- **`-R "index.html*"`**: Mengabaikan file `index.html`.

### 2. **Menggunakan `curl`**
Jika file yang diinginkan adalah satu file:

```bash
curl -O http://example.com/asset/poto/namafile.jpg
```

Jika ingin mendownload semua file dengan format tertentu:

```bash
curl -O http://example.com/asset/poto/*.jpg
```

### 3. **Menggunakan Browser**
1. Buka URL `http://example.com/asset/poto/` di browser.
2. Jika terlihat daftar file, klik kanan pada file dan pilih **"Save Link As..."** untuk menyimpannya.

### 4. **Menggunakan Python Script**
Jika Anda ingin mendownload banyak file dengan skrip:

```python
import requests
from bs4 import BeautifulSoup

url = "http://example.com/asset/poto/"
response = requests.get(url)
soup = BeautifulSoup(response.text, 'html.parser')

for link in soup.find_all('a'):
    href = link.get('href')
    if href.endswith(('.jpg', '.png')):  # Ubah sesuai kebutuhan
        file_url = url + href
        file_response = requests.get(file_url)
        with open(href, 'wb') as f:
            f.write(file_response.content)
```

Pastikan pustaka `requests` dan `beautifulsoup4` sudah terinstal.

---

Apakah Anda memiliki akses langsung ke daftar file di direktori tersebut? Jika tidak, pengaturan server mungkin memblokir akses langsung ke file.


Dengan memahami perintah dan opsi di atas, Anda dapat menggunakan `wget` untuk berbagai keperluan pengunduhan otomatis. Jika Anda memerlukan penjelasan tambahan, beri tahu saya!

---
---
---

Jika Anda ingin mendownload file dengan pola tertentu, seperti `http://example.com/asset/poto/1010*` (semua file yang nama filenya diawali dengan `1010`), Anda bisa menggunakan **wget** atau **curl** dengan sedikit penyesuaian.

### **Menggunakan wget dengan Pola File**
Gunakan opsi `--accept` untuk mendownload file berdasarkan pola nama:

```bash
wget -r -np -nH --cut-dirs=2 -A "1010*" http://example.com/asset/poto/
```

Penjelasan:
- `-A "1010*"`: Hanya mendownload file yang diawali dengan `1010`.
- Opsi lainnya sama seperti yang dijelaskan sebelumnya.

---

### **Menggunakan curl dengan Pola File**
Jika Anda tahu ekstensi file (misalnya `.jpg` atau `.png`), Anda dapat mendownload file berdasarkan pola nama dengan bantuan **loop** Bash:

```bash
for i in {1..100}; do
  curl -O http://example.com/asset/poto/1010${i}.jpg
done
```

Penjelasan:
- `{1..100}`: Angka 1 hingga 100 (sesuaikan sesuai pola yang diinginkan).
- Ganti `.jpg` dengan ekstensi file yang sesuai.

---

### **Catatan**
Jika Anda tidak dapat mengakses daftar file atau server tidak mengizinkan indeks direktori:
1. Pastikan Anda tahu nama lengkap file yang ingin didownload.
2. Jika menggunakan pola angka seperti `101001`, `101002`, dll., gunakan skrip atau alat otomatis.

Jika server memiliki proteksi atau Anda membutuhkan metode yang lebih spesifik, beri tahu detail tambahan!
---
---
---
---

Kalau Anda ingin mendownload file dari sebuah URL **secara full local**, artinya Anda ingin mendownload seluruh konten yang tersedia di URL tersebut agar bisa diakses tanpa koneksi internet. Berikut adalah langkah-langkahnya:

---

### **1. Menggunakan `wget` untuk Mirror Situs**
#### **Langkah:**
1. Pastikan `wget` terinstal di sistem Anda.
   - **Debian/Ubuntu:** `sudo apt install wget`
   - **Windows:** Gunakan versi WSL atau download `wget` untuk Windows.
2. Jalankan perintah ini untuk memirror situs secara lokal:
   ```bash
   wget --mirror --convert-links --adjust-extension --page-requisites --no-parent  https://example.com
   ```
   atau 

   ```bash
   wget --mirror --convert-links --adjust-extension --page-requisites --no-parent --no-check-certificate https://example.com
   ```
   Penjelasan opsi:
   - `--mirror`: Untuk mendownload seluruh situs.
   - `--convert-links`: Mengubah tautan agar bisa diakses offline.
   - `--adjust-extension`: Menyesuaikan ekstensi file (HTML, CSS, JS).
   - `--page-requisites`: Mendownload semua elemen (gambar, CSS, JS).
   - `--no-parent`: Hanya mendownload direktori target.

3. Semua file akan disimpan di folder lokal sesuai dengan struktur situs aslinya.

---

### **2. Menggunakan `HTTrack`**
#### **Langkah:**
1. **Install HTTrack**:
   - **Debian/Ubuntu:** `sudo apt install httrack`
   - **Windows:** Download dari [[httrack.com](https://www.httrack.com/)](https://www.httrack.com).
2. Jalankan perintah ini:
   ```bash
   httrack "https://example.com" -O ./example-site
   ```
   Penjelasan:
   - `"https://example.com"`: URL situs yang ingin didownload.
   - `-O ./example-site`: Lokasi folder tempat menyimpan file.
3. Tunggu hingga proses selesai, lalu buka file di folder lokal.

---

### **3. Menggunakan Browser (Manual Download)**
Jika situsnya sederhana:
1. Buka URL di browser.
2. Klik kanan pada halaman > **Save Page As** atau **Simpan Halaman Sebagai**.
3. Pilih opsi **Web Page, Complete**.
4. File HTML dan resource pendukung (gambar, CSS, dll.) akan tersimpan di folder yang sama.

---

### **4. Pastikan Tidak Melanggar Ketentuan**
- Sebelum mendownload full local, pastikan Anda memiliki izin, terutama jika situs tersebut memiliki konten berhak cipta atau melarang scraping/mirroring dalam **Terms of Service**.

Jika membutuhkan panduan lebih rinci, beri tahu saya! 😊




***

***

***
Jika Anda ingin mengunduh semua file dari direktori `https://web.com/assets/foto/20231/`, gunakan perintah berikut:  

```bash
wget -r -np -nH --cut-dirs=3 -R "index.html*" https://web.com/assets/foto/20231/ --no-check-certificate
```

### Penjelasan:
- `-r` : Mengaktifkan mode rekursif untuk mengunduh semua file dalam direktori.
- `-np` : Mencegah naik ke direktori di atas `20231/`.
- `-nH` : Menghindari pembuatan folder dengan nama domain (`web.com`).
- `--cut-dirs=3` : Menghapus tiga level direktori awal (`assets/foto/20231`).
- `-R "index.html*"` : Menghindari pengunduhan file `index.html` jika ada.

#### Catatan:
Jika server tidak mengizinkan indeks direktori, perintah di atas tidak akan berfungsi. Dalam kasus tersebut, Anda perlu mengetahui daftar file yang ada di dalam direktori dan mengunduhnya satu per satu. Contohnya:  

```bash
wget https://web.com/assets/foto/20231/gambar1.jpg
wget https://web.com/assets/foto/20231/gambar2.png
```

Silakan dicoba, dan beri tahu jika ada kendala! 🚀


***

***

***
Untuk mendownload semua file dengan ekstensi `.deb` dari sebuah direktori di server web, gunakan perintah `wget` berikut:

```bash
wget -r -l1 --no-parent -A '*.deb' http://example.com/asset/
```

-----

### Penjelasan Perintah

Perintah `wget` yang Anda berikan, `wget http://example.com/asset/*.deb`, tidak akan bekerja karena **`wget` tidak mendukung wildcard (seperti `*`) di bagian URL**. Wildcard hanya akan diterjemahkan oleh **shell** lokal, bukan oleh `wget` itu sendiri. Jadi, `wget` akan mencoba mendownload file bernama `*.deb` yang kemungkinan besar tidak ada di server.

Untuk mencapai tujuan Anda, yaitu mendownload semua file `.deb` dari direktori `http://example.com/asset/`, Anda perlu menggunakan beberapa opsi tambahan:

  * **`-r` (recursive)**: Opsi ini memerintahkan `wget` untuk mengikuti tautan dan mendownload secara rekursif. Ini penting karena `wget` perlu "menjelajahi" direktori untuk menemukan semua file yang tersedia.
  * **`-l1` (level 1)**: Opsi ini membatasi kedalaman rekursi hanya satu tingkat. Ini mencegah `wget` menjelajahi sub-direktori lain yang mungkin tidak relevan.
  * **`--no-parent`**: Opsi ini memastikan `wget` tidak naik ke direktori induk (misalnya, `http://example.com/`) yang bisa menyebabkan `wget` mendownload seluruh situs web.
  * **`-A '*.deb'` (accept)**: Opsi ini adalah kunci untuk menyaring file yang didownload. Opsi ini memberi tahu `wget` untuk hanya **menerima** (mendownload) file yang cocok dengan pola `*.deb`.

Dengan kombinasi opsi ini, `wget` akan masuk ke direktori `http://example.com/asset/`, memindai semua tautan, dan hanya mendownload file yang memiliki ekstensi `.deb`. 📦
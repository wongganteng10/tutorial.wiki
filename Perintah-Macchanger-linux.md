
---

# Macchanger

**Macchanger** adalah alat baris perintah yang digunakan untuk mengubah alamat MAC dari perangkat jaringan di sistem Linux. Alat ini berguna untuk privasi dan keamanan, serta untuk menguji jaringan.

## Deskripsi

Macchanger memungkinkan pengguna untuk mengubah alamat MAC perangkat jaringan secara mudah dan fleksibel. Dengan menggunakan alat ini, Anda dapat menyetel alamat MAC menjadi acak, alamat vendor tertentu, atau mengembalikannya ke alamat asli perangkat.

## Penggunaan

```bash
macchanger [options] device
```

Di mana `device` adalah nama perangkat jaringan yang ingin Anda ubah alamat MAC-nya (misalnya, `wlan0`).

## Opsi

- `-h`, `--help`  
  Menampilkan bantuan.

- `-V`, `--version`  
  Menampilkan versi dan keluar.

- `-s`, `--show`  
  Menampilkan alamat MAC saat ini dan keluar.

- `-e`, `--ending`  
  Tidak mengubah byte vendor (ending).

- `-a`, `--another`  
  Mengatur MAC vendor acak dari jenis yang sama.

- `-A`  
  Mengatur MAC vendor acak dari jenis apa pun.

- `-p`, `--permanent`  
  Mengatur alamat MAC permanen ke yang asli.

- `-r`, `--random`  
  Mengatur MAC sepenuhnya acak.

- `-l`, `--list[=keyword]`  
  Mencetak vendor yang dikenal (dapat menggunakan kata kunci).

- `-b`, `--bia`  
  Menunjukkan seolah-olah menggunakan alamat terbakar (BIA).

- `-m`, `--mac=XX:XX:XX:XX:XX:XX`  
  Mengatur MAC ke alamat tertentu.

## Contoh Penggunaan

1. **Menampilkan bantuan**
   ```bash
   macchanger -h
   ```

2. **Menampilkan versi**
   ```bash
   macchanger -V
   ```

3. **Menampilkan alamat MAC saat ini**
   ```bash
   macchanger -s wlan0
   ```

4. **Tidak mengubah byte vendor (ending)**
   ```bash
   macchanger -e wlan0
   ```

5. **Mengatur MAC vendor acak dari jenis yang sama**
   ```bash
   macchanger -a wlan0
   ```

6. **Mengatur MAC vendor acak dari jenis apa pun**
   ```bash
   macchanger -A wlan0
   ```

7. **Mengatur MAC perangkat keras permanen ke yang asli**
   ```bash
   macchanger -p wlan0
   ```

8. **Mengatur MAC acak sepenuhnya**
   ```bash
   macchanger -r wlan0
   ```

9. **Mencetak vendor yang dikenal**
   ```bash
   macchanger -l
   ```

10. **Menunjukkan seolah-olah menggunakan alamat terbakar (BIA)**
    ```bash
    macchanger -b wlan0
    ```

11. **Mengatur MAC tertentu**
    ```bash
    macchanger -m 12:34:56:78:9A:BC wlan0
    ```

## Sumber Daya

Laporkan bug atau masalah di [GitHub Macchanger Issues](https://github.com/alobbs/macchanger/issues).

---

***
***

Berikut adalah penjelasan mendetail untuk setiap opsi `macchanger`, agar dapat dipahami oleh pengguna Linux awam:

### 1. `-h`, `--help`
**Deskripsi:** Opsi ini digunakan untuk menampilkan informasi bantuan mengenai cara menggunakan `macchanger`. Ketika Anda menjalankan perintah ini, Anda akan melihat daftar opsi yang tersedia beserta deskripsi singkat tentang fungsinya.

**Contoh penggunaan:**
```bash
macchanger -h
```
**Apa yang terjadi:** Anda akan melihat daftar semua opsi dan penggunaannya, sehingga Anda dapat mengetahui cara menggunakan alat ini.

---

### 2. `-V`, `--version`
**Deskripsi:** Dengan opsi ini, Anda dapat menampilkan versi dari `macchanger` yang sedang Anda gunakan. Ini berguna untuk memastikan Anda memiliki versi terbaru atau untuk pelaporan bug jika diperlukan.

**Contoh penggunaan:**
```bash
macchanger -V
```
**Apa yang terjadi:** Informasi versi `macchanger` akan ditampilkan di terminal.

---

### 3. `-s`, `--show`
**Deskripsi:** Opsi ini akan menunjukkan alamat MAC saat ini dari perangkat jaringan yang Anda pilih. Ini berguna untuk mengetahui alamat MAC yang sedang digunakan sebelum melakukan perubahan.

**Contoh penggunaan:**
```bash
macchanger -s wlan0
```
**Apa yang terjadi:** Anda akan melihat alamat MAC yang saat ini digunakan oleh perangkat `wlan0`.

---

### 4. `-e`, `--ending`
**Deskripsi:** Dengan opsi ini, Anda dapat mengubah alamat MAC tanpa mengubah byte vendor. Byte vendor adalah bagian dari alamat MAC yang menunjukkan pabrikan perangkat. Ini berguna jika Anda ingin menjaga identitas pabrikan tetapi tetap mengubah sisa alamat.

**Contoh penggunaan:**
```bash
macchanger -e wlan0
```
**Apa yang terjadi:** Hanya bagian tertentu dari alamat MAC yang akan diubah, sedangkan byte vendor akan tetap sama.

---

### 5. `-a`, `--another`
**Deskripsi:** Opsi ini digunakan untuk mengatur alamat MAC vendor acak tetapi masih dalam kategori yang sama dengan alamat MAC yang sedang digunakan. Artinya, Anda akan mendapatkan alamat MAC acak tetapi dari produsen yang sama.

**Contoh penggunaan:**
```bash
macchanger -a wlan0
```
**Apa yang terjadi:** Alamat MAC akan diubah ke alamat acak dari pabrikan yang sama dengan alamat saat ini.

---

### 6. `-A`
**Deskripsi:** Opsi ini mengatur alamat MAC vendor acak dari jenis yang berbeda. Ini berarti bahwa Anda bisa mendapatkan alamat MAC yang sepenuhnya berbeda, tidak hanya dari pabrikan yang sama.

**Contoh penggunaan:**
```bash
macchanger -A wlan0
```
**Apa yang terjadi:** Alamat MAC Anda akan diubah ke alamat acak dari produsen yang mungkin berbeda.

---

### 7. `-p`, `--permanent`
**Deskripsi:** Dengan opsi ini, Anda dapat mengembalikan alamat MAC perangkat ke nilai permanennya, yaitu alamat MAC asli yang diberikan oleh pabrikan. Ini berguna jika Anda ingin menghapus semua perubahan dan kembali ke konfigurasi awal.

**Contoh penggunaan:**
```bash
macchanger -p wlan0
```
**Apa yang terjadi:** Alamat MAC pada perangkat `wlan0` akan diatur kembali ke alamat MAC yang asli.

---

### 8. `-r`, `--random`
**Deskripsi:** Opsi ini mengatur alamat MAC menjadi sepenuhnya acak. Ini berarti Anda tidak akan tahu sebelumnya alamat MAC yang akan diatur, dan tidak akan ada keterkaitan dengan alamat MAC yang ada.

**Contoh penggunaan:**
```bash
macchanger -r wlan0
```
**Apa yang terjadi:** Alamat MAC untuk perangkat `wlan0` akan diganti dengan alamat MAC acak yang baru.

---

### 9. `-l`, `--list[=keyword]`
**Deskripsi:** Opsi ini digunakan untuk mencetak daftar vendor yang dikenal, dengan opsi untuk menggunakan kata kunci tertentu untuk memfilter hasil. Ini berguna jika Anda ingin mencari alamat MAC dari vendor tertentu.

**Contoh penggunaan:**
```bash
macchanger -l
```
**Apa yang terjadi:** Daftar vendor yang dikenal akan ditampilkan di terminal.

---

### 10. `-b`, `--bia`
**Deskripsi:** Opsi ini menunjukkan seolah-olah alamat MAC yang digunakan adalah alamat yang terbakar (BIA). Ini sering kali digunakan untuk mengelabui perangkat lain agar percaya bahwa Anda menggunakan alamat MAC yang tetap.

**Contoh penggunaan:**
```bash
macchanger -b wlan0
```
**Apa yang terjadi:** Anda akan mengonfigurasi `wlan0` untuk beroperasi dengan cara yang terlihat seperti menggunakan BIA.

---

### 11. `-m`, `--mac=XX:XX:XX:XX:XX:XX`
**Deskripsi:** Opsi ini digunakan untuk mengatur alamat MAC ke nilai tertentu yang Anda tentukan. Anda dapat memasukkan alamat MAC yang diinginkan dalam format yang benar (misalnya, `12:34:56:78:9A:BC`).

**Contoh penggunaan:**
```bash
macchanger -m 12:34:56:78:9A:BC wlan0
```
**Apa yang terjadi:** Alamat MAC untuk perangkat `wlan0` akan diubah menjadi `12:34:56:78:9A:BC`.

---

Dengan penjelasan ini, diharapkan pengguna Linux awam dapat memahami cara kerja dan fungsi masing-masing opsi pada `macchanger` dengan lebih baik.
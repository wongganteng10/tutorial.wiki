Berikut adalah penjelasan tentang perintah `sed` yang digunakan untuk mengganti teks dalam file, yang dapat kamu gunakan untuk membuat wiki:

---

### Penggunaan `sed` untuk Mengganti Teks dalam File

**Deskripsi:**
`sed` adalah stream editor yang digunakan untuk memanipulasi dan mengedit teks. Perintah ini sering digunakan dalam skrip shell dan terminal untuk melakukan penggantian teks, penghapusan, dan operasi lainnya pada isi file.

**Sintaks Umum:**
```bash
sed [options] 's/pola/ganti/g' nama_file
```

**Parameter:**
- `s`: Menunjukkan bahwa kita akan melakukan substitusi (penggantian).
- `pola`: String yang ingin dicari dalam file.
- `ganti`: String yang akan menggantikan pola yang ditemukan.
- `g`: (opsional) Menunjukkan bahwa penggantian harus dilakukan untuk **semua** kemunculan dalam satu baris. Jika tidak ada `g`, hanya kemunculan pertama dalam setiap baris yang akan diganti.
- `-i`: (opsional) Mengedit file secara langsung (in-place), sehingga perubahan akan disimpan ke dalam file yang sama.

**Contoh Perintah:**
```bash
sed -i 's/CE:32:E5:16:CD:33/KL:89:fr:134CD:22/g' namafile.txt
```

**Penjelasan Contoh:**
- `sed`: Memanggil program `sed`.
- `-i`: Mengedit file `namafile.txt` secara langsung tanpa perlu menyimpannya ke file baru.
- `'s/CE:32:E5:16:CD:33/KL:89:fr:134CD:22/g'`: Mencari semua kemunculan string `CE:32:E5:16:CD:33` dan menggantinya dengan `KL:89:fr:134CD:22` dalam file.
- `namafile.txt`: Nama file yang akan diedit.

**Hasil:**
Setelah menjalankan perintah di atas, semua kemunculan `CE:32:E5:16:CD:33` dalam `namafile.txt` akan diganti dengan `KL:89:fr:134CD:22`. 

Contoh isi file sebelum dan sesudah:
- **Sebelum:**
  ```
  "/tmp/ag1/www/ag.et_currentpass.txt"
  aircrack-ng -a 2 -b CE:32:E5:16:CD:33 -w "/tmp/ag1/www/ag.et_currentpass.txt" "/root/handshake-CE:32:E5:16:CD:33.cap" | grep "KEY FOUND!" > /dev/null
  if [ "$?" = "0" ]; then
  ```

- **Sesudah:**
  ```
  "/tmp/ag1/www/ag.et_currentpass.txt"
  aircrack-ng -a 2 -b KL:89:fr:134CD:22 -w "/tmp/ag1/www/ag.et_currentpass.txt" "/root/handshake-KL:89:fr:134CD:22.cap" | grep "KEY FOUND!" > /dev/null
  if [ "$?" = "0" ]; then
  ```

---

Kamu dapat menyesuaikan konten ini sesuai kebutuhan wiki yang ingin kamu buat. Jika ada yang perlu ditambahkan atau diubah, silakan beri tahu!
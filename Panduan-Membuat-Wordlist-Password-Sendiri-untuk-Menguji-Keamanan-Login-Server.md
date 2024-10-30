**Panduan Membuat Wordlist Password Sendiri untuk Menguji Keamanan Login Server**

Untuk menguji keamanan login server, kamu bisa membuat *wordlist* atau daftar kata sandi sendiri. Berikut beberapa cara yang bisa kamu gunakan di Kali Linux, khususnya dengan alat seperti **Crunch** atau **CeWL**.

### 1. **Menggunakan Crunch**
Crunch adalah alat di Kali Linux yang berguna untuk membuat *wordlist* berdasarkan kriteria seperti panjang karakter dan jenis karakter. Berikut cara menggunakannya:

#### Contoh Penggunaan Crunch:
- Untuk membuat *wordlist* dengan panjang password 8-12 karakter yang hanya terdiri dari huruf kecil:
  ```bash
  crunch 8 12 abcdefghijklmnopqrstuvwxyz -o wordlist.txt
  ```
  
- Untuk membuat *wordlist* berisi huruf besar, kecil, angka, dan simbol dengan panjang password 8-10 karakter:
  ```bash
  crunch 8 10 abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*() -o wordlist.txt
  ```

- Untuk menambahkan kata spesifik dalam kombinasi, gunakan pola:
  ```bash
  crunch 8 8 -t password@@ -o wordlist.txt
  ```
  Ini akan menghasilkan kombinasi seperti `password01`, `password02`, dst.

### 2. **Menggunakan CeWL**
Jika ingin membuat *wordlist* dari kata-kata di situs web atau dokumen, gunakan **CeWL**. Alat ini mengambil kata-kata dari situs web untuk membuat *wordlist*.

Instal CeWL:
```bash
sudo apt install cewl
```

Lalu, jalankan CeWL untuk *crawl* situs web dan menghasilkan *wordlist*:
```bash
cewl https://website-kamu.com -w wordlist.txt
```

### 3. **Menggunakan Data yang Sudah Ada**
Jika kamu sudah memiliki daftar nama pengguna atau kata sandi, kamu bisa menggabungkannya atau membuat variasi dengan alat seperti **John the Ripper** atau **Hashcat**.

### 4. **Menulis Script Sendiri (Opsional)**
Kamu juga bisa membuat script Python untuk menghasilkan kombinasi tertentu:

#### Contoh Script Python:
```python
import itertools

chars = 'abcdefghijklmnopqrstuvwxyz0123456789'

with open('wordlist.txt', 'w') as f:
    for length in range(8, 13):
        for password in itertools.product(chars, repeat=length):
            f.write(''.join(password) + '\n')

print("Wordlist selesai dibuat!")
```

### 5. **Wordlist Tanggal Lahir**
Jika ingin *wordlist* berdasarkan tanggal lahir dengan format `dd-mm-yyyy`, kamu bisa menggunakan script Python berikut:

```python
from datetime import datetime, timedelta

start_date = datetime(1950, 1, 1)
end_date = datetime(2024, 12, 31)

with open('wordlist_tanggal_lahir.txt', 'w') as f:
    current_date = start_date
    while current_date <= end_date:
        password = current_date.strftime('%d-%m-%Y')
        f.write(password + '\n')
        current_date += timedelta(days=1)

print("Wordlist selesai dibuat!")
```

### 6. **Wordlist Pola Numerik**
Misalnya, kamu ingin membuat urutan angka dari `212103001` hingga `212103999`:

```python
start_number = 212103001
end_number = 212103999

with open('wordlist_numerik.txt', 'w') as f:
    for number in range(start_number, end_number + 1):
        f.write(str(number) + '\n')

print("Wordlist selesai dibuat!")
```

### Menggunakan Wordlist dengan Hydra
Setelah membuat *wordlist*, kamu bisa menggunakannya dengan alat seperti **Hydra**:

```bash
hydra -l admin -P wordlist.txt http-post-form "URL_FORMULIR_LOGIN:username=^USER^&password=^PASS^:Sukses"
```

Pastikan uji coba ini hanya dilakukan pada sistem milik sendiri atau yang kamu punya izin untuk menguji.
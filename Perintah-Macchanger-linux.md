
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

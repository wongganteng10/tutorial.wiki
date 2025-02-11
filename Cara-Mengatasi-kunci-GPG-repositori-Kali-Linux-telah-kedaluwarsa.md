# Cara Mengatasi kunci GPG repositori Kali Linux telah kedaluwarsa

Error ini terjadi karena **kunci GPG repositori Kali Linux telah kedaluwarsa**, sehingga sistem tidak dapat memverifikasi keaslian paket dari repository. Untuk memperbaikinya, kamu perlu memperbarui atau mengimpor ulang kunci GPG yang benar.  

### **Solusi: Perbarui Kunci GPG**
Jalankan perintah berikut:  

```bash
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys ED444FF07D8D0BF6
```

Jika perintah di atas tidak berhasil, coba gunakan metode berikut:  

```bash
wget -q -O - https://archive.kali.org/archive-key.asc | sudo tee /etc/apt/trusted.gpg.d/kali-archive-keyring.asc
```

Setelah itu, coba jalankan kembali perintah update:  

```bash
sudo apt update
```

**Jika masih error**, kamu bisa mencoba **menghapus kunci lama dan mengimpor ulang kunci baru**:  

```bash
sudo apt-key del ED444FF07D8D0BF6
wget -q -O - https://archive.kali.org/archive-key.asc | sudo apt-key add -
sudo apt update
```

Coba jalankan kembali `sudo apt update` untuk melihat apakah error sudah hilang. 🔥
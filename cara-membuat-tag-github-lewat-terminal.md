Tentu, ini adalah file Markdown (`file.md`) yang berisi langkah-langkah untuk membuat dan menggunakan **Git tags** melalui **terminal** (command line).

````markdown
# 🏷️ Cara Membuat dan Menggunakan Git Tags Melalui Terminal

Git tags adalah penanda penting dalam riwayat repositori Anda, sering digunakan untuk menandai rilis (versions) tertentu, seperti `v1.0.0` atau `beta-2`.

---

## 1. Melihat Tags yang Sudah Ada

Sebelum membuat tag baru, Anda bisa melihat tag yang sudah ada dalam repositori lokal Anda:

```bash
git tag
````

Untuk melihat tag dengan informasi tambahan (seperti nama pembuat dan tanggal), gunakan opsi `-n`:

```bash
git tag -n
```

-----

## 2\. Membuat Tag Baru

Ada dua jenis utama tags di Git: **Annotated tags** dan **Lightweight tags**.

### A. Annotated Tags (Direkomendasikan)

Annotated tags disimpan sebagai objek lengkap di database Git. Tags ini berisi nama penanda (tagger), tanggal, dan pesan tagging. Ini direkomendasikan untuk rilis yang perlu diaudit (di-tracking).

Gunakan opsi `-a` (annotated) dan `-m` (message):

```bash
git tag -a v1.0.0 -m "Versi stabil pertama dari proyek"
```

  * Ganti `v1.0.0` dengan nama tag yang Anda inginkan.
  * Ganti `"Versi stabil pertama dari proyek"` dengan pesan yang relevan.

### B. Lightweight Tags

Lightweight tags hanyalah penunjuk ke commit tertentu, seperti cabang yang tidak berubah. Tags ini tidak menyimpan informasi tambahan.

```bash
git tag v1.0-lw
```

-----

## 3\. Tagging Commit Sebelumnya

Anda juga dapat membuat tag pada commit yang sudah ada (bukan commit terbaru). Anda perlu mencari **SHA-1 checksum** dari commit tersebut.

### A. Cari SHA-1 Commit

Gunakan `git log` untuk menemukan SHA-1 commit yang ingin Anda tag:

```bash
git log --pretty=oneline
```

### B. Membuat Tag pada Commit Tertentu

Setelah Anda mendapatkan SHA-1 (misalnya, `a1b2c3d4e5f6`), buat tag annotated:

```bash
git tag -a v0.9-beta -m "Rilis beta sebelum v1.0" a1b2c3d4e5f6
```

-----

## 4\. Mengirim Tags ke Remote Repository (GitHub)

Secara default, perintah `git push` tidak mengirimkan tags ke remote server (seperti GitHub). Anda harus secara eksplisit **mendorong** (push) tags ke remote.

### A. Mendorong Tag Tunggal

Untuk mendorong tag tunggal yang baru Anda buat:

```bash
git push origin v1.0.0
```

  * Ganti `origin` dengan nama remote Anda jika berbeda.
  * Ganti `v1.0.0` dengan nama tag Anda.

### B. Mendorong Semua Tags Sekaligus

Untuk mendorong **semua** tags lokal Anda ke remote:

```bash
git push --tags
```

-----

## 5\. Menghapus Tags

### A. Menghapus Tag Lokal

```bash
git tag -d v1.0.0
```

### B. Menghapus Tag di Remote (GitHub)

Anda harus mendorong penghapusan tag ke remote. Ada dua cara untuk melakukannya:

**Cara 1 (Menggunakan `--delete`):**

```bash
git push origin --delete tag v1.0.0
```

**Cara 2 (Menggunakan sintaks kosong):**

```bash
git push origin :refs/tags/v1.0.0
```

-----

## 6\. Checkout (Mengakses) Tag

Untuk melihat kondisi repositori pada saat tag dibuat, Anda bisa melakukan **checkout** ke tag tersebut. Ini akan menempatkan Anda pada **detached HEAD state**.

```bash
git checkout v1.0.0
```

  * **Penting:** Jika Anda ingin membuat perubahan dari versi ini, buatlah cabang baru dari tag tersebut (misalnya, untuk hotfix):
    ```bash
    git checkout -b hotfix/v1.0.0-bugfix v1.0.0
    ```

<!-- end list -->

```

Apakah Anda ingin saya membuat file ini dan menyimpannya di GitHub Gist, atau apakah Anda memiliki pertanyaan lain tentang Git?
```
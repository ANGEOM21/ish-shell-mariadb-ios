# MariaDB 13.1.0 for iSH (iOS/iPadOS)

Repositori ini berisi *Alpine Package Keeper* (APK) kustom dan skrip otomasi untuk menjalankan **MariaDB (versi 13.1.0)** secara mulus di dalam **iSH Shell** (emulator Alpine Linux untuk iOS/iPadOS).

Dikarenakan limitasi *environment* pada iSH, proses instalasi dan konfigurasi MariaDB secara manual bisa menjadi sangat rumit (terutama terkait izin direktori dan *service management*). Proyek ini membungkus semuanya ke dalam satu paket `.apk` yang siap pakai, lengkap dengan skrip manajemen instan.

## 📦 Fitur Utama

- **Pre-configured `my.cnf`**: Pengaturan lokasi *socket* dan *data directory* yang sudah disesuaikan untuk iSH.
- **Auto-setup User**: Otomatis membuat *user* dan *group* `mysql` saat paket diinstal.
- **Custom Helper Scripts**: Perintah khusus (`mariadb-start`, `mariadb-stop`, dll.) untuk mempermudah operasional *database* tanpa perlu mengetikkan parameter panjang.

---

## 🚀 Tata Cara Instalasi

1. Pastikan Anda sudah memindahkan file `ish-mariadb-13.1.0-r0.apk` ke dalam *file system* iSH Anda.
2. Jalankan perintah instalasi menggunakan `apk` dengan flag *allow untrusted* (karena ini adalah paket kustom yang tidak ditandatangani oleh repositori resmi Alpine):
   ```bash
   apk add --allow-untrusted ish-mariadb-13.1.0-r0.apk
   ```

---

## 🛠️ Tata Cara Penggunaan (Dokumentasi Skrip)

Setelah instalasi selesai, paket ini menyediakan 4 (empat) perintah utama yang bisa langsung Anda panggil dari terminal mana pun di iSH:

### 1. Inisialisasi Database
Jika ini adalah pertama kalinya Anda menginstal MariaDB, Anda **wajib** melakukan inisialisasi awal untuk membuat kerangka dasar sistem *database*.
```bash
mariadb-init
```
*(Perintah ini akan secara otomatis membuat *data directory* di `/var/lib/mysql` dan memberikan izin kepemilikan yang tepat kepada *user* `mysql`)*.

### 2. Menjalankan MariaDB
Untuk menyalakan *service* MariaDB dan menjalankannya di *background*:
```bash
mariadb-start
```

### 3. Mengecek Status MariaDB
Untuk memeriksa apakah mesin *database* sedang menyala atau mati, serta mengetahui ID Proses (PID)-nya:
```bash
mariadb-status
```

### 4. Mematikan MariaDB
Untuk mematikan *service* MariaDB secara aman dan bersih:
```bash
mariadb-stop
```

---

## 📂 Struktur Proyek (Untuk Developer)

Jika Anda ingin memodifikasi atau melakukan *build* ulang paket ini:
- `APKBUILD`: Berisi resep utama (*build script*) yang mendefinisikan struktur paket, *symlink*, dan memindahkan file.
- `ish-mariadb.post-install`: Skrip otomatis yang dijalankan pasca instalasi untuk membuat akun `mysql` dan mengatur izin folder `/var/lib/mysql`.
- `mariadb-*`: Skrip-skrip *bash helper* yang di-inject ke dalam direktori `/usr/bin/` milik *user*.
- `my.cnf`: Konfigurasi minimalis MariaDB.

---

*Dibuat khusus untuk mempermudah deployment database di lingkungan iSH. Happy Coding!*

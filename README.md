
# Instalasi Nextcloud pada Ubuntu 26.04 LTS

Dokumentasi instalasi Nextcloud secara manual pada Ubuntu Desktop 26.04.1 LTS tanpa menggunakan Docker.

## 1. Informasi Lingkungan

| Komponen | Versi / Konfigurasi |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Codename | Resolute |
| Nextcloud | 31.0.4 |
| PHP | 8.3.38 |
| PHP bawaan Ubuntu | 8.5.4 |
| Apache | 2.4.66 |
| MariaDB | 11.8.6 |
| PHP-FPM | 127.0.0.1:9000 |
| Database | `nextcloud_db` |
| Database User | `nc_user` |
| URL Nextcloud | http://nextcloud.local |
| Application Directory | `/var/www/nextcloud` |
| Data Directory | `/var/ncdata` |
| Timezone | Asia/Jakarta |

## 2. Arsitektur Instalasi

Nextcloud menggunakan beberapa komponen utama:

- **Apache2:** Web server untuk melayani permintaan HTTP.
- **PHP 8.3.38:** Lingkungan eksekusi Nextcloud.
- **PHP-FPM:** Penghubung antara Apache dan PHP.
- **MariaDB:** Database untuk menyimpan informasi aplikasi.
- **Redis:** Layanan pendukung yang disiapkan untuk optimasi cache dan file locking.
- **Nextcloud:** Aplikasi penyimpanan dan manajemen file terpusat.

PHP 8.3.38 dipasang secara terpisah di `/opt/php83` agar tidak mengubah PHP bawaan Ubuntu.

## 3. Tahapan Instalasi

### 3.1. Pemeriksaan Sistem

Melakukan pemeriksaan awal terhadap sistem operasi, kapasitas penyimpanan, RAM, paket, serta layanan yang sudah berjalan.

Sistem yang digunakan:

```bash
lsb_release -a
free -h
df -h
```

Pemeriksaan ini dilakukan untuk memastikan lingkungan siap digunakan dan menghindari konflik dengan aplikasi lain.

### 3.2. Instalasi PHP 8.3.38

PHP 8.3.38 dikompilasi secara manual dari source code resmi PHP.

Lokasi source code:

```text
/usr/local/src/php-8.3.38
```

Lokasi instalasi:

```text
/opt/php83
```

Ekstensi PHP yang disiapkan meliputi:

- BCMath
- cURL
- GD
- Intl
- Mbstring
- MySQLi
- PDO MySQL
- OpenSSL
- Sodium
- XML
- ZIP
- Fileinfo
- OPcache

Konfigurasi PHP dilakukan melalui:

```text
/opt/php83/etc/php.ini
```

Beberapa konfigurasi PHP yang diterapkan:

```ini
output_buffering = 0
max_execution_time = 360
max_input_time = 360
memory_limit = 512M
post_max_size = 2G
upload_max_filesize = 2G
date.timezone = Asia/Jakarta
```

OPcache juga diaktifkan untuk mendukung performa aplikasi.

### 3.3. Konfigurasi PHP-FPM

PHP-FPM dikonfigurasi agar Nextcloud menggunakan PHP 8.3.38.

Konfigurasi utama:

```text
/opt/php83/etc/php-fpm.conf
/opt/php83/etc/php-fpm.d/www.conf
```

PHP-FPM menggunakan alamat:

```text
127.0.0.1:9000
```

Service systemd dibuat pada:

```text
/etc/systemd/system/php83-fpm.service
```

Perintah pemeriksaan:

```bash
sudo systemctl status php83-fpm
```

### 3.4. Konfigurasi Apache2

Modul Apache yang diaktifkan:

```bash
sudo a2enmod proxy_fcgi rewrite headers
```

VirtualHost Nextcloud dibuat pada:

```text
/etc/apache2/sites-available/nextcloud.conf
```

Konfigurasi:

```apache
<VirtualHost *:80>
    ServerName nextcloud.local

    DocumentRoot /var/www/nextcloud

    <Directory /var/www/nextcloud>
        Require all granted
        AllowOverride All
        Options FollowSymLinks MultiViews

        <IfModule mod_dav.c>
            Dav off
        </IfModule>
    </Directory>

    <FilesMatch \.php$>
        SetHandler "proxy:fcgi://127.0.0.1:9000"
    </FilesMatch>

    ErrorLog ${APACHE_LOG_DIR}/nextcloud-error.log
    CustomLog ${APACHE_LOG_DIR}/nextcloud-access.log combined
</VirtualHost>
```

Aktifkan konfigurasi:

```bash
sudo a2ensite nextcloud.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Tambahkan alamat lokal pada `/etc/hosts`:

```text
127.0.0.1 nextcloud.local
```

Nextcloud dapat diakses melalui:

```text
http://nextcloud.local
```

### 3.5. Persiapan Database MariaDB

Database Nextcloud dibuat menggunakan MariaDB.

Database:

```sql
CREATE DATABASE nextcloud_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_general_ci;
```

User database:

```sql
GRANT ALL PRIVILEGES ON nextcloud_db.*
TO 'nc_user'@'localhost';

FLUSH PRIVILEGES;
```

Konfigurasi koneksi database:

| Parameter | Nilai |
|---|---|
| Database Name | `nextcloud_db` |
| Database User | `nc_user` |
| Database Host | `127.0.0.1:3306` |

**Catatan:** Host database menggunakan `127.0.0.1:3306`, bukan `localhost`, karena sebelumnya terdapat kendala koneksi melalui Unix socket MariaDB.

### 3.6. Instalasi Nextcloud 31.0.4

Source code Nextcloud diekstrak ke:

```text
/var/www/nextcloud
```

Hak akses direktori aplikasi disesuaikan dengan user web server:

```bash
sudo chown -R www-data:www-data /var/www/nextcloud
```

Instalasi dilanjutkan melalui browser dengan mengisi informasi akun administrator dan konfigurasi database.

Setelah instalasi selesai, periksa status Nextcloud:

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ status
```

Hasil pemeriksaan:

```text
installed: true
version: 31.0.4.1
versionstring: 31.0.4
maintenance: false
needsDbUpgrade: false
```

## 4. Pemindahan Direktori Data Nextcloud

### 4.1. Direktori Awal

Pada awal instalasi, direktori data berada di:

```text
/var/www/nextcloud/data
```

Direktori tersebut kemudian dipindahkan secara logis ke luar DocumentRoot Apache untuk memisahkan file aplikasi dan data pengguna.

Direktori tujuan:

```text
/var/ncdata
```

### 4.2. Mengaktifkan Maintenance Mode

Sebelum memindahkan data, aktifkan maintenance mode:

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ maintenance:mode --on
```

Kemudian hentikan Apache dan PHP-FPM:

```bash
sudo systemctl stop apache2
sudo systemctl stop php83-fpm
```

### 4.3. Menyalin Data

Salin seluruh isi direktori data lama:

```bash
sudo cp -a /var/www/nextcloud/data/. /var/ncdata/
```

Periksa kepemilikan dan hak akses:

```bash
sudo chown -R www-data:www-data /var/ncdata
sudo chmod 770 /var/ncdata
```

### 4.4. Mengubah Konfigurasi Nextcloud

Edit file:

```text
/var/www/nextcloud/config/config.php
```

Ubah konfigurasi direktori data menjadi:

```php
'datadirectory' => '/var/ncdata',
```

### 4.5. Menjalankan Kembali Layanan

Jalankan PHP-FPM dan Apache:

```bash
sudo systemctl start php83-fpm
sudo systemctl start apache2
```

Nonaktifkan maintenance mode:

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ maintenance:mode --off
```

## 5. Verifikasi Instalasi

### 5.1. Memeriksa Status Nextcloud

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ status
```

Status terakhir:

```text
installed: true
version: 31.0.4.1
versionstring: 31.0.4
maintenance: false
needsDbUpgrade: false
```

### 5.2. Memeriksa Direktori Data Aktif

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ config:system:get datadirectory
```

Hasil:

```text
/var/ncdata
```

### 5.3. Memeriksa Struktur Direktori Data

```bash
sudo ls -lah /var/ncdata
```

Struktur direktori:

```text
/var/ncdata/
├── .htaccess
├── .ncdata
├── appdata_ocl5v1l3hkvy/
├── barisetiawan51/
│   └── files/
│       ├── Documents/
│       ├── Photos/
│       ├── Templates/
│       ├── Nextcloud Manual.pdf
│       ├── Nextcloud intro.mp4
│       ├── Nextcloud.png
│       ├── Readme.md
│       └── ...
├── index.html
└── nextcloud.log
```

### 5.4. Memeriksa Akses HTTP

```bash
curl -I http://nextcloud.local
```

Hasil:

```text
HTTP/1.1 302 Found
Location: http://nextcloud.local/index.php/login
```

Respons HTTP 302 menunjukkan Nextcloud dapat diakses dan mengarahkan permintaan ke halaman login.

## 6. Status Pekerjaan

### Selesai

- [x] Pemeriksaan lingkungan Ubuntu.
- [x] Persiapan PHP 8.3.38.
- [x] Kompilasi dan instalasi PHP 8.3.38.
- [x] Konfigurasi ekstensi PHP dan OPcache.
- [x] Konfigurasi PHP-FPM.
- [x] Pembuatan service PHP-FPM.
- [x] Konfigurasi Apache2.
- [x] Pembuatan VirtualHost Nextcloud.
- [x] Instalasi dan konfigurasi MariaDB.
- [x] Pembuatan database dan user Nextcloud.
- [x] Instalasi Nextcloud 31.0.4.
- [x] Pemindahan direktori data ke `/var/ncdata`.
- [x] Pemeriksaan status Nextcloud.
- [x] Pemeriksaan direktori data aktif.
- [x] Pemeriksaan akses HTTP.

### Belum Dilakukan

- [ ] Instalasi ekstensi APCu.
- [ ] Integrasi Redis dengan Nextcloud.
- [ ] Konfigurasi background jobs menggunakan Cron.
- [ ] Optimasi PHP-FPM.
- [ ] Pemeriksaan keamanan melalui Administration Overview.
- [ ] Pengujian upload dan download file baru.
- [ ] Backup database, konfigurasi, dan data.
- [ ] Upgrade Nextcloud ke versi berikutnya secara bertahap.

## 7. Rencana Pekerjaan Selanjutnya

Tahap selanjutnya difokuskan pada optimasi dan persiapan upgrade Nextcloud.

| No. | Pekerjaan | Tujuan |
|---|---|---|
| 1 | Instalasi APCu | Mengaktifkan cache lokal PHP |
| 2 | Integrasi Redis | Mengoptimalkan cache dan transactional file locking |
| 3 | Konfigurasi Cron | Menjalankan background jobs secara otomatis |
| 4 | Optimasi PHP-FPM | Menyesuaikan penggunaan resource server |
| 5 | Pemeriksaan keamanan | Memeriksa konfigurasi dan peringatan Nextcloud |
| 6 | Backup | Menyiapkan pemulihan sebelum upgrade |
| 7 | Upgrade Nextcloud | Melakukan pembaruan versi secara bertahap sesuai jalur upgrade resmi |

## 8. Catatan Penting

1. PHP bawaan Ubuntu 8.5.4 tetap dipertahankan dan tidak diubah.
2. PHP 8.3.38 dipasang secara terpisah di `/opt/php83`.
3. Instalasi dilakukan secara manual tanpa Docker.
4. Redis sudah terpasang dan berjalan, tetapi belum diintegrasikan dengan Nextcloud.
5. APCu belum dipasang.
6. Direktori `/var/www/nextcloud/data` masih dipertahankan sebagai cadangan sementara. Jangan dihapus sebelum seluruh verifikasi selesai.
7. Nextcloud 31.0.4 belum diperbarui ke versi berikutnya.
8. Sebelum melakukan upgrade, kompatibilitas PHP, MariaDB, dan persyaratan setiap versi Nextcloud harus diperiksa terlebih dahulu.

## 9. Kesimpulan

Instalasi Nextcloud 31.0.4 pada Ubuntu Desktop 26.04.1 LTS telah berhasil dilakukan secara manual tanpa menggunakan Docker.

Apache2, PHP-FPM, dan MariaDB telah dikonfigurasi dan berhasil digunakan oleh Nextcloud. Direktori penyimpanan data juga telah dipindahkan ke `/var/ncdata`, terpisah dari direktori aplikasi.

Berdasarkan pemeriksaan terakhir, Nextcloud berada dalam kondisi aktif, tidak dalam maintenance mode, dan tidak memiliki proses pembaruan database yang tertunda.

Tahap berikutnya adalah melakukan optimasi cache, konfigurasi background jobs, pemeriksaan keamanan, serta menyiapkan backup sebelum melanjutkan upgrade Nextcloud secara bertahap.


# Instalasi dan Upgrade Nextcloud pada Ubuntu 26.04 LTS

Dokumentasi ini berisi tahapan instalasi Nextcloud secara manual pada Ubuntu Desktop 26.04.1 LTS, dilanjutkan dengan proses pembaruan versi Nextcloud secara bertahap.

Instalasi dilakukan tanpa Docker dengan menggunakan Apache2, PHP-FPM, dan MariaDB.

## 1. Informasi Lingkungan

| Komponen | Versi / Konfigurasi |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Codename | Resolute |
| Nextcloud awal | 31.0.4 |
| PHP Nextcloud | 8.3.38 |
| PHP bawaan Ubuntu | 8.5.4 |
| Apache | 2.4.66 |
| MariaDB | 11.8.6 |
| Database | `nextcloud_db` |
| Database User | `nc_user` |
| PHP-FPM | 127.0.0.1:9000 |
| URL Nextcloud | http://nextcloud.local |
| Direktori aplikasi | `/var/www/nextcloud` |
| Direktori data | `/var/ncdata` |
| Timezone | Asia/Jakarta |

## 2. Tujuan Pekerjaan

Pekerjaan ini memiliki beberapa tujuan utama:

1. Menyiapkan dan memasang Nextcloud pada lingkungan Ubuntu 26.04.1 LTS.
2. Mengonfigurasi web server, PHP, dan database agar Nextcloud dapat berjalan dengan baik.
3. Memisahkan direktori aplikasi dan direktori penyimpanan data pengguna.
4. Memastikan instalasi Nextcloud berjalan dengan normal.
5. Melakukan pembaruan Nextcloud dari versi awal menuju versi yang lebih baru.
6. Memastikan data, konfigurasi, dan fungsionalitas aplikasi tetap terjaga setelah proses pembaruan.

---

# BAGIAN I — INSTALASI NEXTCLOUD

## 3. Persiapan Lingkungan

Sebelum instalasi, dilakukan pemeriksaan terhadap sistem operasi, kapasitas penyimpanan, RAM, serta layanan yang sudah berjalan.

Perintah pemeriksaan:

```bash
lsb_release -a
free -h
df -h
```

Komponen yang digunakan:

- Apache2 sebagai web server.
- PHP 8.3.38 sebagai lingkungan eksekusi Nextcloud.
- PHP-FPM sebagai penghubung Apache dan PHP.
- MariaDB sebagai database.
- Redis sebagai layanan pendukung yang disiapkan untuk optimasi berikutnya.

## 4. Instalasi PHP 8.3.38

PHP 8.3.38 dipasang secara terpisah melalui proses kompilasi source code resmi PHP.

Lokasi source code:

```text
/usr/local/src/php-8.3.38
```

Lokasi instalasi:

```text
/opt/php83
```

PHP dikonfigurasi dengan dukungan ekstensi yang diperlukan Nextcloud, antara lain:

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

Konfigurasi PHP:

```text
/opt/php83/etc/php.ini
```

Pengaturan utama:

```ini
output_buffering = 0
max_execution_time = 360
max_input_time = 360
memory_limit = 512M
post_max_size = 2G
upload_max_filesize = 2G
date.timezone = Asia/Jakarta
```

PHP bawaan Ubuntu versi 8.5.4 tetap dipertahankan dan tidak diubah.

## 5. Konfigurasi PHP-FPM

PHP-FPM digunakan agar Apache dapat menjalankan Nextcloud menggunakan PHP 8.3.38.

Konfigurasi:

```text
/opt/php83/etc/php-fpm.conf
/opt/php83/etc/php-fpm.d/www.conf
```

PHP-FPM berjalan melalui:

```text
127.0.0.1:9000
```

Service systemd:

```text
/etc/systemd/system/php83-fpm.service
```

Pemeriksaan service:

```bash
sudo systemctl status php83-fpm
```

## 6. Konfigurasi Apache2

Aktifkan modul Apache yang diperlukan:

```bash
sudo a2enmod proxy_fcgi rewrite headers
```

Buat konfigurasi VirtualHost:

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

Aktifkan VirtualHost:

```bash
sudo a2ensite nextcloud.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Tambahkan konfigurasi lokal pada `/etc/hosts`:

```text
127.0.0.1 nextcloud.local
```

Akses Nextcloud melalui:

```text
http://nextcloud.local
```

## 7. Konfigurasi MariaDB

Buat database untuk Nextcloud:

```sql
CREATE DATABASE nextcloud_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_general_ci;
```

Buat user database dan berikan hak akses:

```sql
GRANT ALL PRIVILEGES ON nextcloud_db.*
TO 'nc_user'@'localhost';

FLUSH PRIVILEGES;
```

Konfigurasi database:

| Parameter | Nilai |
|---|---|
| Database Name | `nextcloud_db` |
| Database User | `nc_user` |
| Database Host | `127.0.0.1:3306` |

**Catatan:** Koneksi menggunakan `127.0.0.1:3306` karena sebelumnya terdapat kendala koneksi MariaDB melalui `localhost`.

## 8. Instalasi Nextcloud 31.0.4

Source code Nextcloud 31.0.4 diekstrak ke:

```text
/var/www/nextcloud
```

Atur kepemilikan direktori:

```bash
sudo chown -R www-data:www-data /var/www/nextcloud
```

Instalasi kemudian dilakukan melalui browser dengan mengisi:

- Username dan password administrator.
- Database yang sudah dibuat.
- Username database.
- Password database.
- Host database.
- Direktori penyimpanan data.

Setelah instalasi selesai, periksa status:

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ status
```

Hasil:

```text
installed: true
version: 31.0.4.1
versionstring: 31.0.4
maintenance: false
needsDbUpgrade: false
```

## 9. Pemindahan Direktori Data

Direktori data awal:

```text
/var/www/nextcloud/data
```

Direktori data tujuan:

```text
/var/ncdata
```

Aktifkan maintenance mode:

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ maintenance:mode --on
```

Hentikan Apache dan PHP-FPM:

```bash
sudo systemctl stop apache2
sudo systemctl stop php83-fpm
```

Salin data:

```bash
sudo cp -a /var/www/nextcloud/data/. /var/ncdata/
```

Sesuaikan hak akses:

```bash
sudo chown -R www-data:www-data /var/ncdata
sudo chmod 770 /var/ncdata
```

Ubah konfigurasi:

```text
/var/www/nextcloud/config/config.php
```

Menjadi:

```php
'datadirectory' => '/var/ncdata',
```

Jalankan kembali layanan:

```bash
sudo systemctl start php83-fpm
sudo systemctl start apache2
```

Nonaktifkan maintenance mode:

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ maintenance:mode --off
```

Periksa direktori data aktif:

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ config:system:get datadirectory
```

Hasil:

```text
/var/ncdata
```

Direktori lama `/var/www/nextcloud/data` tetap dipertahankan sebagai cadangan sementara.

## 10. Verifikasi Hasil Instalasi

Pemeriksaan dilakukan untuk memastikan Nextcloud dapat berjalan setelah instalasi dan pemindahan direktori data.

### Status aplikasi

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ status
```

### Pemeriksaan HTTP

```bash
curl -I http://nextcloud.local
```

Hasil:

```text
HTTP/1.1 302 Found
Location: http://nextcloud.local/index.php/login
```

HTTP 302 menunjukkan permintaan berhasil diproses dan diarahkan ke halaman login.

### Pemeriksaan direktori data

```bash
sudo ls -lah /var/ncdata
```

Direktori data sudah berisi:

- `.ncdata`
- `appdata_ocl5v1l3hkvy`
- `barisetiawan51`
- `nextcloud.log`
- Direktori dan file bawaan Nextcloud lainnya.

---

# BAGIAN II — PEMBARUAN VERSI NEXTCLOUD

## 11. Tujuan Upgrade

Setelah instalasi Nextcloud berhasil, pekerjaan dilanjutkan dengan pembaruan versi aplikasi.

Upgrade dilakukan untuk memperoleh versi Nextcloud yang lebih baru, memperbaiki bug, mendapatkan pembaruan keamanan, serta menjaga kompatibilitas aplikasi dengan komponen server.

Versi awal yang digunakan:

```text
Nextcloud 31.0.4
```

Pembaruan akan dilakukan secara bertahap sesuai jalur upgrade resmi Nextcloud.

## 12. Prinsip Upgrade Nextcloud

Sebelum melakukan upgrade, beberapa hal harus diperhatikan:

1. Upgrade tidak boleh melewati major version yang tidak didukung.
2. Setiap major version harus diselesaikan terlebih dahulu sebelum melanjutkan ke major version berikutnya.
3. Versi PHP harus sesuai dengan persyaratan versi Nextcloud tujuan.
4. Kompatibilitas MariaDB dan ekstensi PHP harus diperiksa.
5. Aplikasi tambahan harus diperiksa kompatibilitasnya.
6. Backup database, konfigurasi, dan direktori data wajib disiapkan.
7. Maintenance mode harus digunakan selama proses upgrade.
8. Verifikasi harus dilakukan setelah setiap tahap upgrade.

**Penting:** Nomor versi tujuan dan urutan upgrade harus ditentukan berdasarkan dokumentasi resmi Nextcloud yang berlaku ketika upgrade dilakukan. Jangan mengasumsikan bahwa Nextcloud dapat langsung diperbarui dari versi 31 ke versi terbaru.

## 13. Persiapan Sebelum Upgrade

### 13.1. Memeriksa Versi Nextcloud

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ status
```

### 13.2. Memeriksa Versi PHP

```bash
/opt/php83/bin/php -v
```

### 13.3. Memeriksa Database

```bash
sudo mariadb-admin ping
```

### 13.4. Memeriksa Service

```bash
sudo systemctl status apache2
sudo systemctl status php83-fpm
sudo systemctl status mariadb
```

### 13.5. Backup Sebelum Upgrade

Backup perlu mencakup tiga komponen utama:

- Database Nextcloud.
- Direktori konfigurasi aplikasi.
- Direktori data pengguna.

Contoh pembuatan backup database:

```bash
sudo mariadb-dump \
--single-transaction \
nextcloud_db > nextcloud_db_backup.sql
```

Contoh backup konfigurasi:

```bash
sudo tar -czf nextcloud-config-backup.tar.gz \
-C /var/www/nextcloud config
```

Contoh backup direktori data:

```bash
sudo tar -czf nextcloud-data-backup.tar.gz \
-C /var ncdata
```

Simpan hasil backup di lokasi yang aman dan pastikan file backup dapat dibaca sebelum melanjutkan upgrade.

## 14. Tahapan Upgrade

Setiap upgrade major version dilakukan melalui tahapan berikut.

### 14.1. Aktifkan Maintenance Mode

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ maintenance:mode --on
```

### 14.2. Unduh Versi Nextcloud Tujuan

Unduh paket Nextcloud sesuai versi tujuan yang telah diperiksa kompatibilitasnya melalui situs resmi Nextcloud.

Simpan paket di:

```text
/usr/local/src
```

Verifikasi checksum paket sebelum digunakan.

### 14.3. Persiapkan File Aplikasi

Lakukan backup direktori aplikasi lama dan siapkan file aplikasi versi tujuan.

Direktori aplikasi tetap menggunakan:

```text
/var/www/nextcloud
```

Jangan menimpa direktori konfigurasi dan direktori data dengan file distribusi baru.

### 14.4. Jalankan Proses Upgrade

Setelah file aplikasi diperbarui, jalankan:

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ upgrade
```

Perintah tersebut digunakan untuk menjalankan proses upgrade database dan migrasi internal Nextcloud.

### 14.5. Nonaktifkan Maintenance Mode

Setelah upgrade berhasil:

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ maintenance:mode --off
```

### 14.6. Verifikasi Versi

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ status
```

Pastikan versi yang ditampilkan sesuai dengan versi tujuan dan:

```text
maintenance: false
needsDbUpgrade: false
```

### 14.7. Pengujian Setelah Upgrade

Lakukan pemeriksaan:

- Akses halaman login.
- Login menggunakan akun administrator.
- Akses menu Files.
- Pemeriksaan file dan folder pengguna.
- Pengujian upload dan download.
- Pemeriksaan log Nextcloud.
- Pemeriksaan Administration Overview.

Setelah satu major version berhasil diverifikasi, proses dapat dilanjutkan ke major version berikutnya sesuai jalur upgrade resmi.

---

# BAGIAN III — STATUS DAN RENCANA PEKERJAAN

## 15. Status Instalasi

### Instalasi Nextcloud

- [x] Pemeriksaan lingkungan Ubuntu.
- [x] Instalasi PHP 8.3.38.
- [x] Konfigurasi PHP-FPM.
- [x] Konfigurasi Apache2.
- [x] Konfigurasi MariaDB.
- [x] Pembuatan database Nextcloud.
- [x] Instalasi Nextcloud 31.0.4.
- [x] Pemindahan direktori data ke `/var/ncdata`.
- [x] Pemeriksaan status Nextcloud.
- [x] Pemeriksaan akses HTTP.

### Persiapan Optimasi

- [ ] Instalasi APCu.
- [ ] Integrasi Redis.
- [ ] Konfigurasi background jobs menggunakan Cron.
- [ ] Optimasi PHP-FPM.
- [ ] Pemeriksaan keamanan dan performa.

### Upgrade Nextcloud

- [ ] Pemeriksaan jalur upgrade resmi.
- [ ] Pemeriksaan kompatibilitas PHP dan database.
- [ ] Backup database, konfigurasi, dan data.
- [ ] Upgrade ke major version berikutnya.
- [ ] Verifikasi setiap tahap upgrade.
- [ ] Upgrade ke major version selanjutnya sesuai jalur resmi.
- [ ] Pengujian fungsionalitas setelah upgrade.

## 16. Referensi Resmi

Dokumentasi yang digunakan sebagai acuan:

- [Nextcloud Server Administration Manual](https://docs.nextcloud.com/server/latest/admin_manual/)
- [Nextcloud Upgrade Documentation](https://docs.nextcloud.com/server/latest/admin_manual/maintenance/upgrade.html)
- [Nextcloud System Requirements](https://docs.nextcloud.com/server/latest/admin_manual/installation/system_requirements.html)
- [Nextcloud Download](https://nextcloud.com/install/)

## 17. Kesimpulan

Instalasi Nextcloud 31.0.4 pada Ubuntu Desktop 26.04.1 LTS telah berhasil dilakukan secara manual tanpa menggunakan Docker.

Komponen utama seperti Apache2, PHP-FPM, dan MariaDB telah dikonfigurasi dan berhasil digunakan oleh Nextcloud. Direktori penyimpanan data juga telah dipisahkan dari direktori aplikasi ke `/var/ncdata`.

Berdasarkan pemeriksaan terakhir, Nextcloud berada dalam kondisi aktif, tidak dalam maintenance mode, dan tidak memiliki proses upgrade database yang tertunda.

Pekerjaan selanjutnya difokuskan pada pemeriksaan kompatibilitas sistem, persiapan backup, dan pembaruan Nextcloud secara bertahap dari versi 31.0.4 menuju versi yang lebih baru. Setiap tahap pembaruan akan diverifikasi untuk memastikan aplikasi dan data tetap berjalan dengan baik.

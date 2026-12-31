# Panduan Instalasi, Konfigurasi, dan Upgrade Nextcloud pada Linux Ubuntu

## 1. Pendahuluan

Dokumentasi ini berisi panduan instalasi, konfigurasi, pemeriksaan, dan pembaruan (upgrade) Nextcloud yang berjalan secara langsung pada sistem operasi Linux Ubuntu tanpa menggunakan Docker.

Dokumentasi dibagi menjadi dua lingkungan:

1. **Lingkungan Pengujian:** Proses instalasi dan konfigurasi Nextcloud pada komputer pengujian menggunakan Ubuntu 26.04.1 LTS.
2. **Lingkungan Penerapan:** Rencana penerapan dan pembaruan Nextcloud pada server operasional di lantai 2 yang juga menggunakan sistem operasi Linux Ubuntu.

Pemisahan tersebut dilakukan agar konfigurasi yang sudah diuji tidak langsung diasumsikan sama dengan server operasional. Sebelum penerapan, diperlukan pemeriksaan kondisi aktual server, kompatibilitas versi, dan kesiapan backup.

---

# BAGIAN I — LINGKUNGAN PENGUJIAN

## 2. Spesifikasi Lingkungan Pengujian

Konfigurasi yang digunakan dalam proses instalasi:

| Komponen | Versi/Keterangan |
|---|---|
| Sistem Operasi | Ubuntu 26.04.1 LTS |
| Nextcloud | 31.0.4 |
| PHP | 8.3.38 |
| Apache | 2.4.66 |
| MariaDB | 11.8.6 |
| PHP-FPM | PHP 8.3 |
| Direktori aplikasi | `/var/www/nextcloud` |
| Direktori data | `/var/ncdata` |
| Database | `nextcloud_db` |
| Database User | `nc_user` |
| PHP-FPM Listen | `127.0.0.1:9000` |
| Domain lokal | `nextcloud.local` |
| Timezone | `Asia/Jakarta` |
| Background Jobs | Cron |
| Interval Cron | Setiap 5 menit |

## 3. Pemeriksaan Awal Sistem

### 3.1. Memeriksa Versi Ubuntu

```bash
lsb_release -a
```

Periksa arsitektur sistem:

```bash
uname -m
```

Periksa kapasitas penyimpanan:

```bash
df -h
```

Periksa kapasitas memori:

```bash
free -h
```

### 3.2. Memperbarui Sistem

Perbarui daftar paket:

```bash
sudo apt update
```

Periksa paket yang dapat diperbarui:

```bash
apt list --upgradable
```

Lakukan pembaruan paket:

```bash
sudo apt upgrade
```

Instal utilitas pendukung:

```bash
sudo apt install -y \
wget \
curl \
unzip \
tar \
bzip2 \
git \
build-essential \
pkg-config
```

Periksa kemungkinan konfigurasi repositori tambahan yang memengaruhi instalasi PHP:

```bash
grep -RniE 'sury|pcre2|Pin-Priority|Package:' \
/etc/apt/preferences /etc/apt/preferences.d/ 2>/dev/null
```

Pastikan tidak ada konflik paket yang belum diselesaikan.

---

## 4. Instalasi dan Konfigurasi MariaDB

### 4.1. Pemeriksaan MariaDB

```bash
dpkg -l | grep -E 'mariadb-server|mariadb-client'
```

Periksa versi:

```bash
mariadb --version
```

Periksa status layanan:

```bash
sudo systemctl status mariadb
```

Jika belum terpasang:

```bash
sudo apt install -y mariadb-server mariadb-client
```

Aktifkan layanan:

```bash
sudo systemctl enable --now mariadb
```

### 4.2. Membuat Database Nextcloud

Masuk ke MariaDB:

```bash
sudo mariadb
```

Buat database:

```sql
CREATE DATABASE nextcloud_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_general_ci;
```

Buat pengguna database:

```sql
CREATE USER 'nc_user'@'127.0.0.1'
IDENTIFIED BY 'GANTI_DENGAN_PASSWORD_KUAT';
```

Berikan hak akses:

```sql
GRANT ALL PRIVILEGES ON nextcloud_db.*
TO 'nc_user'@'127.0.0.1';

FLUSH PRIVILEGES;
```

Periksa database:

```sql
SHOW DATABASES;
```

Periksa pengguna:

```sql
SELECT User, Host
FROM mysql.user
WHERE User = 'nc_user';
```

Keluar:

```sql
EXIT;
```

### 4.3. Menguji Koneksi Database

```bash
mariadb -h 127.0.0.1 -u nc_user -p nextcloud_db
```

Masukkan password yang telah dibuat.

Jika berhasil masuk, keluar menggunakan:

```sql
EXIT;
```

**Pemeriksaan sebelum melanjutkan:**

- MariaDB aktif.
- Database `nextcloud_db` tersedia.
- Pengguna `nc_user` tersedia.
- Koneksi database berhasil.

> Catatan: Jika database dan pengguna sudah dibuat pada proses sebelumnya, jangan mengulangi pembuatan database.

---

## 5. Instalasi PHP 8.3.38

PHP 8.3.38 dipasang secara manual dari source code ke direktori `/opt/php83` agar tidak mengganggu versi PHP bawaan Ubuntu.

### 5.1. Instalasi Dependensi

```bash
sudo apt install -y \
autoconf \
bison \
re2c \
libxml2-dev \
libsqlite3-dev \
libcurl4-openssl-dev \
libssl-dev \
libonig-dev \
libzip-dev \
libpng-dev \
libjpeg-dev \
libwebp-dev \
libfreetype6-dev \
libicu-dev \
libreadline-dev \
libxslt1-dev \
libbz2-dev \
libffi-dev \
libpq-dev
```

### 5.2. Mengunduh Source Code PHP

```bash
cd /usr/local/src
```

```bash
sudo wget https://www.php.net/distributions/php-8.3.38.tar.xz
```

Ekstrak:

```bash
sudo tar -xf php-8.3.38.tar.xz
```

Masuk ke direktori:

```bash
cd php-8.3.38
```

### 5.3. Konfigurasi Kompilasi

```bash
sudo ./configure \
--prefix=/opt/php83 \
--enable-fpm \
--with-fpm-user=www-data \
--with-fpm-group=www-data \
--with-openssl \
--with-curl \
--with-zlib \
--with-zip \
--with-mysqli \
--with-pdo-mysql \
--enable-mbstring \
--enable-bcmath \
--enable-calendar \
--enable-exif \
--enable-intl \
--enable-opcache \
--with-gd \
--with-jpeg \
--with-webp \
--with-freetype \
--with-readline \
--with-xsl
```

### 5.4. Kompilasi PHP

Periksa jumlah core CPU:

```bash
nproc
```

Jalankan kompilasi:

```bash
sudo make -j"$(nproc)"
```

### 5.5. Pengujian PHP

```bash
sudo make test
```

Hasil pengujian yang diperoleh:

- Total pengujian: 19.929.
- Berhasil: 16.718.
- Dilewati: 3.198.
- Warning: 1.
- Gagal: 0.
- Expected fail: 12.

### 5.6. Instalasi PHP

```bash
sudo make install
```

Periksa versi:

```bash
/opt/php83/bin/php -v
```

Pastikan versi yang muncul adalah PHP 8.3.38.

---

## 6. Konfigurasi PHP dan PHP-FPM

### 6.1. Konfigurasi php.ini

Salin konfigurasi produksi:

```bash
sudo cp php.ini-production /opt/php83/lib/php.ini
```

Buka konfigurasi:

```bash
sudo nano /opt/php83/lib/php.ini
```

Sesuaikan parameter:

```ini
output_buffering = 0
max_execution_time = 360
max_input_time = 360
memory_limit = 512M
post_max_size = 2G
upload_max_filesize = 2G
date.timezone = Asia/Jakarta
```

### 6.2. Konfigurasi PHP-FPM

Periksa file konfigurasi:

```bash
ls -lah /opt/php83/etc/
```

Salin konfigurasi utama jika belum tersedia:

```bash
sudo cp /opt/php83/etc/php-fpm.conf.default \
/opt/php83/etc/php-fpm.conf
```

Pastikan konfigurasi pool menggunakan:

```ini
user = www-data
group = www-data
```

Pastikan PHP-FPM mendengarkan pada:

```ini
listen = 127.0.0.1:9000
```

### 6.3. Membuat Service PHP-FPM

Buat file service:

```bash
sudo nano /etc/systemd/system/php83-fpm.service
```

Sesuaikan konfigurasi service dengan lokasi binary PHP-FPM, konfigurasi utama, dan mekanisme PID yang digunakan.

Aktifkan layanan:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now php83-fpm
```

Periksa status:

```bash
sudo systemctl status php83-fpm
```

### 6.4. Memeriksa Ekstensi PHP

```bash
/opt/php83/bin/php -m
```

Pastikan ekstensi yang diperlukan Nextcloud tersedia, antara lain:

- bcmath
- cURL
- EXIF
- GD
- intl
- mbstring
- mysqli
- mysqlnd
- OpenSSL
- PDO MySQL
- Sodium
- XML
- ZIP
- Fileinfo
- OPcache

---

## 7. Instalasi dan Konfigurasi Apache2

### 7.1. Pemeriksaan Apache

```bash
apache2 -v
```

Jika belum tersedia:

```bash
sudo apt install -y apache2
```

### 7.2. Mengaktifkan Modul Apache

```bash
sudo a2enmod rewrite headers env dir mime proxy proxy_fcgi
```

### 7.3. Konfigurasi VirtualHost

Buat file:

```bash
sudo nano /etc/apache2/sites-available/nextcloud.conf
```

Konfigurasi yang digunakan:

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

### 7.4. Mengaktifkan VirtualHost

```bash
sudo a2ensite nextcloud.conf
```

Periksa konfigurasi:

```bash
sudo apache2ctl configtest
```

Hasil yang diharapkan:

```text
Syntax OK
```

### 7.5. Konfigurasi Domain Lokal

Buka file hosts:

```bash
sudo nano /etc/hosts
```

Tambahkan:

```text
127.0.0.1 nextcloud.local
```

Uji koneksi:

```bash
curl -I http://nextcloud.local
```

### 7.6. Penanganan Konflik VirtualHost Apache

Pada proses pengujian, ditemukan dua VirtualHost yang menggunakan `ServerName nextcloud.local`, yaitu:

- `000-default.conf`, dengan `DocumentRoot /var/www/html`.
- `nextcloud.conf`, dengan `DocumentRoot /var/www/nextcloud`.

Konfigurasi default Apache menyebabkan permintaan browser berpotensi diarahkan ke direktori yang tidak sesuai sehingga muncul pesan `404 Not Found`.

Untuk mengatasi masalah tersebut, dilakukan pemeriksaan:

```bash
sudo apache2ctl -S
```

Kemudian konfigurasi default dinonaktifkan:

```bash
sudo a2dissite 000-default.conf
```

Validasi konfigurasi:

```bash
sudo apache2ctl configtest
```

Muat ulang Apache:

```bash
sudo systemctl reload apache2
```

Periksa kembali VirtualHost:

```bash
sudo apache2ctl -S
```

Pastikan `nextcloud.local` menggunakan konfigurasi:

```text
/etc/apache2/sites-enabled/nextcloud.conf
```

Uji kembali:

```bash
curl -I http://nextcloud.local
```

Respons `302 Found` menuju `/index.php/login` merupakan respons normal karena Nextcloud mengarahkan pengguna yang belum login ke halaman autentikasi.

> Catatan: VirtualHost default dinonaktifkan pada lingkungan pengujian agar konfigurasi Nextcloud menjadi VirtualHost utama. Penerapan pada server lain harus mempertimbangkan VirtualHost dan aplikasi yang sudah berjalan.

---

## 8. Instalasi Nextcloud 31.0.4

### 8.1. Menyiapkan Direktori Aplikasi

```bash
cd /var/www
```

Unduh paket Nextcloud 31.0.4 dari sumber resmi Nextcloud dan ekstrak paket sesuai metode distribusi yang digunakan.

Periksa direktori:

```bash
ls -lah /var/www/nextcloud
```

### 8.2. Mengatur Kepemilikan dan Hak Akses

```bash
sudo chown -R www-data:www-data /var/www/nextcloud
```

Pastikan hak akses direktori dan file mengikuti rekomendasi keamanan Nextcloud.

### 8.3. Menjalankan Instalasi Melalui Browser

Buka:

```text
http://nextcloud.local
```

Isi informasi:

1. Username administrator.
2. Password administrator.
3. Direktori penyimpanan data.
4. Database user: `nc_user`.
5. Database password.
6. Database name: `nextcloud_db`.
7. Database host: `127.0.0.1`.

Selesaikan instalasi melalui browser.

### 8.4. Pemeriksaan Instalasi

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ status
```

Pastikan instalasi berhasil.

---

## 9. Pemindahan Direktori Data Nextcloud

Direktori data dipindahkan dari direktori bawaan aplikasi ke `/var/ncdata`.

### 9.1. Mengaktifkan Maintenance Mode

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ maintenance:mode --on
```

### 9.2. Menghentikan Layanan

```bash
sudo systemctl stop apache2
sudo systemctl stop php83-fpm
```

### 9.3. Membuat Direktori Data Baru

```bash
sudo mkdir -p /var/ncdata
```

### 9.4. Menyalin Data

```bash
sudo cp -a /var/www/nextcloud/data/. /var/ncdata/
```

### 9.5. Mengatur Hak Akses

```bash
sudo chown -R www-data:www-data /var/ncdata
sudo chmod 770 /var/ncdata
```

### 9.6. Mengubah Konfigurasi Nextcloud

Buka:

```bash
sudo nano /var/www/nextcloud/config/config.php
```

Ubah konfigurasi:

```php
'datadirectory' => '/var/ncdata',
```

### 9.7. Menjalankan Kembali Layanan

```bash
sudo systemctl start php83-fpm
sudo systemctl start apache2
```

Nonaktifkan maintenance mode:

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ maintenance:mode --off
```

### 9.8. Verifikasi Direktori Data

```bash
sudo -u www-data /opt/php83/bin/php \
/var/www/nextcloud/occ config:system:get datadirectory
```

Hasil:

```text
/var/ncdata
```

Periksa permission:

```bash
sudo stat -c '%A %U:%G %n' /var/ncdata
```

Hasil:

```text
drwxrwx--- www-data:www-data /var/ncdata
```

Periksa isi direktori:

```bash
sudo ls -lah /var/ncdata/
```

Struktur direktori mencakup:

- `.htaccess`
- `.ncdata`
- `appdata_...`
- Direktori pengguna
- `index.html`
- `nextcloud.log`

Jangan menghapus direktori data lama sebelum seluruh pengujian dinyatakan berhasil.

---

## 10. Pengujian Fungsional Lingkungan Nextcloud

Pengujian dilakukan untuk memastikan aplikasi, layanan pendukung, akses browser, serta penyimpanan file berjalan sesuai konfigurasi.

### 10.1. Pemeriksaan Layanan

Periksa MariaDB:

```bash
sudo systemctl status mariadb --no-pager
```

Periksa PHP-FPM:

```bash
sudo systemctl status php83-fpm --no-pager
```

Periksa Apache:

```bash
sudo systemctl status apache2 --no-pager
```

Periksa ketiganya sekaligus:

```bash
systemctl is-active mariadb php83-fpm apache2
```

Ketiga layanan harus menunjukkan status `active`.

### 10.2. Pemeriksaan Status Nextcloud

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

### 10.3. Pemeriksaan Akses Browser

Buka:

```text
http://nextcloud.local
```

Pastikan halaman login Nextcloud dapat ditampilkan.

Pengujian melalui terminal:

```bash
curl -I http://nextcloud.local
```

Respons pengalihan menuju halaman login menunjukkan bahwa Apache telah melayani permintaan Nextcloud.

### 10.4. Pengujian Login dan Pengelolaan File

Pengujian dilakukan melalui browser:

1. Login menggunakan akun administrator.
2. Buka menu Files.
3. Buat folder bernama `Pengujian Nextcloud`.
4. Siapkan file `pengujian-nextcloud.txt`.
5. Unggah file ke Nextcloud.
6. Unduh kembali file tersebut.
7. Periksa isi file hasil unduhan.

### 10.5. Verifikasi Penyimpanan File

Periksa keberadaan file pada direktori data:

```bash
sudo find /var/ncdata/barisetiawan51/files \
-type f -name "pengujian-nextcloud.txt"
```

Hasil pengujian:

```text
/var/ncdata/barisetiawan51/files/pengujian-nextcloud.txt
```

Hasil tersebut membuktikan bahwa file yang diunggah melalui antarmuka Nextcloud tersimpan pada direktori `/var/ncdata` di sistem operasi Ubuntu lokal.

### 10.6. Pemeriksaan Log

Log Nextcloud:

```bash
sudo tail -n 50 /var/ncdata/nextcloud.log
```

Log Apache:

```bash
sudo tail -n 50 /var/log/apache2/nextcloud-error.log
```

Log PHP-FPM:

```bash
sudo journalctl -u php83-fpm -n 50 --no-pager
```

Pemeriksaan log dilakukan apabila ditemukan kendala ketika mengakses atau menggunakan Nextcloud.

---

## 11. Konfigurasi Background Jobs Menggunakan Cron

Background Jobs digunakan Nextcloud untuk menjalankan pekerjaan pemeliharaan dan pemrosesan secara otomatis di belakang layar.

Pada lingkungan pengujian, metode yang digunakan adalah Cron.

### 11.1. Memilih Mode Cron pada Nextcloud

1. Login ke Nextcloud sebagai administrator.
2. Klik foto profil.
3. Buka Administration settings.
4. Pilih Basic settings.
5. Cari bagian Background jobs.
6. Pilih **Cron**.

### 11.2. Memeriksa Layanan Cron Ubuntu

Periksa lokasi binary Cron:

```bash
which cron
```

Hasil:

```text
/usr/sbin/cron
```

Periksa status layanan:

```bash
sudo systemctl status cron --no-pager
```

Pastikan status:

```text
Active: active (running)
```

### 11.3. Memeriksa Crontab www-data

```bash
sudo crontab -u www-data -l
```

Apabila belum terdapat konfigurasi, sistem dapat menampilkan:

```text
no crontab for www-data
```

Kondisi tersebut berarti belum ada jadwal Cron khusus untuk pengguna `www-data`.

### 11.4. Membuat Jadwal Cron Nextcloud

Buka konfigurasi Cron pengguna `www-data`:

```bash
sudo crontab -u www-data -e
```

Tambahkan baris berikut:

```cron
*/5 * * * * /opt/php83/bin/php -f /var/www/nextcloud/cron.php
```

Penjelasan:

| Komponen | Fungsi |
|---|---|
| `*/5` | Menjalankan setiap 5 menit |
| `*` | Setiap jam |
| `*` | Setiap hari |
| `*` | Setiap bulan |
| `*` | Setiap hari dalam minggu |
| `/opt/php83/bin/php` | Menggunakan PHP 8.3 hasil kompilasi |
| `cron.php` | Script background jobs Nextcloud |

Simpan konfigurasi Cron.

### 11.5. Memeriksa Jadwal Cron

```bash
sudo crontab -u www-data -l
```

Pastikan baris berikut tersedia:

```cron
*/5 * * * * /opt/php83/bin/php -f /var/www/nextcloud/cron.php
```

### 11.6. Pengujian Cron Secara Manual

Jalankan:

```bash
sudo -u www-data /opt/php83/bin/php \
-f /var/www/nextcloud/cron.php
```

Periksa log Nextcloud jika diperlukan:

```bash
sudo tail -n 30 /var/ncdata/nextcloud.log
```

Konfigurasi Cron dinyatakan selesai setelah jadwal tersimpan dan script dapat dijalankan tanpa error.

---

## 12. Rekapitulasi Hasil Lingkungan Pengujian

| Tahapan | Status |
|---|---|
| Instalasi Ubuntu | Selesai |
| Instalasi MariaDB | Selesai |
| Pembuatan database dan pengguna | Selesai |
| Kompilasi PHP 8.3.38 | Selesai |
| Pengujian PHP | Selesai |
| Instalasi PHP-FPM | Selesai |
| Konfigurasi Apache2 | Selesai |
| Konfigurasi VirtualHost | Selesai |
| Penanganan konflik VirtualHost | Selesai |
| Instalasi Nextcloud 31.0.4 | Selesai |
| Pemindahan direktori data | Selesai |
| Pemeriksaan `occ status` | Selesai |
| Pengujian akses browser | Selesai |
| Pengujian login | Selesai |
| Pengujian upload file | Selesai |
| Pengujian download file | Selesai |
| Verifikasi penyimpanan `/var/ncdata` | Selesai |
| Konfigurasi Background Jobs Cron | Selesai |
| Optimasi layanan | Belum dilakukan |
| Backup | Belum dilakukan |
| Upgrade Nextcloud | Belum dilakukan |

---

# BAGIAN II — LINGKUNGAN PENERAPAN SERVER LANTAI 2

## 13. Tujuan Penerapan

Tahapan ini disusun sebagai panduan untuk melakukan pemeriksaan, persiapan, dan pembaruan Nextcloud pada server operasional di lantai 2.

Server tersebut menjalankan Nextcloud secara langsung pada sistem operasi Linux Ubuntu tanpa menggunakan Docker.

Seluruh proses harus disesuaikan dengan konfigurasi aktual server. Jangan mengasumsikan versi PHP, database, direktori aplikasi, maupun direktori data sama dengan lingkungan pengujian.

## 14. Pemeriksaan Awal Server

### 14.1. Pemeriksaan Sistem Operasi

```bash
lsb_release -a
```

```bash
uname -a
```

```bash
df -h
```

```bash
free -h
```

Catat versi Ubuntu, arsitektur, kapasitas disk, dan memori.

### 14.2. Pemeriksaan Apache

```bash
apache2 -v
```

```bash
sudo systemctl status apache2
```

Periksa konfigurasi VirtualHost:

```bash
ls -lah /etc/apache2/sites-enabled/
```

### 14.3. Pemeriksaan PHP

```bash
php -v
```

```bash
which php
```

```bash
php -m
```

Periksa layanan PHP-FPM:

```bash
systemctl list-units --type=service | grep -i php
```

### 14.4. Pemeriksaan MariaDB

```bash
mariadb --version
```

```bash
sudo systemctl status mariadb
```

```bash
sudo mariadb -e "SHOW DATABASES;"
```

Jangan melakukan perubahan database sebelum mengetahui database yang digunakan Nextcloud.

### 14.5. Pemeriksaan Instalasi Nextcloud

Cari lokasi file `occ`:

```bash
sudo find /var/www -maxdepth 3 -name occ -type f
```

Setelah lokasi ditemukan, jalankan menggunakan binary PHP yang sesuai:

```bash
sudo -u www-data php /var/www/nextcloud/occ status
```

Periksa direktori data:

```bash
sudo -u www-data php \
/var/www/nextcloud/occ config:system:get datadirectory
```

Catat hasil pemeriksaan.

### 14.6. Pemeriksaan Aplikasi Tambahan

```bash
sudo -u www-data php \
/var/www/nextcloud/occ app:list
```

Catat aplikasi aktif dan aplikasi yang dinonaktifkan.

Aplikasi tambahan perlu diperiksa kompatibilitasnya sebelum upgrade.

---

## 15. Pemeriksaan Kompatibilitas Upgrade

Sebelum melakukan upgrade, lakukan pemeriksaan:

1. Versi Nextcloud saat ini.
2. Versi Nextcloud tujuan.
3. Versi PHP yang digunakan.
4. Versi Apache.
5. Versi MariaDB.
6. Ekstensi PHP.
7. Aplikasi tambahan.
8. Kapasitas penyimpanan.
9. Konfigurasi khusus Nextcloud.
10. Persyaratan sistem pada versi tujuan.

Periksa dokumentasi resmi:

- [Nextcloud System Requirements](https://docs.nextcloud.com/server/latest/admin_manual/installation/system_requirements.html)
- [Nextcloud Upgrade Documentation](https://docs.nextcloud.com/server/latest/admin_manual/maintenance/upgrade.html)

Pastikan jalur upgrade didukung. Upgrade mayor harus dilakukan secara bertahap sesuai ketentuan Nextcloud, bukan langsung melompati versi mayor.

---

## 16. Persiapan Backup Sebelum Upgrade

Backup merupakan tahapan wajib sebelum melakukan perubahan pada server operasional.

Komponen yang harus dicadangkan:

1. Database.
2. Direktori aplikasi.
3. Direktori konfigurasi.
4. Direktori data pengguna.

### 16.1. Menentukan Lokasi Backup

```bash
sudo mkdir -p /backup/nextcloud
```

Pastikan lokasi backup memiliki kapasitas cukup dan tidak mengganggu penyimpanan data Nextcloud.

### 16.2. Mengaktifkan Maintenance Mode

```bash
sudo -u www-data php \
/var/www/nextcloud/occ maintenance:mode --on
```

### 16.3. Backup Database

Sesuaikan nama database dengan hasil pemeriksaan aktual.

```bash
sudo mariadb-dump \
--single-transaction \
-u root nextcloud_db \
> /backup/nextcloud/database.sql
```

Periksa file:

```bash
sudo ls -lh /backup/nextcloud/database.sql
```

### 16.4. Backup Konfigurasi

```bash
sudo cp -a \
/var/www/nextcloud/config \
/backup/nextcloud/config
```

### 16.5. Backup Direktori Aplikasi

```bash
sudo cp -a \
/var/www/nextcloud \
/backup/nextcloud/nextcloud-app
```

### 16.6. Backup Direktori Data

Gunakan lokasi direktori data yang telah ditemukan pada tahap pemeriksaan.

Contoh jika direktori data adalah `/var/ncdata`:

```bash
sudo cp -a \
/var/ncdata \
/backup/nextcloud/data
```

### 16.7. Verifikasi Backup

```bash
sudo du -sh /backup/nextcloud/*
```

Pastikan seluruh komponen tersedia dan ukuran file sesuai.

Simpan salinan backup di lokasi terpisah jika memungkinkan.

> Penting: Maintenance mode perlu tetap aktif selama proses backup konsisten dan perubahan upgrade berlangsung. Jika upgrade dibatalkan, pastikan layanan dipulihkan sesuai prosedur.

---

## 17. Proses Upgrade Nextcloud

### 17.1. Persiapan Paket Upgrade

1. Tentukan versi tujuan berdasarkan kompatibilitas.
2. Unduh paket dari situs resmi Nextcloud.
3. Verifikasi paket yang diunduh.
4. Ekstrak paket pada direktori sementara.
5. Pastikan file paket dapat dibaca dan tidak rusak.
6. Pastikan backup sudah tersedia.

### 17.2. Persiapan Direktori Aplikasi

1. Aktifkan maintenance mode jika belum aktif.
2. Pastikan proses penulisan data berhenti.
3. Siapkan direktori aplikasi baru.
4. Pertahankan direktori konfigurasi.
5. Pertahankan direktori data pengguna.
6. Jangan menghapus backup lama.
7. Lakukan penggantian file aplikasi berdasarkan metode upgrade resmi yang dipilih.

### 17.3. Menjalankan Upgrade

Jalankan menggunakan binary PHP yang sesuai dengan server:

```bash
sudo -u www-data php \
/var/www/nextcloud/occ upgrade
```

Tunggu proses sampai selesai dan periksa pesan kesalahan.

### 17.4. Memeriksa Status Upgrade

```bash
sudo -u www-data php \
/var/www/nextcloud/occ status
```

Pastikan:

- Nextcloud terinstal.
- Versi sesuai dengan versi tujuan.
- Maintenance mode dapat dinonaktifkan setelah upgrade berhasil.
- `needsDbUpgrade` bernilai `false`.

Jika proses gagal, jangan melanjutkan perubahan lainnya. Periksa log dan tentukan tindakan pemulihan berdasarkan backup.

### 17.5. Menonaktifkan Maintenance Mode

Jika upgrade berhasil:

```bash
sudo -u www-data php \
/var/www/nextcloud/occ maintenance:mode --off
```

---

## 18. Verifikasi Setelah Upgrade

### 18.1. Pemeriksaan Layanan

```bash
sudo systemctl status apache2
```

```bash
sudo systemctl status mariadb
```

```bash
systemctl list-units --type=service | grep -i php
```

### 18.2. Pemeriksaan Nextcloud

```bash
sudo -u www-data php \
/var/www/nextcloud/occ status
```

### 18.3. Pemeriksaan Log Nextcloud

Sesuaikan lokasi log berdasarkan konfigurasi direktori data aktual.

Contoh:

```bash
sudo tail -n 100 /var/ncdata/nextcloud.log
```

### 18.4. Pemeriksaan Log Apache

```bash
sudo tail -n 100 /var/log/apache2/error.log
```

### 18.5. Pengujian Melalui Browser

Lakukan pengujian:

1. Buka halaman Nextcloud.
2. Pastikan halaman login tampil.
3. Login menggunakan akun yang sudah terdaftar.
4. Pastikan dashboard dapat dibuka.
5. Periksa file yang sebelumnya sudah tersimpan.
6. Lakukan upload file baru.
7. Lakukan download file.
8. Periksa aplikasi tambahan.
9. Periksa notifikasi dan pesan kesalahan.
10. Pastikan pengguna dapat menggunakan layanan seperti sebelumnya.

### 18.6. Dokumentasi Hasil Upgrade

| Informasi | Keterangan |
|---|---|
| Versi sebelum upgrade | Diisi saat pemeriksaan |
| Versi sesudah upgrade | Diisi setelah proses |
| Versi PHP | Diisi berdasarkan server |
| Versi database | Diisi berdasarkan server |
| Tanggal upgrade | Diisi sesuai pelaksanaan |
| Status backup | Berhasil/Gagal |
| Status upgrade | Berhasil/Gagal |
| Pengujian login | Berhasil/Gagal |
| Pengujian upload/download | Berhasil/Gagal |
| Kendala | Dicatat jika ada |

---

## 19. Prosedur Pemulihan Jika Upgrade Gagal

Jika upgrade mengalami kegagalan, jangan menghapus file backup atau melanjutkan proses secara acak.

Lakukan tahapan berikut:

1. Aktifkan maintenance mode jika memungkinkan.
2. Hentikan proses perubahan yang sedang berjalan.
3. Periksa log Nextcloud dan Apache.
4. Identifikasi penyebab kegagalan.
5. Tentukan apakah diperlukan pemulihan dari backup.
6. Pulihkan direktori aplikasi dan konfigurasi sesuai kondisi backup.
7. Pulihkan database menggunakan backup yang dibuat sebelum upgrade.
8. Pulihkan direktori data jika diperlukan dan sesuai titik backup.
9. Pastikan kepemilikan dan permission kembali sesuai.
10. Jalankan layanan yang diperlukan.
11. Periksa status Nextcloud.
12. Lakukan pengujian login dan akses file.

Contoh pemulihan database:

```bash
sudo mariadb nextcloud_db \
< /backup/nextcloud/database.sql
```

> Peringatan: Pemulihan database dan file harus dilakukan sebagai satu kesatuan yang konsisten. Jangan mengembalikan database lama sementara direktori data sudah berisi perubahan baru tanpa memahami dampaknya.

---

# BAGIAN III — CHECKLIST PEKERJAAN

## 20. Checklist Lingkungan Pengujian

### Persiapan

- [x] Pemeriksaan versi Ubuntu.
- [x] Pemeriksaan kapasitas sistem.
- [x] Pembaruan paket.
- [x] Pemeriksaan repositori.

### Database

- [x] Instalasi MariaDB.
- [x] Pembuatan database.
- [x] Pembuatan pengguna database.
- [x] Pengujian koneksi database.

### PHP

- [x] Instalasi dependensi kompilasi.
- [x] Pengunduhan PHP 8.3.38.
- [x] Ekstraksi source code.
- [x] Konfigurasi kompilasi.
- [x] Kompilasi PHP.
- [x] Pengujian PHP.
- [x] Instalasi PHP.
- [x] Konfigurasi PHP-FPM.
- [x] Pemeriksaan ekstensi PHP.

### Apache

- [x] Instalasi Apache.
- [x] Aktivasi modul.
- [x] Konfigurasi VirtualHost.
- [x] Pengujian konfigurasi.
- [x] Konfigurasi domain lokal.
- [x] Penanganan konflik VirtualHost.
- [x] Pengujian akses Nextcloud.

### Nextcloud

- [x] Instalasi Nextcloud 31.0.4.
- [x] Konfigurasi database.
- [x] Konfigurasi administrator.
- [x] Pemindahan direktori data.
- [x] Pemeriksaan direktori data.
- [x] Pemeriksaan status Nextcloud.
- [x] Pengujian login melalui browser.
- [x] Pengujian upload file.
- [x] Pengujian download file.
- [x] Verifikasi penyimpanan file pada `/var/ncdata`.
- [x] Konfigurasi Background Jobs Cron.
- [ ] Optimasi layanan.
- [ ] Backup.
- [ ] Upgrade.
- [ ] Pengujian setelah upgrade.

## 21. Checklist Server Nextcloud Lantai 2

### Pemeriksaan Awal

- [ ] Pemeriksaan Ubuntu.
- [ ] Pemeriksaan kapasitas penyimpanan.
- [ ] Pemeriksaan kapasitas memori.
- [ ] Pemeriksaan Apache.
- [ ] Pemeriksaan PHP.
- [ ] Pemeriksaan PHP-FPM.
- [ ] Pemeriksaan MariaDB.
- [ ] Pemeriksaan versi Nextcloud.
- [ ] Pemeriksaan direktori aplikasi.
- [ ] Pemeriksaan direktori data.
- [ ] Pemeriksaan aplikasi tambahan.

### Persiapan Upgrade

- [ ] Pemeriksaan kompatibilitas.
- [ ] Penentuan versi tujuan.
- [ ] Penentuan jalur upgrade.
- [ ] Pemeriksaan ruang penyimpanan.
- [ ] Persiapan lokasi backup.
- [ ] Backup database.
- [ ] Backup konfigurasi.
- [ ] Backup aplikasi.
- [ ] Backup data pengguna.
- [ ] Verifikasi backup.

### Pelaksanaan dan Verifikasi

- [ ] Aktivasi maintenance mode.
- [ ] Persiapan paket upgrade.
- [ ] Penggantian file aplikasi.
- [ ] Pelaksanaan upgrade database.
- [ ] Pemeriksaan status upgrade.
- [ ] Penonaktifan maintenance mode.
- [ ] Pemeriksaan layanan.
- [ ] Pemeriksaan log.
- [ ] Pengujian login.
- [ ] Pengujian upload/download.
- [ ] Pengujian aplikasi tambahan.
- [ ] Dokumentasi hasil upgrade.

---

## 22. Referensi

1. [Nextcloud Administration Manual](https://docs.nextcloud.com/server/latest/admin_manual/)
2. [Nextcloud System Requirements](https://docs.nextcloud.com/server/latest/admin_manual/installation/system_requirements.html)
3. [Nextcloud Upgrade Documentation](https://docs.nextcloud.com/server/latest/admin_manual/maintenance/upgrade.html)
4. [PHP Manual](https://www.php.net/manual/en/)
5. [MariaDB Documentation](https://mariadb.com/kb/en/)
6. [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)

---

## 23. Catatan Penting

1. Lingkungan pengujian dan server operasional harus diperiksa secara terpisah.
2. Jangan melakukan upgrade tanpa backup database, konfigurasi, aplikasi, dan data pengguna.
3. Gunakan versi PHP yang kompatibel dengan versi Nextcloud yang akan digunakan.
4. Upgrade Nextcloud harus mengikuti jalur versi yang didukung.
5. Jangan menghapus data lama sebelum hasil upgrade dan pengujian dinyatakan berhasil.
6. Seluruh perintah harus disesuaikan dengan lokasi instalasi dan konfigurasi aktual server.
7. Penerapan pada server lantai 2 harus dilakukan setelah prosedur pengujian selesai divalidasi dan jadwal pemeliharaan disepakati.
8. Hasil pengujian pada komputer lokal tidak otomatis menjamin konfigurasi yang sama dapat diterapkan pada server operasional.
9. Konfigurasi Cron pada server operasional harus menggunakan binary PHP dan lokasi `cron.php` yang sesuai dengan instalasi server tersebut.

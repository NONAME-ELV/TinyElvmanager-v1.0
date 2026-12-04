<div align="center">
  <img src="https://unexsisted-market.vercel.app/TinyElvmanager.png" alt="TinyElvmanager Logo" width="300">
  <br><br>

  <p align="center">
    <img src="https://readme-typing-svg.demolab.com?font=Consolas&weight=900&size=32&duration=3000&pause=1000&color=FF00FF&center=true&vCenter=true&width=700&height=80&lines=TinyElvmanager+v1.0;E.L.V+Edition+-+Web+Shell;Justru+Yang+Bener+Jago+Gak+Berisik" alt="Typing SVG">
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/VERSION-1.0-ff00ff?style=for-the-badge&labelColor=050510">
    <img src="https://img.shields.io/badge/PHP-7.4%20--%208.1-00ffff?style=for-the-badge&labelColor=050510">
    <img src="https://img.shields.io/badge/LICENSE-MIT-ff00ff?style=for-the-badge&labelColor=050510">
    <img src="https://img.shields.io/badge/MODE-UNRESTRICTED-00ffff?style=for-the-badge&labelColor=050510">
  </p>

  <br>
</div>

# ⚡ TinyElvmanager v.1.0 (E.L.V Edition)

**Firmware:** E.L.V Profesional Edition  
**Developer:** HxN  
**Mode:** Unrestricted / Black Hat Tactical File System  
**Base:** Tiny File Manager V2.6  

TinyElvmanager adalah fork kustom dari Tiny File Manager yang telah dirombak total menjadi sebuah **Web Shell** dan **File Manager** bergaya Cyberpunk/Sci-Fi. Dilengkapi dengan antarmuka HUD Taktis, sistem keamanan terenkripsi, dan optimasi server untuk performa maksimal.

---

<details>
<summary><b>📑 Klik untuk Buka Daftar Isi</b></summary>
<br>

- [Komunitas & Kontak](#-komunitas--kontak)
- [Kredensial Default](#-kredensial-default)
- [Fitur Unggulan](#-fitur-unggulan)
- [Persyaratan Sistem](#-persyaratan-sistem-requirements)
- [Struktur Direktori](#-struktur-direktori)
- [Panduan Instalasi](#-panduan-instalasi)
- [Web Terminal](#-web-terminal)
- [External Config Override](#-external-config-override)
- [Troubleshooting](#-troubleshooting)
- [Catatan Keamanan](#-catatan-keamanan)
- [Changelog](#-changelog)
- [Kredit](#-kredit-credits)
- [Lisensi](#-lisensi)
- [Disclaimer](#-disclaimer)

</details>

---

## 👤 Komunitas & Kontak

Gabung dan diskusikan seputar Web Shell, File Manager, dan eksploitasi server:

- **Developer:** [@HxNoname](https://t.me/HxNoname)
- **Channel Telegram:** [@NonameOfficial999](https://t.me/NonameOfficial999)

---

## 🔐 Kredensial Default

Akses sistem file manager menggunakan kredensial bawaan berikut:

**1. Admin (Full Access)**
- **Username:** `admin`
- **Password:** `admin@123`
- **Akses:** Read/Write/Execute

**2. User (Read-Only)**
- **Username:** `user`
- **Password:** `12345`
- **Akses:** Read-Only

> ⚠️ **PENTING:** Segera ubah password default setelah login pertama kali!  
> 🔗 Ubah Password Hash di Sini: [https://tinyfilemanager.github.io/docs/pwd.html](https://tinyfilemanager.github.io/docs/pwd.html)

### Cara Mengganti Password

1. Buka link di atas.
2. Masukkan password baru lu.
3. Klik **Generate**. Salin hasil hash (teks acak yang diawali `$2y$10$...`).
4. Buka file `tinyelvmanager.php` menggunakan editor.
5. Cari baris `$auth_users` (sekitar baris 26).
6. Ganti hash password lama dengan yang baru. Contoh formatnya:

   ```php
   $auth_users = array(
       'admin' => 'HASH_BARU_LU_DISINI',
       'user'  => '$2y$10$Fg6Dz8oH9fPoZ2jJan5tZuv6Z4Kp7avtQ9bDfrdRntXtPeiMAZyGO'
   );
```

7. Simpan file. Refresh halaman login dan gunakan password baru.

---

🚀 Fitur Unggulan

# Fitur Deskripsi
1 Tactical HUD Login Interface Tampilan login futuristik dengan efek glow neon Cyan-Magenta.
2 Built-in Web Terminal Eksekusi perintah shell (Linux) langsung dari browser tanpa perlu akses SSH terpisah.
3 Deep Dark Theme UI File Manager dirombak total menggunakan tema gelap dengan grid latar belakang 3D ala Cyberpunk.
4 Chunked Upload Upload file besar (hingga 5GB) dengan chunking otomatis dan resume support.
5 Multi-format Archive Dukungan zip/tar untuk pack dan unpack langsung dari UI.
6 Ace.js + Highlight.js Editor Editor kode dengan syntax highlighting dan mode plain text.
7 IP Whitelist / Blacklist Kontrol akses berbasis IP (opsional, default OFF).
8 External Config Override Override konfigurasi tanpa edit file utama via config.php.

---

🛠️ Persyaratan Sistem (Requirements)

· Web Server: Apache / Nginx / LiteSpeed
· PHP Version: PHP 7.4 – 8.1 (Sangat direkomendasikan PHP 8.1 ke atas)
· Ekstensi PHP: mbstring, iconv, zip, fileinfo
· OS Server: Linux (Sangat direkomendasikan untuk fitur Terminal)

---

📂 Struktur Direktori

Struktur file utama yang dibutuhkan untuk menjalankan sistem ini:

```text
📦 TinyElvmanager
 ┣ 📜 tinyelvmanager.php   # File utama Web Shell & File Manager
 ┣ 📜 README.md            # Dokumentasi (file ini)
 ┣ 📜 LICENSE              # Lisensi MIT
 ┣ 📜 config-sample.txt    # Contoh config override (referensi)
 ┣ 📜 config.php           # Override config (opsional, copy dari sample)
```

---

⚙️ Panduan Instalasi

1. Upload File: Unggah file tinyelvmanager.php ke direktori server (misal: public_html).
2. Akses: Buka domain/IP server di browser. Halaman login taktis akan muncul.
3. Login: Gunakan kredensial default yang tertera di atas.
4. Ganti Password: Ikuti panduan di section Kredensial Default.

---

🖥️ Web Terminal

Fitur terminal terintegrasi di tinyelvmanager.php. Cara pakai:

1. Login sebagai admin.
2. Navigasi ke direktori yang diinginkan.
3. Buka terminal dari UI (tombol shell).
4. Ketik perintah Linux, contoh: ls -la, whoami, uname -a.

Cara kerja (internal):

```php
if (isset($_POST['type']) && $_POST['type'] === 'terminal' && isset($_POST['token'], $_POST['cmd'])) {
    if (!hash_equals($_SESSION['token'], $_POST['token'])) { http_response_code(401); die("Invalid Token."); }
    $cmd = trim($_POST['cmd']);
    $cwd = FM_ROOT_PATH;
    if (defined('FM_PATH') && FM_PATH !== '') $cwd .= '/' . FM_PATH;
    $full = 'cd ' . escapeshellarg($cwd) . ' 2>/dev/null; ' . $cmd . ' 2>&1';
    $out = @shell_exec($full);
    echo ($out === null || $out === '') ? "(ok)" : $out;
    exit();
}
```

· Token CSRF diverifikasi via hash_equals (cegah unauthorized).
· escapeshellarg pada $cwd (cegah injection lewat path).
· 2>&1 (stderr ikut ke output).
· Output null atau kosong (tampil (ok)).

⚠️ Peringatan: shell_exec harus aktif. Kalau di-disable hosting (disable_functions), terminal nggak jalan.

---

🔧 External Config Override

TinyElvmanager mendukung override konfigurasi tanpa menyentuh file utama. Mekanisme ini memanfaatkan config.php di direktori yang sama.

Cara Kerja

Di tinyelvmanager.php (sekitar baris 150):

```php
$config_file = __DIR__ . '/config.php';
if (is_readable($config_file)) {
    @include($config_file);
}
```

Alur:

1. Semua variabel default di-set di awal file ($use_auth, $auth_users, dll).
2. Setelah blok default, dicek apakah config.php ada dan readable.
3. Kalau ada, variabel yang di-set di config.php menimpa default.
4. Variabel yang nggak di-set di config.php tetap pakai default.

Urutan prioritas: Default tinyelvmanager.php -> Override config.php.

Catatan penting:

· config.php harus di direktori yang sama dengan tinyelvmanager.php.
· Pakai @include (kalau file rusak, error di-suppress, default tetap jalan).
· Jangan taruh config.php di direktori yang bisa diakses publik tanpa proteksi. Pindah ke luar document root dan sesuaikan $config_file.

Contoh config.php Minimal

```php
<?php
// config.php — override minimal

$auth_users = array(
    'admin' => 'HASH_BARU_LO_DISINI',
    'user'  => '$2y$10$Fg6Dz8oH9fPoZ2jJan5tZuv6Z4Kp7avtQ9bDfrdRntXtPeiMAZyGO'
);

$ip_ruleset = 'AND';
$ip_whitelist = array(
    '127.0.0.1',
    '::1',
    '203.0.113.42'
);

$upload_chunk_size_bytes = 1000000; // 1MB
$report_errors = false;
$theme = 'dark';
```

---

🧪 Troubleshooting

Masalah Penyebab Solusi
Login gagal terus Hash password salah / password_hash nggak support Pastikan PHP ≥ 7.4. Generate hash baru via link.
Terminal kosong / (ok) terus shell_exec di-disable Cek disable_functions, minta hosting aktifkan, atau pakai alternatif proc_open.
Upload gagal 413 Nginx limit Turunkan upload_chunk_size_bytes ke 1MB di config.
Session logout sendiri Cache halaman session_cache_limiter('nocache') udah ada; clear browser cache.
File manager blank Root path salah Cek $root_path = $_SERVER['DOCUMENT_ROOT'].
Archive gagal ZipArchive / PharData nggak ada Install ekstensi zip, atau gunakan PHP dengan phar aktif.
Token invalid Session expired / CSRF mismatch Refresh halaman, login ulang.
Config override nggak jalan config.php nggak readable / salah path Pastikan config.php di direktori sama, permission readable.

---

🔒 Catatan Keamanan

· Ganti kredensial default sebelum deploy ke publik.
· Aktifkan HTTPS (token CSRF dan session rawan sniffing di HTTP).
· Batasi akses via IP whitelist ($ip_ruleset = 'AND').
· Jangan expose file manager di direktori publik tanpa proteksi tambahan.
· Backup file penting sebelum pakai fitur delete/move massal.
· Log akses (pertimbangkan tambah logging sendiri untuk audit).
· Proteksi config.php via .htaccess:
  ```apache
  <Files "config.php">
      Require all denied
  </Files>
  ```

---

📝 Changelog

v1.0 (E.L.V Edition) — Rilis Perdana

· Fork dari Tiny File Manager V2.6.
· UI/UX total: Tactical HUD Login, Deep Dark Theme, grid Cyberpunk.
· Built-in Web Terminal dengan CSRF protection.
· Chunked upload 5GB.
· Multi-format archive (zip/tar).
· Ace.js + Highlight.js editor.
· IP whitelist/blacklist.
· External config override via config.php.

Roadmap (v1.1+)

☐ Multi-user role granular.
☐ Integrasi database untuk audit log.
☐ Dark/Light theme toggle di UI.
☐ API endpoint untuk integrasi eksternal.

---

🏆 Kredit (Credits)

· Base Engine: Tiny File Manager oleh CCP Programmers.
· UI/UX & E.L.V Core: HxN.
· Font: Share Tech Mono & Orbitron.

---

📄 Lisensi

Didistribusikan di bawah Lisensi MIT. Lihat file LICENSE untuk informasi lebih lanjut. Base project mengikuti lisensi asli dari pembuat Tiny File Manager.

---

⚠️ Disclaimer

Tools ini dibuat murni untuk tujuan edukasi, pengujian penetrasi (Red Teaming), dan manajemen server pribadi.

Pengembang (HxN) tidak bertanggung jawab atas penyalahgunaan tools ini untuk aktivitas ilegal atau merugikan pihak lain. Gunakan dengan bijak dan tanggung jawab masing-masing.

<br>
<div align="center">
  <b>E.L.V ULTIMATE v.1.0 // BUILD WITH ❤️ BY HxN</b><br>
  <i>Love Peace</i>
</div>
```
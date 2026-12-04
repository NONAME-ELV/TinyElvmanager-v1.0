<div align="center">
  <img src="https://unexsisted-market.vercel.app/TinyElvmanager.png" alt="TinyElvmanager Logo" width="300">
  <br><br>
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 60" width="100%" style="max-width: 800px; background-color: #050510; border-top: 2px solid #ff00ff; border-bottom: 2px solid #ff00ff; overflow: hidden;">
    <defs>
      <linearGradient id="grad1" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" style="stop-color:#00ffff;stop-opacity:1" />
        <stop offset="50%" style="stop-color:#ff00ff;stop-opacity:1" />
        <stop offset="100%" style="stop-color:#00ffff;stop-opacity:1" />
      </linearGradient>
    </defs>
    <text x="100%" y="50%" dominant-baseline="middle" font-family="'Courier New', monospace" font-size="24" font-weight="bold" fill="url(#grad1)">
      TinyElvmanager v.1.0 ★ TinyElvmanager v.1.0 ★ TinyElvmanager v.1.0 ★ TinyElvmanager v.1.0
      <animate attributeName="x" from="100%" to="-100%" dur="10s" repeatCount="indefinite" />
    </text>
  </svg>
</div>

<br>

# ⚡ TinyElvmanager v.1.0 (E.L.V Edition)

Firmware: E.L.V Profesional Edition
Developer: HxN
Mode: Unrestricted / Black Hat Tactical File System
Base: Tiny File Manager V2.6

TinyElvmanager adalah fork kustom dari Tiny File Manager yang telah dirombak total menjadi sebuah Web Shell dan File Manager bergaya Cyberpunk/Sci-Fi. Dilengkapi dengan antarmuka HUD Taktis, sistem keamanan terenkripsi, built-in Web Terminal, dan optimasi server (OVH) untuk performa maksimal.

---

## 🗣️ Komunitas & Kontak
Gabung dan diskusikan seputar CVE, Exploit, dan Web Shell bersama komunitas:

- 👤 Developer: @HxNoname (https://t.me/HxNoname)
- 📢 Channel Telegram: @NonameOfficial999 (https://t.me/NonameOfficial999)
- 💬 Grup Sharing CVE: @allaboutcve (https://t.me/allaboutcve)

---

## 🔐 Kredensial Default
Akses sistem file manager menggunakan kredensial bawaan berikut:

| Role | Username | Password | Akses |
| :--- | :--- | :--- | :--- |
| Admin | admin | admin@123 | Full Access (Read/Write/Execute) |
| User | user | 12345 | Read-Only |

⚠️ PENTING: Segera ubah password default setelah login pertama kali!
🔗 Ubah Password Hash di Sini: https://tinyfilemanager.github.io/docs/pwd.html

Cara Mengganti Password:
1. Buka link di atas.
2. Masukkan password baru lu.
3. Klik Generate. Salin hasil hash (teks acak yang diawali $2y$10$...).
4. Buka file tinyelvmanager.php menggunakan editor.
5. Cari baris $auth_users (sekitar baris 26).
6. Ganti hash password lama dengan yang baru. Contoh formatnya: $auth_users = array( 'admin' => 'HASH_BARU_LU_DISINI', 'user' => '$2y$10$Fg6Dz8oH9fPoZ2jJan5tZuv6Z4Kp7avtQ9bDfrdRntXtPeiMAZyGO' );
7. Simpan file. Refresh halaman login dan gunakan password baru.

---

## 🚀 Fitur Unggulan
1. Tactical HUD Login Interface: Tampilan login futuristik dengan efek glow neon Cyan-Magenta.
2. Built-in Web Terminal (Real-time Shell): Eksekusi perintah shell (Linux) langsung dari browser tanpa perlu akses SSH terpisah.
3. Deep Dark Theme: UI File Manager dirombak total menggunakan tema gelap (Dark Mode) dengan grid latar belakang 3D ala Cyberpunk.
4. Bypass & Optimasi Server (OVH): Dilengkapi konfigurasi .ovhconfig untuk mematikan firewall WAF, menaikkan limit memory, execution time, dan upload size hingga 1GB.
5. CVE Intelligence Hunter (Khusus ELV AI): Sistem bot Telegram terintegrasi untuk melacak Common Vulnerabilities and Exposures (CVE) terbaru dari NVD, Shodan, dan GitHub secara real-time.
6. Smart Message Splitter: Fitur pada bot Telegram yang otomatis memotong pesan panjang (termasuk blok kode PoC) tanpa merusak format Markdown-nya.

---

## 🛠️ Persyaratan Sistem (Requirements)
- Web Server: Apache / Nginx / LiteSpeed
- PHP Version: PHP 7.4 - 8.1 (Sangat direkomendasikan PHP 8.1 ke atas)
- Ekstensi PHP: mbstring, iconv, zip, fileinfo
- OS Server: Linux (Sangat direkomendasikan untuk fitur Terminal)

---

## 📂 Struktur Direktori
Struktur file utama yang dibutuhkan untuk menjalankan sistem ini:

📦 TinyElvmanager
 ┣ 📜 tinyelvmanager.php   # File utama Web Shell & File Manager
 ┣ 📜 README.md            # Dokumentasi (file ini)
 ┗ 📜 .ovhconfig           # Konfigurasi optimasi server (Opsional)

---

## ⚙️ Panduan Instalasi
1. Upload File: Unggah file tinyelvmanager.php ke direktori server (misal: public_html).
2. Konfigurasi .ovhconfig: Jika menggunakan server OVH, buat file .ovhconfig di root direktori dan salin konfigurasi berikut:
   ; --- KONFIGURASI OVH BYPASS & OPTIMASI SHELL ---
   app.engine=php
   app.engine.version=8.1
   http.firewall=none
   environment=production
   container.image=stable
   ; --- TAMBAHAN BIAR PHP LEBIH BEBAS ---
   php.memory_limit=1024M
   php.max_execution_time=600
   php.upload_max_filesize=1024M
   php.post_max_size=1024M
   php.max_input_vars=5000
   http.real_ip=on
3. Akses: Buka domain/IP server di browser. Halaman login taktis akan muncul.
4. Login: Gunakan kredensial default yang tertera di atas.

---

## 🏆 Kredit (Credits)
- Base Engine: Tiny File Manager oleh CCP Programmers.
- UI/UX & E.L.V Core: HxN.
- Font: Share Tech Mono & Orbitron.

---

## 📄 Lisensi
Didistribusikan di bawah Lisensi MIT. Lihat file LICENSE untuk informasi lebih lanjut. Base project mengikuti lisensi asli dari pembuat Tiny File Manager.

---

## ⚠️ Disclaimer
Tools ini dibuat murni untuk tujuan edukasi, pengujian penetrasi (Red Teaming), dan manajemen server pribadi. 
Pengembang (HxN) tidak bertanggung jawab atas penyalahgunaan tools ini untuk aktivitas ilegal atau merugikan pihak lain. Gunakan dengan bijak dan tanggung jawab masing-masing.

<br>
<div align="center">
  <b>E.L.V ULTIMATE v.1.0 // BUILD WITH ❤️ BY HxN</b><br>
  <i>Love Peace</i>
</div>

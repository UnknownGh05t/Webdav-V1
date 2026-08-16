# 🛡️ WebDAV Exploitation Tool (PoC Uploader) 🚀

`WebDAV-Tool` adalah alat *Proof of Concept* (PoC) berbasis Command Line Interface (CLI) yang dirancang untuk menguji kerentanan konfigurasi pada server web Distributed Authoring and Versioning (WebDAV). 

Alat ini memungkinkan praktisi keamanan siber (*penetration tester*) untuk memeriksa apakah suatu server mengizinkan metode HTTP `PUT` tanpa autentikasi, yang dapat dimanfaatkan untuk mengunggah file uji coba (*deface page*) secara massal maupun tunggal.

---

## 🎨 Tampilan Alat
```text
__        __   _     ____    _    __     __
\ \      / /__| |__ |  _ \  / \   \ \   / /
 \ \ /\ / / _ \ '_ \| | | |/ _ \   \ \ / / 
  \ V  V /  __/ |_) | |_| / ___ \   \ V /  
   \_/\_/ \___|_.__/|____/_/   \_\   \_/   
==================================================
Author : UnknownGh05t
Team   : LulzGhost Team
==================================================
```

---

## 💎 Fitur Utama
* **Dual Mode Execution**: Mendukung pengujian satu target (*Single Mode*) atau ratusan target sekaligus (*Mass Mode*).
* **Auto-Protocol Detection**: Otomatis menambahkan prefix `http://` atau `https://` jika pengguna lupa menuliskannya.
* **Smart Network Handling**: Dilengkapi fungsi batasan waktu (*timeout* 5 detik) untuk menghindari kemacetan script akibat server target mati (*RTO*).
* **Detailed Error Tracking**: Mampu mengidentifikasi respons server secara spesifik seperti `405 Method Not Allowed`, `403 Forbidden`, atau *Connection Error*.
* **Auto-Success Logger**: Setiap website yang berhasil dieksploitasi akan otomatis dicatat ke dalam file log `sukses.txt`.

---

## 🛠️ Persyaratan Sistem & Instalasi

Alat ini membutuhkan Python 3 dan pustaka `requests` agar dapat beroperasi di lingkungan Termux Android:

```bash
# Perbarui paket Termux Anda
pkg update && pkg upgrade -y

# Instal Python dan Git
pkg install python git -y

# Instal dependensi pengirim data HTTP
pip install requests
```

---

## 🚀 Cara Penggunaan

### 1. Persiapan File Deface (Wajib)
Sebelum menjalankan alat, pastikan Anda sudah menyiapkan file halaman uji coba dengan nama wajib **`index.html`** di dalam folder yang sama dengan script ini.

```bash
nano index.html
# Isikan kode HTML uji coba Anda di sini, lalu simpan.
```

### 2. Menjalankan Alat
Eksekusi file utama menggunakan Python:
```bash
python webdav_tool.py
```

### 📖 Panduan Menu:
* **Pilihan 1 (Single Target)**: Digunakan jika Anda ingin langsung menempelkan (*paste*) satu URL target spesifik.
* **Pilihan 2 (Mass Target)**: Alat akan otomatis membaca daftar website target dari file bernama **`list.txt`** (Satu baris berisi satu URL website).

---

## 👤 Profil Pengembang
* **Author:** UnknownGh05t
* **Team:** LulzGhost Team

---

## ⚖️ Penafian (Disclaimer)
*Alat ini dibuat murni untuk tujuan edukasi, riset keamanan informasi, dan pengujian penetrasi legal (authorized penetration testing). Pengembang tidak bertanggung jawab atas segala bentuk penyalahgunaan, kerusakan, atau tindakan ilegal yang dilakukan oleh pengguna terhadap sistem web milik pihak lain.*

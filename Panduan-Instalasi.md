# 💻 Panduan Instalasi & Menjalankan Aplikasi

Halaman ini berisi panduan langkah demi langkah untuk mengunduh dan menjalankan proyek **Dashboard Monitoring Stunting** di komputer lokal Anda.

---

## 1. Persiapan Awal (Prerequisites)

Sebelum memulai, pastikan komputer Anda sudah terinstal *software* berikut. Jika belum, silakan unduh dan instal terlebih dahulu:

* **Node.js** (Disarankan versi LTS 16 ke atas)  
    [📥 Unduh Node.js di sini](https://nodejs.org/)
* **Git** (Untuk mengunduh repository)  
    [📥 Unduh Git di sini](https://git-scm.com/)
* **Text Editor** (Disarankan Visual Studio Code)  
    [📥 Unduh VS Code di sini](https://code.visualstudio.com/)

---

## 2. Langkah Instalasi

Buka **Terminal** (CMD / PowerShell / Git Bash) dan ikuti perintah berikut satu per satu.

### A. Clone Repository
Unduh kode sumber (*source code*) dari GitHub ke komputer Anda:
```bash
git clone [https://github.com/username-anda/nama-repo-anda.git](https://github.com/username-anda/nama-repo-anda.git)
```
Masuk ke folder proyek yang baru saja diunduh: 
```cd
cd nama-repo-anda
```
### B. Install Dependencies
Instal semua pustaka (library) yang dibutuhkan oleh Vue.js (seperti Axios, Chart.js, dll):
```bash
npm install
```
Catatan: Tunggu hingga proses ini selesai. Pastikan koneksi internet Anda stabil karena proses ini mengunduh data yang cukup besar.

## 3. Konfigurasi Environment (.env)

Aplikasi ini membutuhkan koneksi ke **_Google Sheets_**. Anda perlu membuat file konfigurasi agar aplikasi tahu _Sheet_ mana yang harus dibaca.

**Langkah-langkah:**
1. Di dalam folder proyek, buat file baru bernama .env (titik env).
2. Pastikan file ini berada di folder paling luar (root folder), sejajar dengan package.json.
3. Struktur folder harus seperti ini:
```struktur-folder
nama-projek/
├── node_modules/
├── public/
├── src/
├── .env             <-- ⚠️ BUAT FILE INI DI SINI
├── package.json
└── README.md
```
4. Buka file ```.env``` tersebut, lalu salin dan isi kode berikut:
```konfigurasi
#Konfigurasi Google Sheet
VUE_APP_SHEET_ID=masukkan_id_spreadsheet_disini
VUE_APP_API_KEY=masukkan_api_key_disini
```

## 4. Menjalankan Aplikasi
Setelah instalasi dan konfigurasi selesai, jalankan server lokal dengan perintah:
``` npm run serve ```

Jika berhasil, terminal akan menampilkan pesan sukses dan alamat akses, biasanya:
`` App running at: > Local: http://localhost:8080/ ``

Silakan buka browser (Chrome/Firefox) dan akses alamat tersebut untuk melihat Dashboard.




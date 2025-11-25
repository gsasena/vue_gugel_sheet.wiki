<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/afdab62f-4ece-42b6-bb30-01fb114d608d" />

# 🧩 Arsitektur & Cara Kerja

Bagi Anda yang baru belajar, berikut adalah penjelasan sederhana bagaimana aplikasi ini bekerja menampilkan data dari Excel (Google Sheet) ke Website.

### 📋 Konsep "Google Sheets sebagai JSON"

Aplikasi ini tidak menggunakan database tradisional seperti MySQL. Alurnya adalah sebagai berikut:

1.  **Admin** menginput data balita di **Google Sheets**.
2.  **Vue.js** me-request data tersebut melalui link khusus (API).
3.  Google Sheets mengirimkan data dalam format **JSON**.
4.  Website mengolah JSON tersebut menjadi **Tabel** dan **Grafik**.

### 🎢 Alur Data (Data Flow)

1.  **Input:** Data Kecamatan, Desa, Puskesmas, dan jumlah balita dimasukkan ke Google Sheet.
2.  **Fetch:** Aplikasi Vue.js melakukan `GET Request` saat halaman dibuka.
3.  **Render:**
    * Data mentah ditampilkan di Tabel.
    * Data dihitung (agregasi) untuk ditampilkan di Grafik Batang.
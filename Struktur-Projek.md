# 📂 Bedah Struktur Folder

Berikut adalah panduan navigasi file agar Anda tidak tersesat saat ingin memodifikasi kode.

```text
dashboard-stunting/
├── public/
│   └── index.html      # File HTML utama (Jarang diubah)
├── src/
│   ├── assets/         # Tempat simpan Logo Pemda/Dinas & Gambar
│   ├── components/     # Komponen kecil (Misal: Navbar, Footer)
│   │   ├── ChartBar.vue     <-- 📊 Kodingan Grafik ada di sini
│   │   └── FilterBox.vue    <-- 🎛️ Kodingan Selectbox ada di sini
│   ├── views/
│   │   └── Dashboard.vue    # Halaman Utama yang menggabungkan semua komponen
│   ├── App.vue         # Root component Vue
│   └── main.js         # Pintu masuk aplikasi (Setting Global)
├── .env                # Setting ID Google Sheet (RAHASIA)
└── package.json        # Daftar library yang dipakai
# 📊 Struktur Data Google Sheet

Agar aplikasi berjalan dengan lancar, format kolom pada Google Sheet tidak boleh diubah sembarangan. Berikut adalah panduan pengisian datanya.

### 🔲 Tabel Kolom (Header)

Pastikan baris pertama (Row 1) pada Google Sheet Anda memiliki header berikut:

| Nama Kolom di Sheet | Tipe Data | Deskripsi |
| :--- | :--- | :--- |
| `kecamatan` | String | Nama Kecamatan wilayah data. |
| `desa` | String | Nama Desa/Kelurahan. |
| `puskesmas` | String | Nama Puskesmas pengampu. |
| `jumlah_balita` | Number | Total seluruh balita yang diukur. |
| `balita_pendek` | Number | Jumlah balita dengan kategori "Pendek". |
| `balita_sangat_pendek`| Number | Jumlah balita dengan kategori "Sangat Pendek". |
| `total_stunting` | Number | Hasil penjumlahan (Pendek + Sangat Pendek). |

> ⚠️ **Penting:** Penulisan nama header (huruf besar/kecil) sangat berpengaruh saat pengambilan data di kodingan Vue.js. Pastikan konsisten!

### 🧮 Contoh Data Dummy

```csv
 ______________________________________________________________________________________________________________________
|   Kecamatan   |   Desa   |     Puskesmas     | Jumlah Balita | Balita Pendek | Balita Sangat Pendek | Total Stunting |
|***************|**********|*******************|***************|***************|**********************|****************|
| Ungaran Barat | Bandarjo | Puskesmas Ungaran |      150      |       10      |           5          |        15      |
| Ungaran Barat |   Lerep  | Puskesmas Lerep   |      200      |       12      |           3          |        15      |
|_______________|__________|___________________|_______________|_______________|______________________|________________|
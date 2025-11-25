<img width="500" height="400" alt="grafik" src="https://github.com/user-attachments/assets/7c34c97b-935e-4eb0-badf-bf36463fa3f2" />

# 📈 Penjelasan Fitur Grafik Dinamis

Fitur unggulan aplikasi ini adalah **Grafik Batang (Bar Chart)** yang dapat berubah sesuai filter yang dipilih pengguna.

### Kontrol Grafik (Selectbox)

Terdapat dua *dropdown* (Selectbox) utama untuk mengontrol grafik:

#### 1. Selectbox Sumbu X (Kategori Wilayah)
Pengguna memilih bagaimana data dikelompokkan.
* **Pilihan:** `Kecamatan`, `Desa`, `Puskesmas`.
* *Contoh Logika:* Jika memilih "Kecamatan", grafik akan menampilkan batang-batang yang mewakili setiap Kecamatan.

#### 2. Selectbox Sumbu Y (Metrik Data)
Pengguna memilih data apa yang ingin dilihat tingginya.
* **Pilihan:**
* `Jumlah Balita` (Populasi total)
* `Jumlah Balita Pendek`
* `Jumlah Balita Sangat Pendek`
* `Total Balita Stunting`

### Interaksi User
1. User memilih Sumbu X: **"Kecamatan"**.
2. User memilih Sumbu Y: **"Total Balita Stunting"**.
3. **Hasil:** Grafik akan menampilkan Kecamatan mana yang memiliki angka stunting tertinggi.

### Snippet Logika (Vue.js)
*Hanya untuk referensi pengembang:*
```javascript
computed: {
chartData() {
// Mapping data berdasarkan selectbox X
const labels = this.allData.map(item => item[this.selectedX]);

// Mapping data berdasarkan selectbox Y
const dataValues = this.allData.map(item => item[this.selectedY]);

return {
labels: labels,
datasets: [{
label: this.selectedY,
data: dataValues,
backgroundColor: '#42b983'
}]
}
}
}


# 🌿 Website Flora SMPN 2 Patuk Gunungkidul

Website interaktif untuk edukasi flora di lingkungan SMP Negeri 2 Patuk, Gunungkidul, Yogyakarta.

## 📁 Struktur File

Website ini terdiri dari 9 file HTML:

1. **index.html** - Halaman Beranda
2. **flora.html** - Halaman Katalog Flora (daftar semua tanaman)
3. **puring.html** - Detail Tanaman Puring
4. **cycas.html** - Detail Pakis Haji
5. **rombusa.html** - Detail Rombusa Mini
6. **andong.html** - Detail Andong Merah
7. **teh-tehan.html** - Detail Teh-tehan Pagar
8. **palem-putri.html** - Detail Palem Putri
9. **styles.css** - File CSS untuk styling

## 🎯 Cara Penggunaan

### Untuk Penggunaan Lokal:
1. Download semua file ke dalam satu folder
2. Pastikan semua file ada dalam satu direktori yang sama
3. Buka file `index.html` menggunakan browser (Chrome, Firefox, Edge, dll)

### Untuk Deploy ke Hosting:
1. Upload semua file ke hosting/server Anda
2. Pastikan struktur folder tetap sama
3. Akses melalui domain Anda

## 📱 Sistem QR Code

Setiap tanaman memiliki halaman terpisah dengan URL unik:

- Tanaman Puring: `puring.html`
- Pakis Haji: `cycas.html`
- Rombusa Mini: `rombusa.html`
- Andong Merah: `andong.html`
- Teh-tehan Pagar: `teh-tehan.html`
- Palem Putri: `palem-putri.html`

### Cara Membuat QR Code:

#### Opsi 1: Online QR Generator (GRATIS & MUDAH)
1. Buka website pembuat QR Code, misalnya:
   - https://www.qr-code-generator.com/
   - https://www.qrcode-monkey.com/
   - https://www.the-qrcode-generator.com/

2. Masukkan URL lengkap untuk setiap tanaman:
   ```
   Contoh jika website di-host di: https://flora-smpn2patuk.com/
   
   - Puring: https://flora-smpn2patuk.com/puring.html
   - Cycas: https://flora-smpn2patuk.com/cycas.html
   - Rombusa: https://flora-smpn2patuk.com/rombusa.html
   - Andong: https://flora-smpn2patuk.com/andong.html
   - Teh-tehan: https://flora-smpn2patuk.com/teh-tehan.html
   - Palem Putri: https://flora-smpn2patuk.com/palem-putri.html
   ```

3. Download QR Code dalam format PNG/JPG
4. Cetak QR Code tersebut
5. Pasang QR Code pada setiap pohon yang sesuai

#### Opsi 2: Menggunakan Google (GRATIS)
Gunakan Google Chart API untuk generate QR:
```
https://chart.googleapis.com/chart?chs=300x300&cht=qr&chl=URL_ANDA&choe=UTF-8

Contoh:
https://chart.googleapis.com/chart?chs=300x300&cht=qr&chl=https://flora-smpn2patuk.com/puring.html&choe=UTF-8
```
Copy URL tersebut ke browser, klik kanan pada gambar QR yang muncul, lalu "Save Image As"

## 🎨 Fitur Website

### ✅ Yang Sudah Ada:
- ✔️ Halaman Beranda dengan hero section
- ✔️ Katalog Flora dengan 6 tanaman
- ✔️ Halaman detail untuk setiap tanaman
- ✔️ Klasifikasi ilmiah lengkap
- ✔️ Karakteristik setiap tanaman
- ✔️ Desain responsif (mobile-friendly)
- ✔️ Animasi interaktif
- ✔️ Navigasi yang mudah
- ✔️ Link terpisah untuk QR Code

### 📊 Data Tanaman yang Tersedia:
1. 🌈 Tanaman Puring (Codiaeum variegatum)
2. 🌴 Pakis Haji (Cycas seemannii)
3. ⚪ Rombusa Mini (Tabernaemontana corymbosa)
4. 🔴 Andong Merah (Cordyline fruticosa)
5. 🟢 Teh-tehan Pagar (Acalypha siamensis)
6. 🌴 Palem Putri (Adonidia merrillii)

## 🚀 Rekomendasi Hosting GRATIS

Untuk menjalankan website ini secara online, Anda bisa menggunakan:

1. **GitHub Pages** (GRATIS & MUDAH)
   - Buat akun di github.com
   - Upload semua file ke repository
   - Aktifkan GitHub Pages di settings
   - Website langsung online!

2. **Netlify** (GRATIS)
   - Drag & drop folder website
   - Otomatis online dalam 30 detik

3. **Vercel** (GRATIS)
   - Connect dengan GitHub
   - Auto-deploy setiap update

4. **InfinityFree** (GRATIS)
   - Hosting gratis dengan domain sendiri
   - Upload via FTP

## 📝 Catatan Penting

### Tentang Warning Tailwind CDN:
Warning yang muncul di console browser:
```
Warning: cdn.tailwindcss.com should not be used in production
```

**Ini hanya WARNING, bukan ERROR!** Website tetap berjalan normal.

Penjelasan:
- Website ini menggunakan Tailwind CSS via CDN untuk kemudahan development
- Untuk website edukasi sekolah seperti ini, CDN sudah cukup
- Website tetap berfungsi 100% dengan baik
- Jika ingin menghilangkan warning (opsional), bisa compile Tailwind CSS secara terpisah

### Browser yang Didukung:
✅ Google Chrome
✅ Mozilla Firefox
✅ Microsoft Edge
✅ Safari
✅ Opera

## 💡 Tips Penggunaan QR Code di Sekolah

1. **Cetak QR Code berukuran 10x10 cm** agar mudah di-scan
2. **Laminating** QR Code agar tahan cuaca
3. **Pasang di tempat yang mudah terlihat** pada setiap pohon
4. **Gunakan papan kecil/akrilik** untuk melindungi QR Code
5. **Tambahkan teks kecil** di bawah QR: "Scan untuk info lengkap"

## 🎓 Kontributor

Website ini dibuat untuk mendukung edukasi flora di:
**SMP Negeri 2 Patuk**
Gunungkidul, Daerah Istimewa Yogyakarta

## 📞 Support

Jika ada pertanyaan atau masalah:
1. Cek kembali semua file sudah ter-upload
2. Pastikan struktur folder sesuai
3. Test di browser berbeda
4. Pastikan koneksi internet stabil saat mengakses

---

**© 2025 Flora SMPN 2 Patuk - Katalog Edukasi Tanaman 🌿**
# flora-kkn-uad-2026

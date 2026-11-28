# D-lightOrange — Product Promotion Landing Page

🌐 **Live Demo / Website:** [https://dlightorange.github.io/D-lightOrange/](https://dlightorange.github.io/D-lightOrange/)

## 📖 Deskripsi Proyek (Project Description)
**D-lightOrange** adalah website *landing page* promosi produk berbasis web statis responsif yang dirancang untuk memperkenalkan dan memasarkan produk minuman jus jeruk kemasan secara visual dan interaktif. Website ini menyajikan informasi keunggulan produk, galeri *mockup* kemasan botol, ulasan pelanggan, serta tombol aksi pemesanan langsung (*Call-to-Action*) dalam satu alur halaman yang ringkas.

## 📌 Masalah (Problem)
Produk minuman kemasan baru membutuhkan media promosi digital yang menarik, mudah diakses melalui berbagai perangkat (*mobile* maupun *desktop*), serta mampu menampilkan informasi keunggulan produk, variasi kemasan, testimoni, dan akses pemesanan langsung tanpa proses yang rumit bagi calon pelanggan.

## 💡 Solusi (Solution)
Membangun **D-lightOrange**, sebuah *product landing page* satu halaman (*single-page promotional website*) yang menonjolkan visualisasi *mockup* kemasan botol (`Orange_Juice_Bottle_Mockup`), tata letak tipografi yang bersih, galeri produk interaktif dengan fitur *zoom/lightbox*, testimoni pelanggan, serta integrasi tombol pemesanan langsung.

## ✨ Hasil & Fitur Utama (Results & Key Features)
- **Etalase Visual Produk & Mockup Kemasan:** Menampilkan 4 variasi *mockup* kemasan botol jus jeruk dengan dukungan galeri *lightbox* interaktif (`Magnific Popup`) untuk melihat detail produk.
- **Desain Responsif & Tipografi Editorial:** Menggunakan kombinasi *media queries*, `FitText`, serta font *Libre Baskerville* dan *Open Sans* agar tampilan tetap proporsional di layar ponsel maupun desktop.
- **Slider Testimoni & Navigasi Halus:** Dilengkapi *carousel* testimoni pelanggan (`FlexSlider`) serta animasi *scroll* berbasis `Waypoints` untuk meningkatkan keterlibatan pengunjung.
- **Akses Pemesanan Cepat (Direct CTA):** Terintegrasi dengan skrip kontak langsung (`wa.js`) untuk memudahkan calon pembeli terhubung tanpa hambatan.

## 🛠️ Teknologi yang Digunakan (Tech Stack)
- **Frontend:** HTML5, CSS3 (`default.css`, `layout.css`, `media-queries.css`)
- **JavaScript & Plugins:** jQuery, FlexSlider, Magnific Popup, Waypoints, FitText, Modernizr
- **Icons & Typography:** Font Awesome, Fontello, Libre Baskerville, Open Sans
- **Hosting:** GitHub Pages

## 📂 Struktur Direktori
```text
D-lightOrange/
├── index.html                  # Halaman utama promosi produk
├── botol/                      # Aset visual mockup kemasan botol produk
├── css/                        # Stylesheet tata letak, responsivitas, font, & plugin
├── js/                         # Skrip interaktif (slider, popup, waypoints, & CTA)
├── images/                     # Aset latar belakang, ikon overlay, & foto profil/testimoni
└── favicon_package_v0.16 Png/  # Paket favicon & web manifest lintas perangkat
```
## ⚙️ Cara Menjalankan Secara Lokal (How to Run)
Clone repositori ini ke komputer lokal:
```text
git clone https://github.com/DlightOrange/D-lightOrange.git
```

Masuk ke direktori proyek:
```text
cd D-lightOrange
```

Buka file index.html langsung di browser, atau jalankan menggunakan local development server (seperti ekstensi Live Server di VS Code, Lerd, Herd, XAMPP, atau Python HTTP server):
```text
python3 -m http.server 8000
```

Akses melalui browser di alamat 
```text
http://localhost:8000
```

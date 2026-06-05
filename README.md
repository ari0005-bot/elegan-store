# Elegant Store - Toko Online Modern

Website toko online yang elegan dan modern dibangun dengan React, TailwindCSS, dan Vite. Menampilkan desain yang bersih, responsif, dan user-friendly.

## Fitur Utama

- **Homepage yang Menarik** - Hero section dengan gradient yang elegan dan produk unggulan
- **Katalog Produk** - Tampilan produk dengan filter kategori dan sorting
- **Detail Produk** - Halaman detail produk dengan informasi lengkap
- **Keranjang Belanja** - Sistem keranjang dengan fungsi tambah, hapus, dan update quantity
- **Desain Responsif** - Tampilan optimal di desktop, tablet, dan mobile
- **UI Modern** - Menggunakan TailwindCSS untuk styling yang konsisten dan elegan
- **Navigasi Intuitif** - Navbar dengan menu mobile dan ikon keranjang

## Teknologi yang Digunakan

- **React 18** - Library JavaScript untuk membangun user interface
- **Vite** - Build tool yang cepat dan modern
- **TailwindCSS** - Framework CSS utility-first untuk styling
- **React Router** - Routing untuk navigasi antar halaman
- **Lucide React** - Library icon yang modern dan ringan

## Struktur Project

```
coba/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx       # Komponen navigasi
│   │   ├── Footer.jsx       # Komponen footer
│   │   └── ProductCard.jsx  # Kartu produk
│   ├── context/
│   │   └── CartContext.jsx  # Context untuk manajemen keranjang
│   ├── data/
│   │   └── products.js      # Data produk
│   ├── pages/
│   │   ├── Home.jsx         # Halaman beranda
│   │   ├── Products.jsx     # Halaman katalog produk
│   │   ├── ProductDetail.jsx # Halaman detail produk
│   │   └── Cart.jsx         # Halaman keranjang
│   ├── App.jsx              # Komponen utama
│   ├── main.jsx             # Entry point
│   └── index.css            # Global styles
├── index.html               # HTML template
├── package.json             # Dependencies
├── vite.config.js           # Vite configuration
├── tailwind.config.js       # TailwindCSS configuration
└── postcss.config.js        # PostCSS configuration
```

## Cara Menjalankan

### Prasyarat

Pastikan Anda telah menginstal Node.js (versi 16 atau lebih tinggi)

### Instalasi

1. Install dependencies:
```bash
npm install
```

2. Jalankan development server:
```bash
npm run dev
```

3. Buka browser dan akses `http://localhost:5173`

### Build untuk Production

```bash
npm run build
```

File build akan tersimpan di folder `dist`

## Fitur yang Tersedia

### Homepage
- Hero section dengan call-to-action
- Fitur highlights (pengiriman gratis, garansi, support)
- Produk unggulan dengan kartu produk
- Newsletter signup section

### Halaman Produk
- Grid produk yang responsif
- Filter berdasarkan kategori
- Sorting berdasarkan harga dan rating
- Kartu produk dengan hover effect

### Detail Produk
- Gambar produk besar
- Informasi lengkap produk
- Rating dan ulasan
- Selector quantity
- Tombol tambah ke keranjang
- Informasi pengiriman dan garansi

### Keranjang Belanja
- Daftar item di keranjang
- Update quantity
- Hapus item
- Ringkasan pesanan dengan subtotal, pajak, dan total
- Tombol checkout

## Customization

### Mengubah Warna Tema

Edit file `tailwind.config.js` untuk mengubah warna tema:

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        // Warna primary Anda
      },
      accent: {
        // Warna accent Anda
      }
    }
  }
}
```

### Menambah Produk

Edit file `src/data/products.js` untuk menambah atau mengubah data produk.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

Project ini dibuat untuk tujuan demonstrasi dan pembelajaran.

## Author

Dibuat dengan ❤️ menggunakan React dan TailwindCSS

# Photoporto — Personal Portfolio & Web Showcase

🌐 **Live Demo / Website:** [https://qmmalif.github.io/Photoporto/](https://qmmalif.github.io/Photoporto/)

## 📖 Deskripsi Proyek (Project Description)
**Photoporto** adalah website portofolio personal berbasis web statis responsif yang dirancang untuk menampilkan karya fotografi, profil profesional, serta kumpulan mini-proyek pengembangan web interaktif dalam satu platform terpusat. Proyek ini dibangun dengan arsitektur SCSS modular dan JavaScript untuk memastikan tampilan tetap ringan, rapi, dan optimal diakses baik melalui perangkat *desktop* maupun *mobile*.

## 📌 Masalah (Problem)
Karya fotografi, profil profesional, dan berbagai eksperimen pengembangan web sering kali tersebar di berbagai platform yang terpisah, sehingga menyulitkan calon klien, kolaborator, maupun perekrut untuk meninjau portofolio dan kemampuan teknis secara menyeluruh dalam satu tempat.

## 💡 Solusi (Solution)
Membangun **Photoporto**, sebuah website portofolio personal yang ringan, responsif, dan terstruktur. Website ini menggabungkan galeri visual, halaman profil (`TentangSaya.html`), integrasi kontak langsung, serta ruang etalase (*showcase*) untuk mini-proyek berbasis HTML, CSS/SCSS, dan JavaScript.

## ✨ Hasil & Fitur Utama (Results & Key Features)
- **Galeri Fotografi & Visual Responsif:** Menampilkan koleksi karya foto dengan tata letak adaptif untuk berbagai ukuran layar (*desktop* maupun *mobile*) menggunakan arsitektur SCSS modular.
- **Halaman Profil & Navigasi Terstruktur:** Dilengkapi halaman informasi diri (`TentangSaya.html`), komponen *footer* modular (`footer.js`), serta navigasi responsif (`navPanel`).
- **Optimasi Aset & PWA-Ready:** Dilengkapi konfigurasi *web manifest* (`manifest.json`), *browserconfig*, dan paket ikon lengkap untuk berbagai perangkat.

## 🛠️ Teknologi yang Digunakan (Tech Stack)
- **Frontend:** HTML5, CSS3, SCSS (Modular Architecture)
- **Scripting & Interactivity:** Vanilla JavaScript (ES6+), jQuery (`scrollex`, `scrolly`)
- **Icons & Typography:** Font Awesome 5, Custom Webfonts
- **Deployment:** Static Web Hosting / GitHub Pages

## 📂 Struktur Direktori
```text
Photoporto/
├── index.html              # Halaman utama & galeri portofolio
├── TentangSaya.html        # Halaman profil dan latar belakang
├── footer.html             # Komponen footer modular
├── assets/
│   ├── css/                # Stylesheet terkompilasi (main.css, fontawesome)
│   ├── sass/               # Sumber kode SCSS modular (base, components, layout)
│   ├── js/                 # Logika interaktif, navigasi, & utilitas
│   └── webfonts/           # Aset font dan ikon
├── icon/                   # Favicon & ikon lintas platform (Android, Apple, MS)
└── images/                 # Aset gambar latar dan koleksi foto galeri
```

## ⚙️ Cara Menjalankan Secara Lokal (How to Run)
Clone repositori ini ke komputer lokal:
```text
git clone https://github.com/qmmalif/Photoporto.git
```

Masuk ke direktori proyek:
```text
cd Photoporto
```

Buka file index.html langsung di browser, atau jalankan menggunakan local development server (seperti ekstensi Live Server di VS Code atau Python HTTP server):
```text
python3 -m http.server 8000
```

Akses melalui browser di alamat 
```text
http://localhost:8000
```

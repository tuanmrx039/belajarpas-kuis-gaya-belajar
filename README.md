# BelajarPas — Kuis Gaya Belajar

Aplikasi mini kuis gaya belajar untuk produk edukasi fiktif **BelajarPas**, dibuat sebagai tugas praktik posisi AI Product & Web Developer. Target pengguna: siswa SMA dan mahasiswa.

## Fitur

- **Landing page** lengkap: headline, manfaat 3 gaya belajar, cara kerja, FAQ, dan CTA.
- **Kuis 8 pertanyaan** dengan progress bar, tombol kembali/lanjut, dan pilihan jawaban visual / auditori / kinestetik.
- **Form nama & email** sebelum hasil ditampilkan, lengkap dengan validasi (nama minimal 2 huruf, format email harus benar). Data bersifat dummy — tidak disimpan dan tidak dikirim ke mana pun, sesuai instruksi tugas (tanpa login, tanpa database).
- **Halaman hasil**: gaya belajar dominan, skor ketiga gaya (visual/auditori/kinestetik), tips belajar yang sesuai, tombol ulangi kuis, dan CTA rekomendasi lanjutan.
- **Aplikasi yang bisa diinstal (PWA)**: dilengkapi `manifest.webmanifest`, ikon aplikasi, dan service worker (`sw.js`), sehingga bisa diinstal ke layar utama HP (tombol "Instal Aplikasi" muncul di browser yang mendukung), dibuka fullscreen seperti aplikasi native, dan tetap bisa dibuka saat offline.
- **Responsif** di HP dan desktop.
- **Simulasi tracking**: event `PageView`, `ViewContent`, `QuizStart`, `Lead`, dan `CompleteRegistration` dikirim ke console browser dan `window.dataLayer`, serta parameter UTM dari URL dibaca untuk atribusi sumber lead. Di versi produksi, isi fungsi `trackEvent()` tinggal diganti dengan `fbq('track', ...)` Meta Pixel.

## Teknologi

HTML, CSS, dan JavaScript murni dalam satu file `index.html` — tanpa framework dan tanpa proses build, agar ringan dan mudah di-deploy di hosting statis mana pun.

## Cara Menjalankan

Paling sederhana: buka file `index.html` langsung di browser.

Atau jalankan server lokal:

```bash
npx serve .
# atau
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Cara Deploy

Karena ini situs statis, cukup unggah `index.html` ke hosting statis seperti GitHub Pages, Vercel, atau Netlify. Untuk GitHub Pages: push repo ini ke GitHub, lalu aktifkan **Settings → Pages → Deploy from branch (main, root)**.

## Alur Pengguna

Landing page → klik "Mulai Kuis" → jawab 8 pertanyaan → isi nama & email → lihat hasil gaya belajar + tips → CTA rekomendasi belajar lanjutan.

## Catatan

BelajarPas adalah produk fiktif untuk keperluan tes praktik, bukan produk perusahaan penyelenggara.

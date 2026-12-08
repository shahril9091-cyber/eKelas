# SISTEM MAKLUMAT KELAS (SK Seri Jaya)

HTML + Firebase Firestore. Tiada pemasangan/pelayan: buka `index.html` dalam pelayar (perlu internet untuk SDK Firebase dan pembaca Excel).

## Firebase
Data disimpan dalam **Realtime Database** projek **sksj-2026**:
- `ekelas/awam`: nama, kelas, jantina, status (dibaca semua orang)
- `ekelas/sulit`: ID Murid dan No. KP (hanya guru dalam senarai `akses/pengguna`)

Log masuk menggunakan akaun Google (DELIMa). Senarai akses dikongsi dengan eGuruSejaya dan Sistem Jana Dokumen Murid. Firestore tidak digunakan lagi (`firestore.rules` menutup semua akses).

## Cara guna
- **Maklumat Kelas**: jumlah murid, lelaki/perempuan, ikut kelas. Klik kad kelas untuk senarai (BIL, ID MURID, NAMA, NO. KP, STATUS, NAMA KELAS, JANTINA).
- **Carian**: taip nama murid (atau kelas) dalam kotak carian; klik nama kelas dalam keputusan untuk buka senarai kelas itu.
- **Cetak / Muat turun**: pilih skop (semua murid / mengikut tahun / mengikut kelas) dan kandungan (senarai nama atau ringkasan bilangan), kemudian **Cetak (PDF)** atau **Muat turun Excel**. Cetakan A4, satu kelas satu halaman.
- **Tetapan** (admin yang log masuk sahaja): muat naik fail Excel eksport APDM. Sistem terus membaca, menganalisis dan menyimpan; data lama diganti.
- Sesuai untuk telefon (paparan mudah alih).

## Nota keselamatan
- Tanpa log masuk, hanya maklumat asas (nama, kelas, jantina, status) dipaparkan. ID Murid dan No. KP memerlukan log masuk e-mel dalam senarai akses.
- Kawalan akses dikuatkuasakan oleh Rules Realtime Database, bukan oleh kod halaman.
- Hanya lajur yang dipaparkan dibaca dan disimpan; alamat, pendapatan, akaun bank dan maklumat penjaga dibuang semasa muat naik.

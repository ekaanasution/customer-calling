GACOAN CUSTOMER CALLING — MVP PWA

ISI
- index.html: aplikasi utama
- manifest.webmanifest: konfigurasi instalasi PWA
- sw.js: cache/offline shell
- icon.svg: ikon aplikasi

CARA MENJALANKAN
1. Untuk tes cepat, buka index.html di Chrome. Text-to-Speech dapat bekerja, tetapi fitur install PWA dan offline membutuhkan HTTPS atau localhost.
2. Untuk dipasang di Android:
   - Aktifkan GitHub Pages pada repository ini, dengan Source: Deploy from a branch, Branch: main, Folder: / (root).
   - Tunggu proses deployment selesai, lalu buka URL Pages menggunakan Chrome di Android.
   - Pilih menu Chrome > Add to Home screen / Install app.
   - Hubungkan Android ke speaker Bluetooth atau kabel.
   - Buka aplikasi dan tekan Tes suara.

FITUR
- Mode nomor meja (grid 1–20 + input nomor bebas).
- Mode nama customer.
- Kalimat panggilan bisa diedit.
- Pilihan voice Bahasa Indonesia jika tersedia pada perangkat.
- Kecepatan dan pitch suara.
- Tes dan stop suara.
- Riwayat panggilan tersimpan lokal di perangkat.

BATASAN MVP
- Tidak terhubung ke POS.
- Tidak ada sinkronisasi antar-outlet / dashboard HO.
- Riwayat tersimpan di perangkat masing-masing.
- Suara memakai Web Speech API bawaan browser/perangkat; pilihan suara Indonesia bergantung pada Android dan browser.
- Volume diatur dari volume media Android/speaker, bukan slider aplikasi.
- Offline app shell didukung setelah PWA pertama kali dibuka melalui HTTPS; TTS/voice tertentu tetap bergantung pada dukungan perangkat.

PRIVASI
- Nama customer dan riwayat tidak dikirim ke server; disimpan pada localStorage browser di perangkat tersebut.

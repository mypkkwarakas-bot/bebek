# OVO Game Demo — Android TWA (tanpa toolbar browser)

Project Android ini diselaraskan dengan identitas paket Google Play yang disediakan:
- Application ID: `app.vercel.indonesainovobysuperbank.twa`
- Website PWA yang dibuka: `https://ovoindonesiabysuperbank-jade.vercel.app/`
- Keystore: `signing/upload-key.keystore` (diambil dari paket Android yang Anda berikan)
- SHA-256 sertifikat: `55:1D:2F:A4:12:1E:F5:29:CC:01:91:77:B8:C7:C4:FD:1A:89:BE:0F:05:87:FF:7E:55:BF:21:35:39:97:55:BA`

## Yang sudah diperbaiki
1. Application ID dan namespace disamakan dengan paket Google Play yang diberikan.
2. Signing key menggunakan keystore yang cocok dengan paket APK/AAB yang diberikan.
3. Launcher diarahkan ke domain PWA pada konfigurasi proyek ini.
4. TWA memakai `DISPLAY_MODE=immersive` agar toolbar browser, status bar, dan navigation bar disembunyikan saat domain terverifikasi.
5. `assetlinks.json` diperbarui untuk package ID dan sertifikat yang benar, termasuk salinan di `public/.well-known/assetlinks.json`.
6. Web manifest memakai `display: fullscreen` dengan `display_override`.

## WAJIB sebelum memasang APK
Deploy isi PWA dari folder ini ke domain:
`https://ovoindonesiabysuperbank-jade.vercel.app`

Pastikan file ini dapat diakses langsung tanpa login, redirect, atau proteksi:
`https://ovoindonesiabysuperbank-jade.vercel.app/.well-known/assetlinks.json`

Isi file harus sama dengan `public/.well-known/assetlinks.json` dalam project ini. Domain, package ID, dan SHA-256 harus cocok persis. Jika verifikasi Digital Asset Links gagal, Chrome akan menampilkan Custom Tab dengan toolbar browser. Pengaturan APK saja tidak dapat memaksa toolbar hilang saat verifikasi gagal.

## Build APK di Android Studio
1. Buka folder `fixlll` sebagai project Android Studio.
2. Tunggu Gradle Sync selesai (JDK 17 dan Android SDK 35).
3. Salin `keystore.properties.example` menjadi `keystore.properties`.
4. Isi password dari `signing-key-info.txt` pada paket Google Play asli. Jangan unggah file `keystore.properties` atau keystore ke GitHub.
5. Pilih **Build > Generate Signed Bundle / APK > APK**.
6. Pilih `signing/upload-key.keystore`, alias `my-key-alias`, lalu masukkan password.
7. Build release APK.

`versionCode` diset ke 2 sebagai nilai awal. Jika versi yang sudah terbit di Play Console lebih tinggi, naikkan `versionCode` menjadi angka yang lebih besar sebelum membuat AAB untuk update Play Store.

## Catatan penting
- TWA tetap memakai browser engine Android di belakang layar, tetapi ketika verifikasi berhasil tidak menampilkan address bar, tab, atau menu browser.
- Mode immersive juga menyembunyikan status bar dan navigation bar Android. Jika ingin status bar Android tetap terlihat, ubah `DISPLAY_MODE` dari `immersive` menjadi `default`.
- APK/AAB lama tidak diubah; keduanya adalah hasil build lama. Project ini adalah sumber yang sudah diperbarui untuk membuat APK/AAB baru.
- Saya belum dapat menguji verifikasi domain secara live atau mengompilasi APK karena membutuhkan deploy domain dan Android SDK/Gradle pada lingkungan build.

# Checklist sebelum rilis

- [ ] Deploy PWA pada https://ovoindonesiabysuperbank-jade.vercel.app
- [ ] Deploy `public/.well-known/assetlinks.json` ke `/.well-known/assetlinks.json`
- [ ] Pastikan HTTP 200, HTTPS, JSON valid, tanpa redirect/login
- [ ] Pastikan package ID `app.vercel.indonesainovobysuperbank.twa` tidak berubah
- [ ] Pastikan SHA-256 sertifikat sama persis dengan fingerprint di assetlinks
- [ ] Build ulang signed APK/AAB dengan keystore `signing/upload-key.keystore`
- [ ] Naikkan versionCode di atas versi Play Console saat ini
- [ ] Instal APK pada Android dan pastikan tidak ada address bar/menu browser

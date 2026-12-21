# Lessons Greely Indonesia
Aplikasi les online bersama guru Greely. Website pendaftaran, portal murid/admin, chat realtime, level belajar, Android APK dan Windows EXE.

## Setup Firebase
1. Buat project di Firebase Console.
2. Aktifkan Authentication > Email/Password dan Realtime Database.
3. Isi konfigurasi web Firebase di src/firebase.js.
4. Terapkan database.rules.json pada Realtime Database Rules.
5. Untuk admin, buat akun secara terpisah lalu set role=admin melalui Firebase Console. Jangan pernah izinkan pendaftaran publik memilih role admin.

## Development
`npm install` lalu `npm run dev`.

## Build
Workflow GitHub Actions membangun website, Windows installer, dan Android debug APK. Hasil ada di Actions > workflow run > Artifacts.

## Catatan
Firebase belum dikonfigurasi otomatis karena membutuhkan project dan kredensial milik pemilik. Website dan login tidak akan berfungsi penuh sebelum konfigurasi tersebut. Contoh ini starter MVP, bukan sistem produksi yang sudah diaudit.


Build automation: GitHub Actions workflow `Build web APK and EXE` runs on pushes to main.

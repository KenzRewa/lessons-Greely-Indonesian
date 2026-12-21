# Lessons Greely Indonesia

Aplikasi les online Guru Greely untuk murid dan admin.

## Database Firebase
1. Buat project di https://console.firebase.google.com/.
2. Tambahkan Web App, salin konfigurasi Firebase.
3. Aktifkan Authentication → Sign-in method → Email/Password.
4. Buat Realtime Database di region Asia Southeast (Singapore).
5. Import `database.rules.json` ke Realtime Database → Rules lalu Publish.
6. Isi GitHub Actions repository Variables (Settings → Secrets and variables → Actions → Variables):
   - `VITE_FIREBASE_API_KEY`
   - `VITE_FIREBASE_AUTH_DOMAIN`
   - `VITE_FIREBASE_DATABASE_URL`
   - `VITE_FIREBASE_PROJECT_ID`
   - `VITE_FIREBASE_APP_ID`
   Nilai konfigurasi Firebase web bukan password admin, tetapi tetap simpan sebagai Actions Variables agar build memakai project yang benar.

## Struktur data
- `usernames/{username}: uid`
- `users/{uid}: { username, name, role, level, status }`
- `messages/{uid}/{messageId}: { from, text, createdAt }`

Pendaftaran publik hanya membuat akun dengan role `student`, level 0, status `pending`. Admin harus disiapkan secara manual setelah mendaftar: pada Firebase Console → Realtime Database, ubah `users/{UID}/role` menjadi `admin`. UID bisa dilihat di Authentication → Users. Jangan berikan akses admin kepada akun publik.

## Build & Release
- Push ke `main`: build web dan deploy GitHub Pages (aktifkan Settings → Pages → Build and deployment → GitHub Actions).
- Push tag seperti `v1.0.0`: build Windows installer dan Android debug APK lalu lampirkan ke GitHub Release.
- APK yang dihasilkan adalah debug APK, belum release-signed untuk distribusi Play Store.

## Local
`npm install` lalu `npm run dev`.

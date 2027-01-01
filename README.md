# FUXC Chess Android

Project Android sederhana untuk aplikasi catur. Build APK dilakukan otomatis melalui GitHub Actions, jadi bisa dikerjakan dari browser HP.

## Cara build dari HP
1. Ekstrak ZIP ini jika diperlukan, atau upload ZIP ke repository GitHub baru.
2. Buat repository baru di https://github.com/new (pilih Public atau Private).
3. Upload **isi folder project** ke repository (bukan ZIP-nya saja). Pastikan `app/`, `build.gradle.kts`, `settings.gradle.kts`, dan `.github/` ada di root repository.
4. Buka tab **Actions** di repository. Jika diminta, aktifkan Actions.
5. Pilih workflow **Build Android APK**, lalu tekan **Run workflow**. Jika tidak muncul, pastikan file `.github/workflows/build-apk.yml` sudah terupload.
6. Tunggu sampai selesai dengan tanda centang hijau.
7. Buka hasil run tersebut, cari bagian **Artifacts**, lalu download `FUXC-Chess-APK`.
8. Ekstrak hasil download dan instal `app-debug.apk`. Android mungkin meminta izin “Install unknown apps” untuk browser/file manager yang digunakan.

Catatan: ini APK debug untuk uji coba, bukan rilisan Play Store. Papan memakai chess.js dari CDN, jadi koneksi internet dibutuhkan agar library catur dimuat.

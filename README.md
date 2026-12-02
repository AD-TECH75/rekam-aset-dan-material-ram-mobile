# RAM Inventaris (Mobile App)

Aplikasi Android untuk **Rekam Aset dan Material (RAM)** — Sistem Inventaris Barang Habis Pakai Laboratorium Komputer.

Dibangun menggunakan **Capacitor** yang membungkus aplikasi web Laravel di:
https://rekam-aset-dan-material.vercel.app/

## Download APK

[Download APK Terbaru di GitHub Releases](../../releases/latest)

## Prasyarat Build

- Node.js & npm
- Java JDK 17+
- Android SDK / Android Studio

## Cara Build APK (CLI)

```powershell
# 1. Install dependencies
npm install

# 2. Sync konfigurasi Capacitor ke Android
npx cap sync

# 3. Build APK Debug
cd android
.\gradlew assembleDebug
```

Hasil file APK berada di:
`android/app/build/outputs/apk/debug/app-debug.apk`

## Konfigurasi

- **Ubah URL / Nama App:** Edit `capacitor.config.json` lalu jalankan `npx cap sync`.
- **Ubah Nama App di Android:** Edit `android/app/src/main/res/values/strings.xml`.
- **Ubah Ikon App:** Simpan `assets/icon-only.png` (`1024x1024` px) lalu jalankan `npx capacitor-assets generate --android`.

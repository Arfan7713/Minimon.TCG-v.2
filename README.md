# Minimon.TCG-v.2 Proyek APK (Android)

Ini pembungkus Android (WebView) untuk game Minimon TCG versi offline.
Game-nya ada di `app/src/main/assets/index.html`. Data save disimpan di penyimpanan aplikasi (localStorage), jalan penuh tanpa internet.

## Cara A — Bangun APK otomatis di GitHub (tanpa install apa pun)
1. Buat akun GitHub (gratis) → **New repository** → beri nama bebas (misal `minimon-tcg`).
2. Upload SEMUA isi folder ini ke repository (tombol **Add file → Upload files**, seret semua file & folder, termasuk folder `.github`).
   - Kalau folder `.github` tidak ikut terupload: **Add file → Create new file**, ketik nama `.github/workflows/build-apk.yml`, lalu tempel isi file `build-apk.yml` dari sini.
3. Buka tab **Actions** → workflow **Build APK** akan jalan sendiri (±3–6 menit). Kalau belum jalan, klik **Run workflow**.
4. Setelah centang hijau, buka run-nya → bagian **Artifacts** → unduh **minimon-tcg-apk** (zip berisi `app-debug.apk`).
5. Pindahkan APK ke HP, buka, izinkan "Install dari sumber tidak dikenal", selesai.

## Cara B — Pakai Android Studio (di laptop/PC)
1. Install Android Studio → **Open** folder ini → tunggu Gradle sync.
2. Menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. APK ada di `app/build/outputs/apk/debug/app-debug.apk`.

## Update game
Ganti file `app/src/main/assets/index.html` dengan versi terbaru `monster-collector-offline.html` (nama file harus tetap `index.html`), lalu bangun ulang.

## Catatan
- APK ini versi *debug* (otomatis ter-sign), cukup untuk dipakai pribadi. Untuk Google Play perlu build *release* dengan keystore sendiri.
- Save game di APK terpisah dari versi browser — tidak saling sinkron.
- Menghapus aplikasi = menghapus data save.

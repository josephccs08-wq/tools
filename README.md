# Scrape Studio — Android APK

GitHub Actions workflow ini membungkus frontend Vite menjadi APK Android debug dengan Capacitor.

## Cara build APK di GitHub
1. Unggah/commit seluruh isi proyek ini ke repository GitHub pada branch `main` (pastikan `.github/workflows/build-apk.yml` ada).
2. Buka tab **Actions**. Jika diminta, aktifkan Actions untuk repository.
3. Pilih workflow **Build Android APK**, klik **Run workflow**, lalu jalankan pada `main`. Push ke `main` pada file aplikasi juga memicu build otomatis.
4. Tunggu job hijau. Buka run tersebut dan bagian **Artifacts** di bawah halaman.
5. Unduh `scrape-studio-debug-apk`, ekstrak ZIP, lalu pasang `app-debug.apk` di perangkat Android. Jika diminta, izinkan instalasi dari sumber ini.

## Catatan penting
- Ini **debug APK** untuk pengujian/instalasi pribadi; bukan APK release bertanda tangan untuk Play Store.
- GitHub menyimpan APK sebagai artifact workflow, bukan langsung membuat rilis di Releases.
- Aplikasi ini memerlukan backend API: fungsi scrape dan Gemini menggunakan endpoint `/api`. GitHub Actions hanya membungkus frontend. Deploy `server.js` ke hosting Node.js, lalu atur URL publik backend sebagai `VITE_API_BASE_URL` saat build, atau tambahkan konfigurasi build yang sesuai. Tanpa backend yang terjangkau dari ponsel, tombol scrape/AI tidak akan berfungsi. Jangan taruh kunci Gemini di frontend.
- Karena aplikasi web saat ini memanggil endpoint relatif `/api`, `VITE_API_BASE_URL` sebaiknya diatur sebagai GitHub Actions repository variable sebelum build. Untuk pemakaian penuh, set env ini pada step build sebagai `VITE_API_BASE_URL: ${{ vars.VITE_API_BASE_URL }}` (atau minta bantuan mengatur URL backend).

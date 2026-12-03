ADMIN PENGADUAN - ANDROID WEBVIEW
==================================

Aplikasi ini membuka halaman:
http://10.36.30.157/admin/login

Nama aplikasi : Admin Pengaduan
Application ID: com.rstud.tidar.admin
Minimum Android: Android 8.0 (API 26)

CARA MEMBUAT APK DI ANDROID STUDIO
1. Ekstrak ZIP ini.
2. Buka Android Studio.
3. Pilih Open, lalu pilih folder AdminPengaduanAndroid hasil ekstrak.
4. Tunggu Gradle Sync selesai. Jika diminta, izinkan Android Studio mengunduh
   Android Gradle Plugin dan pasang Android SDK Platform 34.
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Setelah berhasil, klik "locate". APK berada di:
   app/build/outputs/apk/debug/app-debug.apk

CATATAN JARINGAN
- IP 10.36.30.157 adalah alamat jaringan lokal.
- HP harus tersambung ke Wi-Fi/LAN yang dapat menjangkau server tersebut.
- Jika halaman tidak terbuka, pastikan server aktif dan port HTTP (biasanya 80)
  dapat diakses dari HP.
- APK ini hanya pembungkus WebView. Login, database, dan seluruh proses tetap
  dikerjakan oleh website. Tidak ada perubahan backend/database.
- Jangan gunakan jaringan Wi-Fi publik untuk akses admin tanpa pengamanan.

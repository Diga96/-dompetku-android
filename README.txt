DOMPETKU ANDROID — SOURCE PROJECT

Proyek ini adalah source project Android Studio untuk aplikasi DompetKu.
Fitur:
- Layar buat PIN pertama kali (4–6 angka), lalu verifikasi PIN saat aplikasi dibuka.
- Aplikasi pencatatan pemasukan/pengeluaran, laporan, grafik, dan export dari aplikasi web yang dibundel.
- Data transaksi memakai localStorage WebView pada perangkat.

CARA MEMBUAT APK
1. Instal Android Studio versi terbaru pada komputer.
2. Ekstrak folder DompetKu-Android.
3. Android Studio > Open > pilih folder DompetKu-Android.
4. Tunggu Gradle Sync selesai. Koneksi internet diperlukan untuk mengunduh komponen Gradle/Android.
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK debug akan tersedia di app/build/outputs/apk/debug/app-debug.apk.

CATATAN
- Ini adalah source project Android Studio, bukan APK yang sudah dikompilasi. Lingkungan ini tidak memiliki Android SDK/Gradle build tool untuk menghasilkan APK terpasang secara langsung.
- PIN disimpan sebagai hash SHA-256 di SharedPreferences; PIN tidak bisa dipulihkan jika lupa. Untuk mengganti/reset PIN, hapus data aplikasi (ini juga dapat menghapus transaksi lokal).
- Data keuangan disimpan lokal pada perangkat dan tidak tersinkron otomatis.
- Ekspor Excel memakai library SheetJS dari CDN sehingga perlu internet.
- Untuk keamanan lebih kuat pada rilis produksi, tambahkan Android Keystore/biometric, enkripsi database, serta mekanisme reset PIN yang aman.

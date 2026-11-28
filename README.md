# VEX∅R PHONE MONITOR

Aplikasi Android native sederhana untuk memantau informasi perangkat secara lokal.

## Fitur
- RAM: total, terpakai, dan tersedia.
- Penyimpanan internal: total, terpakai, dan tersedia.
- Baterai: level, status pengisian, dan suhu jika disediakan perangkat.
- Konektivitas: Wi-Fi/data seluler/Ethernet dan status validasi internet.
- Uptime perangkat.
- Merek, model, dan versi Android.
- Refresh otomatis setiap 3 detik saat Activity berada di foreground.

## Persyaratan
- Android Studio (versi yang mendukung Android Gradle Plugin 8.2.2).
- JDK 17.
- Android SDK Platform 34.
- Perangkat pengujian Android 12 atau lebih baru.

## Membuka dan membangun
1. Ekstrak ZIP.
2. Buka Android Studio.
3. Pilih **Open**, lalu pilih folder `VEXOR_PHONE_MONITOR`.
4. Tunggu Gradle Sync selesai. Jika diminta, instal Android SDK 34.
5. Hubungkan perangkat Android 12 dengan USB debugging aktif, atau gunakan emulator.
6. Tekan **Run** untuk memasang aplikasi.

Untuk membuat APK:
1. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
2. Setelah proses selesai, klik **locate** pada notifikasi Android Studio.
3. APK debug biasanya berada di `app/build/outputs/apk/debug/app-debug.apk`.

## Build lewat terminal
Dari folder proyek (dengan Gradle terpasang):
```bash
gradle assembleDebug
```
Hasil:
`app/build/outputs/apk/debug/app-debug.apk`

## Catatan
- `minSdk 31` berarti Android 12 sebagai versi minimum.
- Aplikasi hanya meminta izin `ACCESS_NETWORK_STATE` untuk membaca status jaringan.
- Tidak menggunakan root, tidak membaca pesan pribadi, tidak mengambil kata sandi, dan tidak mengirim data ke server.
- RAM yang dilaporkan adalah informasi memori sistem yang tersedia untuk aplikasi; Android dapat mengelola memori secara dinamis.
- Suhu baterai bergantung pada ketersediaan data dari perangkat.

## Build otomatis tanpa Android Studio (GitHub Actions)

1. Buat repository baru di GitHub melalui https://github.com/new.
2. Beri nama repository `VEXOR-PHONE-MONITOR`. Pilih **Public** atau **Private**, lalu buat repository.
3. Pada halaman repository, pilih **Add file > Upload files**.
4. Ekstrak ZIP proyek ini terlebih dahulu di perangkat/komputer. Upload semua isi folder `VEXOR_PHONE_MONITOR`, termasuk folder tersembunyi `.github` dan file workflow di dalamnya. Jangan upload ZIP sebagai satu file.
5. Tekan **Commit changes**.
6. Buka tab **Actions** pada repository.
7. Pilih workflow **Build VEXOR Android APK** di sisi kiri.
8. Tekan **Run workflow**, lalu tekan tombol hijau **Run workflow**.
9. Tunggu sampai job selesai dengan tanda centang hijau.
10. Buka hasil run tersebut, gulir ke bagian **Artifacts**, lalu unduh `VEXOR-PHONE-MONITOR-APK`.
11. Ekstrak file artifact ZIP. Di dalamnya ada `app-debug.apk`. Buka APK di Android untuk memasangnya. Jika Android meminta izin pemasangan dari sumber tersebut, aktifkan hanya untuk aplikasi/file manager yang kamu gunakan dan matikan lagi setelah selesai.

Catatan: GitHub memerlukan akun. Workflow ini membangun APK debug untuk pengujian, bukan APK rilis yang ditandatangani untuk distribusi.

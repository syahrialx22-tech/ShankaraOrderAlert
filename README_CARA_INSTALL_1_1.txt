KEDAI SHANKARA - ORDER ALERT - CARA INSTALL
===========================================
1. Buka project ini di Android Studio (File > Open > pilih folder ShankaraOrderAlert)
2. Tunggu Gradle Sync selesai
3. Build > Build App Bundle(s) / APK(s) > Build APK(s)
4. Pindahkan APK ke HP, Install
5. Buka aplikasi Shankara Order Alert
6. Klik tombol 1, 2, 3 untuk mengizinkan:
   1. Tampil di atas aplikasi lain -> IZINKAN
   2. Akses Notifikasi -> cari Shankara Order Alert -> IZINKAN
   3. Optimasi Baterai -> Jangan Optimalkan
7. ON-kan Switch. Selesai.
8. TEST: klik TEST - Simulasi Pesanan Shopee. Harusnya gambar TERIMA PESANAN Shopee muncul full layar. Klik gambar -> harusnya buka aplikasi Shopee Partner.

PENTING - PACKAGE NAME:
Jika gambar tidak muncul saat pesanan asli masuk, berarti packageName di AppState.kt salah.
Cara cek: buka Play Store di browser, cari aplikasinya, lihat id= di URL.
Contoh: https://play.google.com/store/apps/details?id=com.shopee.partner.id -> package = com.shopee.partner.id
Ganti di AppState.kt -> MERCHANTS, lalu Build APK lagi.

BATASAN ANDROID:
Program ini TIDAK BISA otomatis menekan tombol TERIMA di dalam aplikasi Shopee/Grab/GoFood/Aci.
Yang bisa: klik gambar TERIMA -> langsung lompat ke aplikasi merchant yang benar. Di sana kamu tekan TERIMA 1x lagi.

GAMBAR:
File gambar ada di app/src/main/res/drawable/ terima_aci.webp, terima_shopee.webp, terima_grab.webp, terima_gofood.webp
Untuk ganti gambar, timpa file tersebut dengan nama yang sama.

SUARA:
Saat ini memakai nada notifikasi bawaan + getar berulang. Untuk suara custom "Ada pesanan baru", taruh file order_sound.mp3 di app/src/main/res/raw/ dan ganti MediaPlayer.create di OverlayService.kt.

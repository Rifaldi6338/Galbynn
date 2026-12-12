Galbynn
Musikmu, mengalir.
Galbynn adalah aplikasi musik Android native buatan Sanzzbd — pemutar musik pribadi dengan katalog YouTube Music, impor playlist Spotify, lirik sinkron bercahaya, Dynamic Island ala iOS, widget yang bisa diedit, dan akun cloud dengan backup. Dibangun dari nol (clean-room) dengan identitas visual sendiri: logo G tiga lengkung gradasi cyan-ungu, bahasa desain tenang 60-30-10, dan animasi spring di setiap sudut.
Galbynn adalah proyek pribadi. Aplikasi ini tidak berafiliasi dengan Spotify, YouTube, Google, Apple, atau Auvalys. Semua merek dagang adalah milik pemiliknya masing-masing. Konten musik berasal dari layanan pihak ketiga dan haknya tetap pada pemilik hak cipta.
Fitur
Pemutaran
Katalog & pencarian YouTube Music dengan saran langsung, hasil resmi lebih dulu, judul bersih
Radio otomatis sekategori dari lagu yang diputar, antrean bisa diurut ulang (seret, geser hapus, putar berikutnya)
Lagu terakhir + antrean + posisi tersimpan, siap diputar lagi seperti Spotify
Crossfade, normalisasi volume, tempo & pitch, timer tidur memudar, mode hemat data
Equalizer + bentuk suara sungguhan (bass, virtualizer, reverb), status efek jujur di Diagnostik
Unduhan offline, musik lokal, impor CSV/M3U
Lirik
Lirik sinkron baris & kata (LRCLIB) dengan sorotan cahaya berjalan mengikuti lagu
Terjemahan Indonesia, poster lirik, Ambient layar penuh beranimasi
Baris lirik aktif tampil di island, widget, notifikasi, dan layar kunci
Tampilan & animasi
9 gaya UI yang bisa diganti: Liquid Glass, Material You, Terminal, Hand Drawn, Bauhaus, Pixel Art, Aurora Gradient, Vaporwave, Manga — plus gaya Galbynn
Animasi spring ala iOS di semua tempat: blur-ke-tajam keluar-masuk menu, header menyusut, mini player tumbuh jadi pemutar penuh, micro-animation sampai ke badge dan chevron
Satu tombol play minimalis dan satu keluarga ikon ramping profesional di semua menu
Pratinjau pemutar yang benar-benar mencerminkan pemutar asli (bentuk sampul, bilah Batang/Gelombang/Titik/Garis, volume iOS)
Tema terang bersih, warna aksen kustom, splash profesional
Dynamic Island & widget
Kapsul satu blok morphing elastis: sampul kiri, EQ hidup kanan, lirik berjalan, progres bisa digeser
Pas kamera / melayang, posisi & ukuran bebas diatur, gaya kaca buram/bening, menyusut otomatis, meluncur hilang saat app dibuka
Widget 4×1 / 4×2 / 2×2 yang bisa diedit penuh: gaya, kaca, opasitas, sudut sampul, lirik, EQ bergerak
Akun & cloud
Masuk dengan email atau Google, profil @username + foto
Backup & pulihkan cloud (Cloudflare Workers + D1), menu Cadangan sendiri
Statistik dengar, streak, kilas balik, jam estetik & jadwal sholat offline
Panel admin tersembunyi untuk pemilik: dashboard pengguna, banner, mode perawatan, saklar fitur
Spotify
Impor playlist/album publik dari tautan, profil publik
Hubungkan akun Spotify (OAuth resmi via Chrome) untuk playlist & lagu disukai
Catatan: akun Spotify Development Mode memerlukan pemilik app berlangganan Premium agar data akun bisa dibaca (kebijakan Spotify sejak Februari 2026)
Teknologi
Kotlin + Jetpack Compose Material 3, Media3 ExoPlayer, Coil, OkHttp
Min SDK 26 (Android 8.0), target SDK 34, ukuran APK ±20 MB
Backend: Cloudflare Workers + D1 (auth email/Google, profil, backup, konfigurasi app)
Lirik: LRCLIB · Jadwal sholat: Aladhan (metode Kemenag) · Katalog: YouTube Music InnerTube
Font: Inter, Plus Jakarta Sans, Nunito, Fraunces (SIL Open Font License 1.1)
Library open-source berlisensi Apache-2.0: Kotlin, Coroutines, AndroidX/Compose, Media3, Coil, OkHttp, Material Icons
Unduh
APK terbaru tersedia di halaman Releases repository ini.
Versi terbaru: v1.20 — sorotan cahaya lirik berjalan, animasi berani timbul, panel admin tersembunyi
Setiap rilis baru menggantikan yang lama; yang tersedia untuk diunduh selalu rilis terbaru saja
Android 8.0 ke atas, ukuran ±20 MB
Install menimpa versi sebelumnya; data dan login tetap aman selama sertifikat sama
Catatan: hanya versi terbaru yang disediakan untuk diunduh. Versi-versi sebelumnya di bawah ini adalah riwayat pengembangan saja dan APK-nya tidak tersedia lagi.
Riwayat versi (ringkas)
Versi
Sorotan
0.1–0.5
Era WebView: pencarian, radio sekategori, island, widget, offline
1.0
Lahir ulang full-native Kotlin/Compose
1.1–1.4
Menu lengkap, logo cyan-ungu, island studio, 9 gaya UI, Spotify OAuth
1.5–1.7
Splash, edge-to-edge, notifikasi media, widget editor
1.8–1.11
Notifikasi gradasi sampul, lirik & antrean gradasi, impor Spotify endpoint baru
1.12–1.14
Akun cloud email + Google, profil satu kartu, jam & jadwal sholat
1.15–1.17
EQ sungguhan, pratinjau cermin, lagu terakhir tersimpan, Liquid Glass
1.18
Rombakan animasi/UI: play minimalis, blur transisi, 60-30-10, lisensi terbuka
1.19
Tata letak total, Pengaturan generasi baru, menu Cadangan, bilah musik hidup
1.20
Sorotan cahaya lirik, animasi berani timbul, panel admin tersembunyi
Catatan
Galbynn dibuat untuk pemakaian pribadi dan pembelajaran.
Streaming bergantung pada layanan pihak ketiga yang bisa berubah sewaktu-waktu; app menyediakan Diagnostik dan jalur cadangan berlapis.
Jangan commit keystore, kata sandi, token, atau client secret ke repository.

Dibuat oleh Sanzzbd · Galbynn © 2026

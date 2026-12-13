<div align="center">

<!-- Opsional: Hapus tanda komentar di bawah jika sudah mengunggah banner/preview aplikasi -->
<!-- <img src="assets/banner.png" alt="Galbynn Preview" width="100%" /> -->

# 🎵 Galbynn

### *Musikmu, mengalir.*

Aplikasi pemutar musik Android *native* dengan katalog YouTube Music, impor Spotify, lirik sinkron bercahaya, Dynamic Island ala iOS, dan sinkronisasi akun cloud.

[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](../../releases/latest)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](#%EF%B8%8F-arsitektur--teknologi)
[![Version](https://img.shields.io/badge/Versi-v1.20-1FBDE9?style=for-the-badge)](../../releases/latest)
[![Size](https://img.shields.io/badge/APK-%C2%B120%20MB-8B5CF6?style=for-the-badge)](../../releases/latest)

<br />

**[⬇️ Unduh Rilis Terbaru (v1.20)](../../releases/latest)**

[Tentang](#-tentang) • [Fitur Utama](#-fitur-utama) • [Unduh](#-unduh--instalasi) • [Teknologi](#%EF%B8%8F-arsitektur--teknologi) • [Riwayat Versi](#-riwayat-versi)

</div>

---

## ✨ Tentang

**Galbynn** adalah pemutar musik pribadi buatan **Sanzzbd** yang dibangun dari nol dengan identitas visual tersendiri. Mengusung ikon huruf **G** tiga lengkung bergradasi *cyan-ungu*, bahasa desain tenang **60-30-10**, serta animasi *spring* di setiap sudut antarmuka—tetap ringan dan responsif bahkan di perangkat kelas bawah.

---

## 🎧 Fitur Utama

### 🎶 Pemutaran & Audio
| Fitur | Deskripsi |
| :--- | :--- |
| 🔍 **Pencarian Cerdas** | Eksplorasi katalog YouTube Music dengan saran instan dan prioritas lagu resmi. |
| 📻 **Radio Otomatis** | Pembuatan antrean lagu sekategori secara otomatis yang bebas diurutkan ulang. |
| 🎚️ **Kontrol Suara** | Equalizer sungguhan, *bass boost*, *virtualizer*, *reverb*, serta pengaturan tempo & *pitch*. |

### 🎨 Visual & Interaksi
| Fitur | Deskripsi |
| :--- | :--- |
| 🎤 **Lirik Bercahaya** | Sinkronisasi per baris & kata dengan sorotan cahaya berjalan serta terjemahan Indonesia. |
| 🏝️ **Dynamic Island** | Kapsul *morphing* ala iOS yang menampilkan sampul, EQ hidup, lirik, dan presisi lubang kamera. |
| 🧩 **Widget Editable** | Dukungan ukuran `4×1`, `4×2`, dan `2×2` dengan gaya kaca, EQ bergerak, serta lirik sebaris. |
| 🎨 **9 Gaya UI** | Pilihan tema beragam seperti *Liquid Glass*, *Material You*, *Terminal*, *Bauhaus*, *Pixel Art*, dan lainnya. |

### ☁️ Integrasi & Utilitas
| Fitur | Deskripsi |
| :--- | :--- |
| ☁️ **Akun Cloud** | Login via email atau Google untuk *backup* & pulihkan data, statistik dengar, serta *streak*. |
| 🟢 **Integrasi Spotify** | Impor *playlist* langsung dari tautan atau hubungkan akun melalui OAuth resmi. |
| 🕌 **Jadwal Sholat** | Mode *offline* menggunakan metode Kemenag yang dilengkapi tampilan jam estetik. |

---

## ⬇️ Unduh & Instalasi

> [!TIP]
> **Rilis Terbaru: v1.20** — Pembaruan sorotan cahaya lirik, animasi berani timbul, dan panel admin.

APK resmi tersedia di halaman **[Releases](../../releases)**. Galbynn menerapkan sistem rilis tunggal—setiap rilis baru akan menggantikan versi lama sehingga yang tersedia selalu **versi terbaru saja**.

- **Kompatibilitas:** Android 8.0 (Oreo) ke atas
- **Ukuran Berkas:** ±20 MB
- **Pembaruan Mudah:** Instalasi versi baru dapat langsung menimpa versi lama tanpa menghapus data maupun sesi login.

---

## 🛠️ Arsitektur & Teknologi

| Komponen | Teknologi yang Digunakan |
| :--- | :--- |
| **UI & Inti Aplikasi** | Kotlin, Jetpack Compose (Material 3), Media3 ExoPlayer, Coil, OkHttp |
| **Backend & Cloud** | Cloudflare Workers, Cloudflare D1 *(autentikasi, profil, backup, konfigurasi)* |
| **Katalog & API** | YouTube Music *(katalog)*, LRCLIB *(lirik sinkron)*, Aladhan *(jadwal sholat)* |
| **Tipografi** | Inter, Plus Jakarta Sans, Nunito, Fraunces *(lisensi OFL 1.1)* |
| **Lisensi Library** | Komponen *open-source* di bawah lisensi Apache-2.0 |

---

## 📜 Riwayat Versi

- **v1.29 *(Terbaru)***

<details>
<summary><b>Lihat riwayat pengembangan sebelumnya (v0.1 – v1.19)</b></summary>

<br />

> *Catatan: Arsip pengembangan saja — berkas APK versi lama sudah tidak tersedia.*

| Versi | Sorotan Perubahan |
| :--- | :--- |
| **v1.20** | Sorotan cahaya lirik, animasi berani timbul, panel admin |
| **1.19** | Pembaruan tata letak total, menu Cadangan, bilah musik hidup |
| **1.18** | Mode putar minimalis, transisi blur, penerapan desain 60-30-10 |
| **1.15–1.17** | Equalizer sungguhan, pratinjau cermin, penyimpanan lagu terakhir diputar |
| **1.12–1.14** | Akun cloud (email + Google), tampilan jam & jadwal sholat |
| **1.8–1.11** | Notifikasi gradasi sampul album, tampilan lirik & antrean bergradasi |
| **1.5–1.7** | *Splash screen*, tampilan *edge-to-edge*, notifikasi media, editor widget |
| **1.1–1.4** | Identitas logo cyan-ungu, *island studio*, 9 gaya UI, Spotify OAuth |
| **1.0** | Dibangun ulang sepenuhnya secara *native* menggunakan Kotlin & Jetpack Compose |
| **0.1–0.5** | Era purwarupa WebView: pencarian dasar, radio, *island*, dan widget awal |

</details>

---

## ⚠️ Catatan

> [!WARNING]
> **Galbynn** adalah proyek pribadi untuk penggunaan sendiri dan pembelajaran. Proyek ini tidak berafiliasi dengan **Spotify**, **YouTube**, **Google**, **Apple**, maupun **Auvalys**. Seluruh merek dagang dan konten musik merupakan hak milik masing-masing pemiliknya.

---

<div align="center">

Dibuat dengan sepenuh hati oleh **Sanzzbd** · Galbynn © 2026

[↑ Kembali ke atas](#-galbynn)

</div>

<div align="center">

<img src="app/icon.png" alt="Logo BeatPlay" width="112" />

<h1>BeatPlay</h1>

<h3>Musikmu. Koleksimu. Teman mendengarmu.</h3>

<p>Pemutar musik YouTube Music untuk <strong>Android, Windows, dan Linux</strong>.<br />Nikmati lirik karaoke, koleksi musik pribadi, dan dengarkan bareng teman.</p>

<p>
  <a href="https://github.com/rzkyads29/beatplay/releases"><img src="https://img.shields.io/github/v/release/rzkyads29/beatplay?style=flat-square&label=rilis%20terbaru" alt="Rilis terbaru" /></a>
  <a href="https://github.com/rzkyads29/beatplay/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/rzkyads29/beatplay/build.yml?branch=main&style=flat-square&label=build" alt="Status build" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/lisensi-GPL--3.0-blue?style=flat-square" alt="Lisensi GPL-3.0" /></a>
</p>

<br />

<p><a href="promo/out/beatplay-promo-16x9.mp4"><img src="promo/out/beatplay-promo-16x9-teaser.gif" alt="Animasi promo BeatPlay — klik untuk video lengkap" width="760" /></a></p>

<p><em>Pratinjau bergerak · klik untuk membuka video promo lengkap</em></p>

<br />

<p><a href="https://github.com/rzkyads29/beatplay/releases"><strong>Unduh BeatPlay</strong></a> · <a href="https://github.com/cabrata/utaloom-android"><strong>Versi Android</strong></a> · <a href="https://github.com/rzkyads29/beatplay/issues/new/choose"><strong>Laporkan bug</strong></a></p>

</div>

<br />

## ✨ Dibuat untuk pengalaman mendengar yang lebih asyik

| 🎧 Dengarkan | 🎤 Ikuti lirik | 👥 Bareng teman |
|:---|:---|:---|
| Cari lagu, album, artis, playlist, podcast, dan rilisan baru. Putar radio, atur antrean, shuffle, repeat, sleep timer, serta unduh untuk didengarkan offline. | Nikmati lirik tersinkron dengan sorotan kata demi kata seperti karaoke. Pilih penyedia lirik dan atur romanisasi untuk bahasa Jepang, Korea, Mandarin, Hindi, Punjabi, dan alfabet Kiril. | Buat ruang **Listen Together**, bagikan kode, lalu dengarkan musik dalam sinkronisasi dengan teman. |

Juga tersedia: riwayat dan lagu disukai, playlist lokal, equalizer, normalisasi volume, Automix/crossfade, tema gelap, media keys, system tray, pintasan keyboard, dan MPRIS di Linux.

## 📸 Tampilan aplikasi

### Desktop · Windows & Linux

<div align="center">

<a href="docs/screenshots/home.png"><img src="docs/screenshots/home.png" alt="BeatPlay desktop — beranda" width="48%" /></a>
<a href="docs/screenshots/lyrics-fullscreen.png"><img src="docs/screenshots/lyrics-fullscreen.png" alt="BeatPlay desktop — lirik tersinkron" width="48%" /></a>

<a href="docs/screenshots/search.png"><img src="docs/screenshots/search.png" alt="BeatPlay desktop — pencarian" width="48%" /></a>
<a href="docs/screenshots/auth.png"><img src="docs/screenshots/auth.png" alt="BeatPlay desktop — masuk atau daftar" width="48%" /></a>

</div>

### Android

<div align="center">

<a href="docs/screenshots/android-home.jpeg"><img src="docs/screenshots/android-home.jpeg" alt="BeatPlay Android — beranda" width="31%" /></a>
<a href="docs/screenshots/android-lyrics.jpeg"><img src="docs/screenshots/android-lyrics.jpeg" alt="BeatPlay Android — pemutar dan lirik" width="31%" /></a>
<a href="docs/screenshots/android-auth.jpeg"><img src="docs/screenshots/android-auth.jpeg" alt="BeatPlay Android — autentikasi" width="31%" /></a>

<br />

<p><em>Beranda · Lirik karaoke · Masuk dan daftar</em></p>

</div>

<details>
<summary>Lihat layar daftar, verifikasi email, dan kata sandi</summary>

<div align="center">
<a href="docs/screenshots/android-register.jpeg"><img src="docs/screenshots/android-register.jpeg" alt="BeatPlay Android — daftar" width="31%" /></a>
<a href="docs/screenshots/android-verify.jpeg"><img src="docs/screenshots/android-verify.jpeg" alt="BeatPlay Android — verifikasi email" width="31%" /></a>
<a href="docs/screenshots/android-password.jpeg"><img src="docs/screenshots/android-password.jpeg" alt="BeatPlay Android — kata sandi" width="31%" /></a>
</div>

</details>

## ⬇️ Unduh & instal

### Windows dan Linux

Ambil installer terbaru di [**GitHub Releases**](https://github.com/rzkyads29/beatplay/releases).

| Sistem | Paket | Catatan |
|:---|:---|:---|
| Windows | `.msi` | libVLC dan Java runtime sudah disertakan. |
| Debian / Ubuntu | `.deb` | Pasang dengan `sudo apt install ./beatplay_*.deb`; libVLC dipasang otomatis. |
| Fedora | `.rpm` | Pasang dengan `sudo dnf install ./beatplay-*.rpm`; beberapa codec mungkin memerlukan RPM Fusion. |
| Linux lainnya | Paket portable | Lihat artefak build di GitHub Actions dan pasang libVLC jika belum tersedia. |

### Android

Kunjungi [**repo Android BeatPlay**](https://github.com/cabrata/utaloom-android) untuk APK, catatan rilis, dan petunjuk pemasangan.

## 🔑 Login YouTube Music

Versi desktop menggunakan cookie YouTube Music untuk mengakses koleksi dan rekomendasi akun:

1. Masuk ke [music.youtube.com](https://music.youtube.com) di browser.
2. Buka DevTools → **Network**, muat ulang halaman, lalu pilih request ke `music.youtube.com`.
3. Salin header request `Cookie` dan tempel di **Settings → Account** pada BeatPlay.

**Cookie sama rahasianya dengan kata sandi.** Cookie disimpan lokal di perangkat, tidak dienkripsi. Jangan bagikan cookie atau file `settings.json`.

## 📁 Lokasi data

| Sistem | Lokasi |
|:---|:---|
| Windows | `%APPDATA%\utaloom` |
| Linux | `~/.local/share/utaloom` |

## ⌨️ Pintasan desktop

| Tombol | Fungsi |
|:---|:---|
| `Ctrl + Space` | Putar / jeda |
| `Ctrl + →` / `Ctrl + ←` | Lagu berikutnya / sebelumnya |
| `Ctrl + ↑` / `Ctrl + ↓` | Volume naik / turun |
| `Ctrl + L` | Sukai lagu yang diputar |
| `F11` | Pemutar layar penuh |
| `Esc` | Keluar dari layar penuh |
| Tombol media | Putar / jeda, berikutnya, sebelumnya |

## 🤝 Listen Together

Buka **Together**, masukkan nama, lalu pilih **Create room** dan bagikan kodenya — atau gabung dengan kode teman. Semua peserta harus menggunakan server yang sama. Server bawaan: `wss://utaloom.caliph.dev/ws`; bisa diganti di **Settings**.

## 🛠️ Build dari source

Perlu **JDK 21**. Untuk membuat paket desktop Windows, gunakan Windows dan WiX Toolset 3. Paket Windows menyertakan libVLC.

```bash
./gradlew :app:run
./gradlew :shared:jvmTest :app:test
./gradlew :app:playerSmoke
./gradlew :app:packageDeb          # Debian / Ubuntu
./gradlew :app:packageMsi          # Windows
./gradlew :app:createDistributable # Paket portable
```

Di Windows, jalankan `gradlew.bat <task>` dari PowerShell. Di Linux headless, pengujian UI dapat dijalankan di Xvfb dengan `JAVA_TOOL_OPTIONS=-Dskiko.renderApi=SOFTWARE`.

CI menjalankan tes parser dan codec, tes player/VLC, uji Automix, lalu membangun paket Linux dan Windows.

## ℹ️ Catatan

- BeatPlay adalah klien pihak ketiga independen dan **tidak berafiliasi dengan Google atau YouTube**.
- Ketersediaan lagu bergantung pada batasan YouTube, wilayah, dan autentikasi.
- Login akun YouTube di desktop menggunakan cookie; sinkronisasi balik playlist/lagu ke YouTube, Chromecast, widget, dan pengenalan lagu belum tersedia di desktop.
- Installer Windows belum ditandatangani; Windows SmartScreen mungkin menampilkan peringatan.

## 📄 Lisensi

GPL-3.0. Sebagian kode `innertube/` dan penyedia lirik berasal dari proyek [Metrolist](https://github.com/MetrolistGroup/Metrolist) di bawah GPL-3.0, dengan kredit sesuai ketentuan lisensinya.

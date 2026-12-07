<p align="center">
  <img src="./Mono.jpg" alt="Monolyst Banner" width="100%" />
</p>

<h1 align="center">Monolyst</h1>

<p align="center">
  <strong>Android Game Performance Tuner, Handheld Landscape Mode, Real-Time In-Game Overlay, FPS Telemetry Studio & Privileged Utility</strong>
</p>

<p align="center">
  <a href="https://github.com/v1slvffy/Monolyst/releases">
    <img src="https://img.shields.io/github/v/release/v1slvffy/Monolyst?include_prereleases&style=for-the-badge&label=Download" alt="Latest Release" />
  </a>
  <a href="https://t.me/f2payer">
    <img src="https://img.shields.io/badge/Telegram-t.me%2Ff2payer-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026%E2%80%9337)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+" />
</p>

---

## Tentang Monolyst

**Monolyst** adalah aplikasi utilitas Android untuk tuning performa game dan manajemen sistem tingkat lanjut dengan antarmuka **Material 3 Expressive**. Dirancang untuk bekerja di berbagai merek perangkat dan ROM Android (AOSP, Xiaomi HyperOS/MIUI, OPPO/Realme/OnePlus ColorOS, Vivo/iQOO OriginOS/FuntouchOS, Samsung One UI, Infinix/Tecno XOS/HiOS, dan lainnya) melalui **Wireless ADB bawaan**, **Shizuku**, maupun **Root**.

> [!NOTE]
> Repository ini khusus untuk **rilis resmi aplikasi (APK)**, dokumentasi pengguna, dan pelaporan bug (*Issues*).

---

## Fitur Utama

### 1. Per-Game Tuning
- **Game Downscale & Target FPS** per-game berbasis Android Game Mode / Game Intervention.
- **Refresh Rate Lock** lintas OEM (60 / 90 / 120 / 144 Hz sesuai dukungan layar).
- **Mode Grafis ANGLE** (*Default*, *Smooth*, *Pixel*) untuk penyesuaian filter tekstur & beban GPU.
- **Minecraft Tuning Helper** & **App Info Inspector** (detail izin, playtime, cache, force-stop).

### 2. Handheld Landscape Mode
- Tampilan konsol landscape imersif penuh dengan **custom banner per-game** (mendukung gambar, GIF, dan video MP4).
- **Dock & Library independen**, panel telemetri baterai & suhu real-time, serta Quick Tuning Drawer langsung dari stage utama.
- **Profil Performa Sistem** (*Powersave*, *Balance*, *Performance*) dan kontrol **Multitasking / Memory Factor**.

### 3. In-Game Overlay Real-Time
- **Auto Overlay on Game**: otomatis muncul saat kamu membuka game dan sembunyi kembali saat keluar ke layar utama.
- **Telemetri Live & FPS Pill**: pantau FPS, suhu, beban CPU/GPU, RAM, baterai, dan ping jaringan secara real-time dengan tampilan FPS Pill yang bisa dikustomisasi.
- **Floating Apps (VirtualDisplay)**: buka aplikasi lain mengambang di atas game tanpa mengganggu sesi bermain.
- **Gyro-to-Touch Injection**: ubah sensor giroskop menjadi input sentuhan untuk game yang belum mendukung giroskop bawaan.
- **Crosshair Overlay**, **Live Audio Slider** (sinkron dengan tombol volume fisik), **Pemutar Musik Lokal**, dan **Quick Toggles** (Wi-Fi, Mode Pesawat, DND, Rekam Layar, & Resolusi Cepat).

### 4. FPS Record Studio
- Perekaman FPS dan suhu secara real-time langsung dari SurfaceFlinger.
- Visualisasi grafik interaktif (FPS rata-rata, **1% Low**, *frame time*, serta grafik suhu CPU/GPU/Baterai).
- Ekspor sesi rekaman ke format **JSON** dan **CSV** untuk analisis lanjutan.

### 5. Universal Downscale
- Override resolusi & DPI layar secara global dengan preset cepat (`100%`, `75%`, `66%`, `50%`) atau angka kustom.
- Dilengkapi **proteksi otomatis saat shutdown & reboot** untuk mencegah DPI tetap mengecil apabila ROM mereset resolusi fisik saat perangkat dinyalakan ulang.

### 6. Utilitas Sistem & QuickShell
- Pembersih RAM & cache aplikasi, kompilasi DEX (`speed-profile`, dll.), pengaturan HWUI Renderer (`skiagl`/`skiavk`), driver OpenGL ES / ANGLE, dan Force 4x MSAA.
- **QuickShell**: konsol perintah shell privileged langsung di dalam aplikasi dengan output real-time dan preset perintah.

---

## Persyaratan & Download

- **Android**: minimal **Android 8.0 (API 26)**; fitur **Wireless ADB bawaan** membutuhkan **Android 11+ (API 30)**.
- Unduh APK resmi melalui halaman **[Releases](https://github.com/v1slvffy/Monolyst/releases)**:
  - **Latest Release** (`org.monolyst`) — versi stabil untuk pemakaian harian.
  - **Pre-release / Beta** (`org.monolyst.beta`, nama *Monolyst Beta*) — build uji coba yang bisa dipasang berdampingan tanpa mengganggu versi stabil.

---

## Cara Mengaktifkan & Menggunakan

Monolyst tetap bisa dibuka tanpa akses privilege (untuk melihat info perangkat, daftar game, pemutar musik, dan overlay dasar), namun **tuning sistem, downscale, FPS Record, Floating Apps VirtualDisplay, dan QuickShell** memerlukan salah satu dari 3 jalur akses berikut:

### Opsi A — Wireless ADB Bawaan (Android 11+, Tanpa PC & Tanpa Root)
1. Aktifkan **Opsi Pengembang (*Developer Options*)** di Pengaturan HP (*Tentang Ponsel → ketuk Nomor Bentukan 7×*).
2. Sambungkan HP ke **Wi-Fi**, lalu buka **Opsi Pengembang → Proses debug nirkabel (*Wireless Debugging*)** dan aktifkan.
3. Buka **Monolyst → Hub Privilege → Wireless ADB**, lalu pilih **Pairing**.
4. Di menu *Wireless Debugging*, ketuk **Pasangkan perangkat dengan kode penyandingan (*Pair device with pairing code*)**.
5. Masukkan **kode 6 digit** ke notifikasi/form Monolyst. Setelah tersambung, Monolyst siap digunakan.
6. *(Opsional)* Aktifkan **Start on Boot** dan **Watchdog** di pengaturan agar koneksi otomatis pulih setelah reboot atau saat Wi-Fi tersambung kembali.

### Opsi B — Shizuku (Android 8+, Tanpa Root)
1. Pasang dan jalankan aplikasi **Shizuku** sampai statusnya aktif (*Running*).
2. Buka **Monolyst → Hub Privilege → Shizuku → Berikan Izin**.
3. Status akan otomatis berubah menjadi **Shizuku Aktif**.

### Opsi C — Root (`su`)
1. Pastikan perangkat sudah di-root (Magisk / KernelSU / APatch).
2. Buka **Monolyst → Hub Privilege → Root**, lalu setujui permintaan izin Superuser.
3. Mode Root akan aktif otomatis dengan dukungan tuning kernel tambahan yang aman.

### Izin Tambahan yang Disarankan
- **Tampilkan di atas aplikasi lain (*Display over other apps*)** — wajib untuk In-Game Overlay, FPS Pill, Crosshair, dan Floating Apps.
- **Akses Penggunaan (*Usage Access*)** — dibutuhkan agar **Auto Overlay on Game** bisa mendeteksi game yang sedang dibuka.
- **Notifikasi & Abaikan Optimasi Baterai** — agar layanan Overlay, Watchdog, dan perekaman FPS tidak dimatikan paksa oleh sistem.

---

## Apakah Monolyst Aman?

### Keamanan Sistem & Privasi
- **100% Offline, Tanpa Iklan, Tanpa Tracker**: Monolyst tidak mengumpulkan data pribadi, tidak menampilkan iklan, dan tidak mengirim telemetri ke server mana pun.
- **Tanpa Perubahan Permanen**: Hampir seluruh pengaturan menggunakan API resmi Android (`cmd game`, `cmd power`, `cmd activity`, `settings`, `wm`) dan dapat dikembalikan ke setelan awal kapan saja lewat tombol **Reset** di dalam aplikasi.
- **Kernel Tuning Aman (Khusus Root)**: Saat profil performa dipakai di perangkat Root, Monolyst **tidak pernah** mengunci permission sysfs dengan `chmod 444` dan **tidak mematikan thermal engine**, sehingga perlindungan suhu bawaan HP tetap bekerja normal.
- **Proteksi DPI Saat Reboot**: Jika kamu menggunakan *Universal Downscale*, Monolyst otomatis membersihkan override saat shutdown dan memulihkan DPI pasca-boot jika terjadi mismatch.
- **Kontrol Penuh Akses Privilege**: Kamu dapat mematikan seluruh akses privilege Monolyst kapan saja lewat satu toggle di **Pengaturan**.

### Catatan untuk Game Online & Anti-Cheat
> [!WARNING]
> Monolyst **bukan cheat** — aplikasi ini tidak memodifikasi file APK/OBB game dan tidak membaca/menyuntikkan memori game.  
> Meski demikian, beberapa game kompetitif memiliki sistem anti-cheat yang sensitif terhadap:
> - **Wireless / USB Debugging yang sedang aktif**,
> - **Overlay pihak ketiga**, atau
> - **Gyro-to-Touch Injection** (injeksi input sentuhan sistem).
>
> Gunakan fitur secara bijak sesuai kebijakan (*Terms of Service*) masing-masing game. Risiko penggunaan di game online sepenuhnya menjadi tanggung jawab pengguna.

---

## FAQ Singkat

**Q: Kenapa setelah reboot Wireless ADB mati?**  
A: Android mematikan *Wireless Debugging* saat reboot. Aktifkan fitur **Start on Boot** (membutuhkan `WRITE_SECURE_SETTINGS` yang otomatis diberikan Monolyst saat pertama kali terhubung) dan pastikan Wi-Fi menyala.

**Q: Bagaimana cara mengembalikan resolusi/DPI ke normal?**  
A: Buka **Universal Downscale** (atau tab Resolusi di Overlay) lalu tekan **Reset Default**. Jika sudah terlanjur tanpa privilege, jalankan `adb shell wm size reset && adb shell wm density reset` dari PC.

**Q: Apakah Monolyst Beta akan menimpa Monolyst versi stabil?**  
A: Tidak. Versi Beta memakai package terpisah (`org.monolyst.beta`), sehingga aman dipasang bersamaan dengan versi stabil (`org.monolyst`).

---

## Komunitas & Bantuan

- **Telegram**: [t.me/f2payer](https://t.me/f2payer)
- **Laporan Bug & Saran Fitur**: buka tiket baru di tab **[Issues](https://github.com/v1slvffy/Monolyst/issues)** (sertakan tipe HP, versi Android, versi Monolyst, dan langkah reproduksi bug).
